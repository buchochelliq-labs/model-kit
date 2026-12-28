# model-kit

A Rust library that asks a model a question, for any program. The model can run on your own
computer, behind a server, or through a command line tool you are already signed in to.

It has no prompts of its own and belongs to no one product. A `Product` says who is asking and
what to tell the model.

## What it can use

| Name in settings | What it is |
| --- | --- |
| `ollama` | Models on your own computer, or an Ollama server |
| `litellm` | A LiteLLM proxy, or anything else that speaks the OpenAI chat format |
| `github-copilot` | GitHub Models |
| `claude-code` | The Claude Code command. It runs with no tools and no MCP servers |
| `codex-cli` | The Codex command |
| `plugin` | Any command that reads a request and writes an answer |

Each can have fallbacks, which are tried in order if it fails.

## Use it

It is not on crates.io. Depend on a commit:

```toml
[dependencies]
model-kit = { git = "https://github.com/buchochelliq-labs/model-kit", rev = "<commit>" }
```

```rust
use model_kit::{build_provider, Product, ProviderConfig, ProviderRequest};

static PRODUCT: Product = Product {
    system_prompt: |_task| "You sort letters. Answer with one word.",
    agent_output: |_task| "Answer with one word.",
    ..Product::new("Sorter", "sorter")
};

let config = ProviderConfig {
    name: "ollama".into(),
    model: Some("gemma4:latest".into()),
    ..Default::default()
};
let provider = build_provider(&PRODUCT, &config, None)?;
let answer = provider.summarize(&ProviderRequest {
    task: "sort".into(),
    prompt: "Dear Sir or Madam".into(),
    ..Default::default()
});
if answer.failed() {
    eprintln!("{}", answer.content);
}
```

Environment variables start with the product's own name. `Product::new("Sorter", "sorter")`
reads `SORTER_MODEL_PROVIDER`, `SORTER_OLLAMA_MODEL` and so on.

If the model says how many tokens it used, the numbers are in the answer's `metadata`.

## Privacy

The `privacy` module has three modes for how much source content a model may see:

| Mode | Source content goes to |
| --- | --- |
| `metadata-only`, the default | no model |
| `local-summary-then-ai` | local models only, and only if every fallback is local too |
| `trusted-provider-patch` | the chosen model, wherever it runs |

**Your program has to apply the mode.** Ask `can_send_raw_patches_for_config` before you put
source content in a prompt. The library sends the prompt you give it.

`model_request_record` makes an audit record of what was sent, by hash and size, without the
content.

## Work on it

```sh
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
```

The tests need no model and no network. One of them checks that no product's wording gets into
the library.

The code came from [Verlato](https://github.com/buchochelliq-labs/verlato-core), which uses it.
Some of it follows Python's formatting exactly, so that Verlato's older audit records still match.

## Licence

[Apache-2.0](LICENSE)
