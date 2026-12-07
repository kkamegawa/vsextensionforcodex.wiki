# MCP Authentication Diagnostics and Config-Derived Environment Variables

Date: 2026-12-07
Status: Approved design and plan (2026-12-07).

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/mcp-authentication-diagnostics_ja)

## Summary

Resolve environment-variable references from the effective Codex MCP configuration before starting the local App Server, record metadata-only MCP diagnostics, and give bug reporters a clear way to provide reproducible environment details and optional logs.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #381](https://github.com/kkamegawa/vsextensionforcodex/issues/381) |

## Background

Issue #381 reports that an enterprise HTTP MCP gateway returns 401 in Visual Studio extension 0.6.0 while Codex CLI 0.174.0 succeeds. The Worker starts the local App Server with a curated child-process environment. Custom variables referenced by MCP configuration were not included, so the App Server could not authenticate with the gateway.

## Design

- Use `CODEX_HOME/config.toml` when `CODEX_HOME` is set, otherwise use `%USERPROFILE%/.codex/config.toml`, and inspect project `.codex/config.toml` files. Discover candidate server names without starting an App Server or contacting an MCP endpoint; ask the Codex CLI to resolve each candidate's effective trusted configuration.
- Forward only present values referenced by enabled MCP entries: `bearer_token_env_var`, `env_http_headers`, local `env_vars`, and HTTP header-helper environment references. Skip remote-only references. Preserve the fixed system-variable allowlist and reject selected runtime, loader, TLS-verification, Git-execution, and extension-control variables.
- Keep `CODEX_VS_MCP_ENV_ALLOWLIST` only as an evaluation override. When present, its comma-separated names replace config-derived references. Do not write override contents, resolved names, or values to diagnostics.
- Record MCP lifecycle and OAuth outcomes as fixed metadata stages, including a numeric HTTP status when available. Never include server identity, URLs, headers, payloads, environment-variable names or values, or raw errors. Support filtering to MCP events only.
- Keep the bug report form English-only. Require OS, Visual Studio, extension, and Codex CLI versions; link the diagnostic manual and recommend an optional ZIP attachment containing metadata-only event logs.

## Implementation phases

1. Resolve bounded MCP environment-variable references from Codex configuration before local App Server startup and apply the evaluation-only override.
2. Add privacy-safe MCP lifecycle and OAuth event stages that can be captured without unrelated event records.
3. Update diagnostic guidance and add the English-only bug report issue form with required environment versions and optional log-artifact instructions.
4. Build the Release solution and review the implementation, diagnostic privacy, documentation, and issue form.

## Verification

- The Release solution build completed with 0 warnings and 0 errors.
- Automated tests were not run for this task.
- The enterprise gateway runtime reproduction remains to be confirmed with the reporter's environment. The issue form recommends an optional metadata-only diagnostic ZIP to support that follow-up.
