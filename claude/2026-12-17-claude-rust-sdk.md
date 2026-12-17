---
titel: Officiellt Rust-SDK för Claude API (beta)
datum: 2026-12-17
kalla: https://claude.com/changelog/rust-sdk-for-claude-api
nyhetsbrev: TLDR Dev
taggar: [claude-api, sdk, rust, streaming, opentelemetry]
relevans: medel
---

Lästa källor: changeloggen (2026-12-16) och dokumentationen <https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust>.

## Sammanfattning

Anthropic har släppt ett officiellt Rust-SDK för Claude API i publik beta (crate `anthropic`, repo `anthropics/anthropic-sdk-rust`). Det har typade anrop och svar, streaming, tool use, structured outputs, automatiska retries och OpenTelemetry-spårning, och fungerar mot Claude API, Amazon Bedrock, Claude Platform on AWS, Google Cloud (Vertex) och Microsoft Foundry. Före version 1.0 kan minor-releaser innehålla brytande ändringar.

## Nyckelpunkter

- Installation: `cargo add anthropic` och `cargo add tokio --features macros,rt-multi-thread`. Kräver Rust 1.94.1+.
- Skickar API-version `2026-10-21`.
- Retries: som standard två omförsök (tre försök) vid anslutningsfel, timeout, 408, 409, 429 och 5xx – `max_retries()`. Timeout 10 min som standard – `timeout()`.
- SDK:t ger fel för stora `max_tokens` om anropet inte streamas.
- Cargo-features: `schemars` (structured outputs/tool-scheman), `bedrock`, `aws`, `vertex`, `google-cloud`, `foundry`, `opentelemetry-0_33`, `test-util` (mock-klient), `admin`, `native-tls`.
- Loggning via `tracing`: `RUST_LOG=anthropic=debug`.

## Konkret: kommandon, inställningar, exempel

```rust
use anthropic::Client;
use anthropic::types::messages::{MessageCreateParams, MessageParam};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?; // läser ANTHROPIC_API_KEY
    let params = MessageCreateParams::new(
        "claude-opus-5-5",
        [MessageParam::user("Hello, Claude")],
        1024,
    );
    let message = client.messages().create(params).await?;
    println!("{}", message.text());
    Ok(())
}
```

- Streaming: `client.messages().create_stream(params).accumulate().await?` och sedan `final_message()`. Att släppa strömmen avbryter den.
- Structured output: `client.messages().parse::<T>(params)` med feature `schemars`.
- Tool use: `Tool::new(...)` med schema från `schemars`, `parse_input::<T>()`, `result()`/`error_result()`.
- Fel: matcha `CallError::Api` (t.ex. `ApiErrorKind::RateLimit`) och `CallError::Decode`.
- Beta-funktioner via `client.beta()` och `add_beta(AnthropicBeta::...)`.

## Begränsningar

- Beta – brytande ändringar möjliga före 1.0.
- Inget versionsnummer angavs på de lästa sidorna.

## Så kan Martin använda det

- Martins stack är TypeScript, så direkt nytta är liten. Relevant om ett CLI-verktyg eller en snabb bakgrundstjänst (t.ex. för att bearbeta stora dataexporter till adon-crm) ska skrivas i Rust.
- Retry- och timeoutstandarden (2 omförsök, 10 min) och "stor max_tokens kräver streaming" gäller i praktiken även TypeScript-SDK:t – bra att ha i åtanke för långa anrop i Next.js-route handlers.
