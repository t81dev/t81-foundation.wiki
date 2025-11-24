# Hanoi Kernel

Deterministic, capability‑native microkernel.

- **81‑slot** round‑robin scheduler
- Syscalls are total; Axion veto/stop authority
- Ethics‑first boot; failed verification triggers `AXHALT` with lineage dump
- Sealed objects: per‑object key derivation; deterministic entropy
