# FAQ

**Q:** Can T81 run on binary hardware?  
**A:** Yes. The stack targets binary hosts with deterministic emulation while remaining forward‑compatible with future ternary hardware profiles.

**Q:** How is determinism enforced?  
**A:** Through canonical snapshots, total syscalls, deterministic scheduling, and Axion‑veto supervision.

**Q:** What prevents AGI self‑modification?  
**A:** Axion is immutable and is the only component with stop authority; CanonFS provides immutability and provenance; ethics verification gates boot.
