# Runbook: Adding a New Agent Team & Parameter Set (Veneo Inc Chat)

This runbook describes how to add and roll out another team of agents that use a new parameter set for the Veneo Inc general chat experience. It is designed to be self-contained so an engineer can follow it end-to-end without additional context.

## 1) Required flags & environment variables

| Name | Required? | Purpose | Safe defaults / notes |
| --- | --- | --- | --- |
| `FEATURE_VENEO_AGENT_TEAM` | Yes | Gates the new agent team activation; should be **off** by default in production. | `false` |
| `VENEO_AGENT_PARAM_SET` | Yes | Selects the parameter set name used by the new team (e.g., `veneo-chat-v2`). | No default; required when feature flag is on. |
| `VENEO_AGENT_CREDENTIALS_SECRET` | Yes | Secret reference (e.g., Vault path or KMS alias) containing API keys and signing material for the new agents. | Rotate before rollout; see rotation steps. |
| `VENEO_AGENT_MAX_TOKENS` | Optional | Upper bound for model responses to avoid quota spikes. | `4096` |
| `VENEO_AGENT_SUPPORTED_TOOLS` | Optional | Comma-separated tool whitelist to constrain callable tools. | Align with limitations below. |

**Local/export examples**
```bash
export FEATURE_VENEO_AGENT_TEAM=true
export VENEO_AGENT_PARAM_SET=veneo-chat-v2
export VENEO_AGENT_CREDENTIALS_SECRET=secret/veneo/agents/chat
export VENEO_AGENT_MAX_TOKENS=4096
export VENEO_AGENT_SUPPORTED_TOOLS="search,calendar,crm"
```

## 2) Implementation steps (compartmentalize the app)

1. **Introduce feature flag plumbing**: Add `FEATURE_VENEO_AGENT_TEAM` to config loading and guard any new code paths with it. Keep default `false`.
2. **Add parameter-set routing**: Where agent params are resolved, branch to load `VENEO_AGENT_PARAM_SET` when the flag is on. Keep existing general chat behavior as fallback.
3. **Isolate credentials**: Fetch secrets via `VENEO_AGENT_CREDENTIALS_SECRET` in a separate credentials handler to avoid reusing the current team’s keys.
4. **Constrain tool access**: Read `VENEO_AGENT_SUPPORTED_TOOLS` and enforce a whitelist for the new team. If unset, use the existing minimal safe set.
5. **Token safety**: Apply `VENEO_AGENT_MAX_TOKENS` when composing model requests; cap at the model’s supported maximum.
6. **Logging/observability**: Add labeled metrics/log fields (`team=veneo-new`, `param_set=<value>`) to isolate usage and error signals.
7. **Backwards compatibility**: Ensure the original general chat code path remains unchanged when the flag is `false`.

## 3) Rollout checklist

1. **Preflight**
   - Set `FEATURE_VENEO_AGENT_TEAM=false` everywhere.
   - Rotate credentials (see §5) and store under `VENEO_AGENT_CREDENTIALS_SECRET`.
   - Configure param set value (`VENEO_AGENT_PARAM_SET`) in each environment.
2. **Staging dry run**
   - Enable `FEATURE_VENEO_AGENT_TEAM` in staging only.
   - Run contract tests & E2E (see §6).
   - Verify logs/metrics tagging and error rates.
3. **Canary**
   - Enable flag for a small slice (e.g., 5-10% traffic) or a canary pool.
   - Monitor latency, error rate, and token usage vs. baseline.
4. **General availability**
   - Gradually increase to 50%, then 100% once stable.
   - Keep the flag to allow rapid disable if regressions occur.
5. **Post-launch**
   - Record final parameter set value and secret version used.
   - Document any deviations or issues encountered.

## 4) Runbook commands (reference)

*Toggle flag locally*
```bash
export FEATURE_VENEO_AGENT_TEAM=true
```

*Update param set safely*
```bash
export VENEO_AGENT_PARAM_SET=veneo-chat-v2
```

*Apply token cap*
```bash
export VENEO_AGENT_MAX_TOKENS=4096
```

## 5) Credential rotation steps

1. **Prepare new secret material**: Generate new API keys/signing keys for the new agent team.
2. **Write to secret store**: Create/overwrite `VENEO_AGENT_CREDENTIALS_SECRET` with the new values as a *new version* (do not delete previous).
3. **Update staging**: Deploy staging with the new secret version; run contract tests/E2E.
4. **Cutover production**
   - Update production to reference the new secret version.
   - Keep the old version available for immediate rollback.
5. **Verify**: Confirm authentication succeeds in canary (see §6) and monitor for 30–60 minutes.
6. **Revoke old keys**: Once stable, revoke the prior credentials and mark the rotation complete.

## 6) Verification via contract tests & E2E

- **Contract tests**: Add/extend contract tests that cover:
  - Parameter-set selection when `FEATURE_VENEO_AGENT_TEAM=true`.
  - Tool whitelist enforcement via `VENEO_AGENT_SUPPORTED_TOOLS`.
  - Token cap honoring `VENEO_AGENT_MAX_TOKENS`.
  - Credential fetch using `VENEO_AGENT_CREDENTIALS_SECRET`.
- **E2E**:
  - Run a full Veneo chat session with the flag on; verify responses respect the new parameter set.
  - Exercise a representative tool call (from the whitelist) and ensure blocked tools fail gracefully.
  - Measure latency and token usage vs. baseline.
- **Promotion criteria**: All contract tests pass, E2E success rate ≥ existing chat baseline, and no P1/P2 regressions in canary.

## 7) Known limitations for the new team

- **Max tokens**: Enforced via `VENEO_AGENT_MAX_TOKENS`; exceeding model limits will truncate or fail requests.
- **Unsupported tools**: Only tools listed in `VENEO_AGENT_SUPPORTED_TOOLS` are callable; others must be added intentionally.
- **Model/parameter drift**: Changing `VENEO_AGENT_PARAM_SET` without staging verification may alter safety/quality; always re-run contract + E2E.
- **Fallback behavior**: If the feature flag is off or misconfigured, traffic reverts to the legacy general chat path.

## 8) Quick-start summary

1. Set environment: export `FEATURE_VENEO_AGENT_TEAM=true`, `VENEO_AGENT_PARAM_SET=veneo-chat-v2`, and `VENEO_AGENT_CREDENTIALS_SECRET=<secret path>`.
2. Cap tokens and tools: set `VENEO_AGENT_MAX_TOKENS` and `VENEO_AGENT_SUPPORTED_TOOLS`.
3. Deploy to staging, run contract tests + E2E, then canary.
4. Monitor metrics with `team=veneo-new` tags; roll forward/backward via the flag.
