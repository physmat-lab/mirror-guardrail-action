# PhysMat Lab Mirror Guardrail — GitHub Marketplace Action

Drop-in pre-release **Automated Verification & Compliance Guardrail** for AI coding workflows and smart contract repositories. Instead of trusting unverified AI-generated code or contracts, enforce a deterministic mathematical checkpoint before every merge or deploy.

## Modes
- `code_integrity`: Blocks fake unit test assertions (`assert True`, `assert 1 == 1`), silent skips, `except: pass`, excessive nesting, and hardcoded secret leaks.
- `solidity_math_guard`: Catches pre-release DeFi arithmetic hazards (`div-before-mul` precision loss, fee/share truncation to zero, `unchecked` division, `tx.origin`, missing slippage checks).
- `data_physics_guard`: Verifies Stokes passivity ($S_1^2 + S_2^2 \le S_0^2$), zero `NaN`/`Inf`, probability normalization, and required schema keys.

## Usage
```yaml
- uses: physmat-lab/mirror-guardrail-action@v1
  with:
    mode: solidity_math_guard
    target_file: contracts/Vault.sol
```

Emits a SHA-256 deterministic verification receipt (`receipt_hash`) in GitHub Step Summary and blocks CI on `BLOCKED_FAIL`.
