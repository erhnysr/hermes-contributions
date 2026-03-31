# Hermes Agent Contributions

Tracking my contributions to NousResearch / Hermes Agent.

## PRs

### #3840 – env path correctness
Fixed hardcoded ~/.hermes assumptions.  
→ Helps portable deployments across environments.

### #3232 – HERMES_HOME support
Updated protected env path handling to respect custom setups.

### #3205 – path abstraction
Removed hardcoded path usage in file tooling.

### #3622 – stable session_id
Introduced deterministic session IDs for chat completions.  
→ Improves persistent chat behavior in clients.

---

## Key Areas

- environment handling
- path correctness
- API/session behavior
- developer experience

---

## Notes

Focus: fixing real-world issues in production-like environments.
