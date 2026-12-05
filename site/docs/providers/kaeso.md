---
title: Kaeso
sidebar_label: Kaeso
description: Compare models from several providers in promptfoo through a self-hosted Kaeso gateway, using the OpenAI-compatible provider and a single Kaeso API key.
---

# Kaeso

[Kaeso](https://kaeso.app) is an open-source AI gateway that you host yourself. It serves every model in a Kaeso project through an [OpenAI-compatible API](https://docs.kaeso.app/api/model-api), whichever provider runs the model. Use promptfoo's [OpenAI provider](/docs/providers/openai/) with your install's address and a Kaeso API key.

## Setup

Create an API key in your Kaeso project and set `KAESO_API_KEY`. Set `KAESO_BASE_URL` to your install's address, such as `https://kaeso.example.com`.

```yaml
providers:
  - id: openai:chat:claude-haiku-4-5
    config:
      apiBaseUrl: '{{env.KAESO_BASE_URL}}/v1'
      apiKeyEnvar: KAESO_API_KEY
```

The part after `openai:chat:` is a model name from your Kaeso project: a model ID such as `claude-haiku-4-5`, a `provider/model` name such as `anthropic/claude-haiku-4-5`, or an alias. `GET /v1/models` lists the names your key can call.

## Configuration

- `showThinking: false` keeps a reasoning model's thinking out of the answer that assertions check.
- Add a `kaeso-tags` header to find an eval's requests in Kaeso's request logs:

```yaml
providers:
  - id: openai:chat:claude-haiku-4-5
    config:
      apiBaseUrl: '{{env.KAESO_BASE_URL}}/v1'
      apiKeyEnvar: KAESO_API_KEY
      headers:
        kaeso-tags: promptfoo
```

A tag has 1 to 64 lowercase letters, digits, `.`, `_`, `:` and `-`. Kaeso rejects other tags with a 400 error.

See the [Kaeso guide for promptfoo](https://docs.kaeso.app/integrations/promptfoo) for more.

## Example

The [provider-kaeso example](https://github.com/promptfoo/promptfoo/tree/main/examples/provider-kaeso) compares a Claude model and a DeepSeek model through the same Kaeso key.
