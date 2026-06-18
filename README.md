# codex-mcp-chatgpt-wrapper

A small compatibility shim for using `codex mcp-server` behind a ChatGPT MCP Connector over stdio, including Secure MCP Tunnel setups.

## Why

During connector registration, ChatGPT may send discovery probes that `codex mcp-server` does not currently answer in a registration-friendly way:

- duplicate `initialize` requests on the same stdio transport
- `resources/list`
- `prompts/list`
- `resources/templates/list`

`codex mcp-server` rejects duplicate initialization, which can surface in ChatGPT as a connector registration failure such as `424 Failed Dependency` with `initialize called more than once`.

This wrapper forwards normal traffic to `codex mcp-server`, but handles those registration probes locally:

- first `initialize`: forwarded to Codex and cached
- duplicate `initialize`: answered from the cached result
- duplicate `notifications/initialized`: dropped
- resource/prompt list requests: answered as empty lists

## Install

Copy the wrapper somewhere executable:

```bash
install -m 0755 codex-mcp-chatgpt-wrapper ~/.local/bin/codex-mcp-chatgpt-wrapper
```

Make sure `codex` is available on `PATH`, or set `CODEX_BIN`:

```bash
export CODEX_BIN=/path/to/codex
```

## Example tunnel-client profile

Point your stdio MCP command at the wrapper instead of directly at `codex mcp-server`.

```yaml
mcp:
  max_concurrent_requests: 1
  commands:
    - channel: main
      command: "/path/to/codex-mcp-chatgpt-wrapper"
```

Then run your tunnel-client profile as usual:

```bash
tunnel-client run --profile local-stdio
```

## Debug logging

By default the wrapper does not write logs.

To enable lightweight method/id logging:

```bash
export CODEX_MCP_WRAPPER_LOG=/tmp/codex-mcp-chatgpt-wrapper.log
```

The wrapper intentionally does not log full JSON-RPC payloads.

## Notes

- Use ChatGPT Connector auth type `None` / `No authentication` unless your MCP server explicitly provides OAuth discovery.
- The wrapper is intentionally narrow. It is meant to smooth connector registration for `codex mcp-server`, not to implement a full MCP proxy.

## License

MIT
