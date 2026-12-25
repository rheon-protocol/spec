# Rheon v1 — Reference Validation

Both implementations do the same thing in the same order:

1. parse JSON
2. require top-level `v`, `source`, `type`, `event`
3. require `v == 1`, and `source` to be a non-empty string
4. check `type` / `event` format (one or more of ASCII `a-z`, `0-9`, `-`)
5. look up `type:event` in the registry (a retired name resolves to its `replaced_by`, PROTOCOL_v1 §6.2)
6. require the schema's `required` fields
7. otherwise warn / ignore (unknown signal → continue; unknown fields → allowed)

Steps 2–4 accept exactly what `schema/rheon-envelope.v1.schema.json` accepts. Three
corners, so that two implementations answer alike:

- `v` is the **number** 1. `1.0` is the same JSON number and passes; `true` and `"1"` do not.
- "Required" means **present**. A required payload field that is `null` passes: the
  producer said it has no value, which is not the same as leaving it out.
- A `complete` or `truncated` with no registry entry gets no warning. Only the last one
  in a stream is an end mark (CLI_PROFILE_v1 §2.9), and a function that sees one line at a
  time cannot tell which is last, so it stays quiet about all of them.

⚠️ **Step 0 is decoding, and it has the same answer as step 7.** A line that is
not valid UTF-8 is not valid NDJSON (§2.1). Report it and **read the next line**
— do not end the stream, which is what a `read_line`-into-a-string loop does by
default in several languages, and which makes a truncated stream look complete.

Both sketches below take an already-decoded `line`. A reader that owns the bytes
should decode per line (`Vec<u8>` → lossy `String`, or Python's
`errors="replace"`), not per stream.

## Python

```python
import json
import re

def is_valid_ident(s: str) -> bool:
    return re.fullmatch(r"[a-z0-9-]+", s) is not None

def validate_line(line: str, registry: dict) -> None:
    v = json.loads(line)                                   # 1
    if not isinstance(v, dict):
        raise ValueError("not a JSON object")
    for field in ("v", "source", "type", "event"):        # 2
        if field not in v:
            raise ValueError(f"missing field: {field}")
    if isinstance(v["v"], bool) or v["v"] != 1:            # 3 (True == 1 in Python)
        raise ValueError(f"unsupported version: {v['v']}")
    if not (isinstance(v["source"], str) and v["source"]):
        raise ValueError("source must be a non-empty string")
    t, e = v["type"], v["event"]                           # 4
    if not (isinstance(t, str) and isinstance(e, str)):
        raise ValueError("type/event must be strings")
    if not (is_valid_ident(t) and is_valid_ident(e)):
        raise ValueError(f"invalid type/event format: {t}:{e}")
    sig = registry.get("signals", {}).get(f"{t}:{e}")      # 5
    if sig is None:
        if e in ("complete", "truncated"):                 # end marks
            return
        print(f"warning: unknown signal: {t}:{e}")         # 7 (continue)
        return
    if "replaced_by" in sig:                               # retired name (§6.2)
        sig = registry["signals"][sig["replaced_by"]]
    for req in sig.get("schema", {}).get("required", []):  # 6
        if req not in v:
            raise ValueError(f"missing required field: {req}")
```

## Rust (sketch)

```rust
fn validate_line(line: &str, reg: &Registry) -> Result<(), String> {
    let v: serde_json::Value = serde_json::from_str(line).map_err(|e| e.to_string())?;
    for f in ["v", "source", "type", "event"] {
        if v.get(f).is_none() { return Err(format!("missing field: {f}")); }
    }
    if v["v"].as_f64() != Some(1.0) { return Err("unsupported version".into()); }
    if v["source"].as_str().map_or(true, str::is_empty) {
        return Err("source must be a non-empty string".into());
    }
    let (t, e) = (v["type"].as_str().ok_or("type")?, v["event"].as_str().ok_or("event")?);
    if !is_valid_ident(t) || !is_valid_ident(e) { return Err(format!("invalid format: {t}:{e}")); }
    // A retired name resolves to its `replaced_by` (PROTOCOL_v1 §6.2).
    let sig = reg.signals.get(&format!("{t}:{e}"))
        .map(|s| s.replaced_by.as_ref().and_then(|n| reg.signals.get(n)).unwrap_or(s));
    match sig {
        None if e == "complete" || e == "truncated" => Ok(()),                // end marks
        None => { eprintln!("warning: unknown signal: {t}:{e}"); Ok(()) }   // continue
        Some(s) => {
            for req in &s.required {
                if v.get(req).is_none() { return Err(format!("missing required: {req}")); }
            }
            Ok(())
        }
    }
}

fn is_valid_ident(s: &str) -> bool {
    !s.is_empty() && s.chars().all(|c| c.is_ascii_lowercase() || c.is_ascii_digit() || c == '-')
}
```
