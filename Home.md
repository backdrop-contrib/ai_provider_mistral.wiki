## AI Provider Mistral

Connect Backdrop’s AI features to Mistral models. Mistral can generate text, analyze images, transcribe speech, and extract text and tables from PDFs. Use it for chat, search embeddings, moderation, audio, or document OCR.

## Set up

1. Install and enable the provider module. Backdrop CMS 1.x, PHP 8.2 or later, and the AI module, plus the Key module.
2. Create a Mistral API key and save it as a Backdrop authentication key. Manage keys at `admin/config/system/keys`. [API credentials](https://console.mistral.ai/api-keys)
3. Open **AI settings** at `admin/config/ai/settings`, enable the provider, select your authentication key, and save.
4. Choose a default model for each operation you plan to use.

## Try it

Try a short chat request. To test document OCR with an agent, enable AI Tools and give the agent access to the `ai_mistral_ocr` tool. Use **Default models** at `admin/config/ai/settings/defaults` when the feature uses site-wide choices.

## Supported operations

| Operation | Supported | Notes |
|---|---|---|
| Chat | Yes | Streaming supported. |
| Completions | Yes | Sent as a single chat message; Mistral has no text-completions endpoint. |
| Tool calling | Yes | Standard `tools` / `tool_choice` payload. |
| Vision | Yes | Models that report the `vision` capability. |
| Embeddings | Yes | `mistral-embed`, `codestral-embed`. |
| Moderation | Yes | `mistral-moderation-*`, `shieldstral-*`. |
| Speech-to-text | Yes | Voxtral transcription models. Translation is not offered. |
| Text-to-speech | Yes | Voxtral TTS; the voice value is sent as `voice_id`. |
| Image generation | No | Mistral has no image generation endpoint. |
| Document OCR | Yes | Dedicated `/v1/ocr` endpoint, for PDFs — see below. |

Batch, agents, conversations and libraries are Mistral-specific endpoints
outside the shared adapter contract and are not exposed.

## Document OCR

Vision models read text out of images, and `ai_tools`' `ai_image_to_text` already
covers that for any provider. What Mistral adds is `/v1/ocr`, which reads
multi-page PDFs and returns markdown with tables — something a vision chat turn
cannot do.

It is a provider extra, not part of the shared adapter contract:

```php
$adapter = ai_provider_mistral_get_adapter();
$result = $adapter->ocr('https://example.com/report.pdf', '', ['pages' => '0-4']);
print $result['text'];
```

`ocr()` returns `text` (all page markdown joined), `pages` (raw page objects with
tables and image metadata), `model` and `pages_processed`. Pass
`['is_image' => TRUE]` for an image. Models come from `getOcrModels()` and
default to `mistral-ocr-latest`. They are kept out of the chat and vision model
lists: the API rejects them for chat outright.

When the `ai_tools` module is enabled, the same endpoint is available to agents
and the chatbot as the `ai_mistral_ocr` tool. It takes a managed `file_fid` or a
public `url` (PDF or image), an optional zero-based `pages` selection such as
`"0-4"` or `"0,2,5"`, and an optional `model`. Managed files are read through
their stream wrapper, so remote schemes such as `s3://` work. The tool only
appears when a Mistral API key is configured.

## Troubleshooting

- If document OCR is absent from the tool list, verify that AI Tools is enabled and a Mistral API key is configured.
- For PDFs, pass a managed file ID or a public URL that Mistral can fetch. Page numbers start at zero.
- If you need to transcribe audio, use a Voxtral transcription model. The integration supports transcription.

When reporting a problem, include the module version, operation, model ID, and error message. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_provider_mistral/issues)
