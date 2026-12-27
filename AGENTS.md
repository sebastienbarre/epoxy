# Instructions for agents

## CodeGraph usage

This project depends on the Open-XY SDK, maintained in a separate `open-xy` repository, which is most often found in `../../open-xy` relative to this project repository.

For structural questions concerning the SDK, including its implementation, call hierarchy, dependencies, and internal APIs, use the CodeGraph MCP tool `codegraph_explore`. Explicitly set `projectPath` to the absolute path of the local `open-xy` repository.

For questions concerning this project's own implementation, use the CodeGraph index of `epoxy`.

When a question involves both projects, query both indexes separately and distinguish their results.

Do not substitute grep, ripgrep, or filesystem searches for CodeGraph structural queries.
