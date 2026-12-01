# Use config.toml Provider as the Default for New Conversations

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/config-default-provider_ja)

## Summary

Make the effective Codex app-server configuration the provider source for new conversations in the Visual Studio extension. The composer keeps its model picker but no longer offers a provider override or a default-provider action. Existing conversations continue to use their saved provider.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #350](https://github.com/kkamegawa/vsextensionforcodex/issues/350) |
| Sub-issue | [Issue #351](https://github.com/kkamegawa/vsextensionforcodex/issues/351) |
| Sub-issue | [Issue #352](https://github.com/kkamegawa/vsextensionforcodex/issues/352) |
| Sub-issue | [Issue #353](https://github.com/kkamegawa/vsextensionforcodex/issues/353) |

## Background

The composer currently allows a provider to be selected for each new conversation and can also change the configured default. Provider switching is useful to some users, but most conversations should follow the provider already configured for Codex. The provider control adds weight to the composer for an infrequent action.

## Design

- Remove the provider selector and default-provider action from the composer. Keep the model picker and other turn controls.
- For a new conversation, omit `modelProvider` from `model/list` and `thread/start`; the app-server resolves the provider from its effective Codex configuration.
- Keep saved conversations bound to their stored provider. Preserve the read-only provider display, model listing, gateway authentication, and provider error guidance for saved conversations and configuration failures.
- Do not add a Visual Studio provider setting or a file watcher. Verify when an external `config.toml` change becomes effective and record any app-server reconnect or restart requirement.

## Implementation phases

1. Update the 0.169 and 0.171 provider design documents in English and Japanese to describe config-default behavior. (#351)
2. Remove composer provider controls and ensure new-conversation model listing and thread start use the app-server default. Update focused UI and view-model tests while preserving saved-conversation provider behavior. (#352)
3. Build and run the relevant tests, verify the behavior in the Visual Studio 18.13 Experimental Instance, and record the observed config reload behavior and screenshot in `doc/task.md`. (#353)

## Verification

- Focused tests confirm new-conversation `model/list` and `thread/start` requests omit a provider override.
- Focused tests confirm saved conversations retain and display their stored provider.
- The Release solution build and relevant tests pass with warnings treated as errors.
- A Visual Studio 18.13 screenshot confirms the provider control is absent and the model picker remains available.
- The effective provider and any config reload requirement are recorded in `doc/task.md`.