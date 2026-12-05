# provider-kaeso (Kaeso)

Compare a Claude model and a DeepSeek model through a self-hosted [Kaeso](https://kaeso.app) gateway, using promptfoo's OpenAI-compatible provider and one Kaeso API key.

## Usage

```bash
npx promptfoo@latest init --example provider-kaeso
cd provider-kaeso
```

Set `KAESO_BASE_URL` to your install's address, such as `https://kaeso.example.com`, and `KAESO_API_KEY` to an API key of your Kaeso project. Replace the model names with models in that project if they differ. Then run:

```bash
npx promptfoo@latest eval
```

Both providers send a `kaeso-tags` header, so Kaeso's request logs can filter this eval's requests by the `promptfoo` tag. `showThinking: false` keeps DeepSeek's reasoning out of the graded answer.

See the [provider guide](https://www.promptfoo.dev/docs/providers/kaeso/) for configuration details.
