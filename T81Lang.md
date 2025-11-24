# T81Lang

**Goals:** Base‑81 primitives, determinism, capability‑gated FFI.

## Primitives
- `T81BigInt` — arbitrary precision integers
- `T81Float` — floating‑point ternary numbers
- `T81Fraction` — exact rationals

## Compilation Pipeline
Lexer → Parser → Semantic Analyzer → Codegen (TISC) → VM/JIT

### Example
```t81lang
fn fibonacci(n: T81BigInt) -> T81BigInt {
  if n <= 1t81 { return n; }
  fibonacci(n - 1t81) + fibonacci(n - 2t81)
}
```
