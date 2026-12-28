# Changelog

## Unreleased

- The library has its own repository. It was `crates/model-kit` in
  [verlato-core](https://github.com/buchochelliq-labs/verlato-core), and its code is unchanged.
- The `<PRODUCT>_MODEL_PROVIDER` environment variable changes only the first provider. Before, it
  changed every fallback to the same provider, so a fallback never helped
  ([#6](https://github.com/buchochelliq-labs/model-kit/issues/6)).
- The Claude Code and Codex providers send the product's system prompt, as the others do. The text
  that they send has changed for a product that has one
  ([#7](https://github.com/buchochelliq-labs/model-kit/issues/7)).
- The Claude Code and Codex providers send the JSON schema in a request's `response_format`. Before,
  they asked for JSON that matches it and never showed it. For a plain word such as `json`, they now
  ask only for JSON. The text that they send has changed for both
  ([#8](https://github.com/buchochelliq-labs/model-kit/issues/8)).
