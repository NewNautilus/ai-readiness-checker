[AI Readiness Checker](https://apify.com/alizarin_refrigerator-owner/ai-readiness-checker?fpr=data)

# AI Readiness Checker - Howl IQ

Analyze websites for AI readiness. Check if your site is optimized for ChatGPT, Claude, Perplexity, and other AI systems. Get actionable recommendations.

**BYOK (Bring Your Own Key)** -- you provide your own API credentials.

---

## Before You Start

This actor requires your own API credentials to fetch real data.

**Where to get your key:** Optional: Supabase service role key to save results to database. Leave empty to only output to Apify dataset.

You can test with **Demo Mode** first (free, no key needed) to see the output format before committing.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true,
  "url": "https://example.com",
  "urls": "https://example.com"
}
```

### Run with real data

```
{
  "demoMode": false,
  "url": "https://example.com",
  "urls": "https://example.com",
  "supabaseServiceKey": "YOUR_API_KEY_HERE"
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `url` | string | - | No | Single URL to check for AI readiness |
| `urls` | array | - | No | Array of URLs to analyze (for batch processing) |
| `demoMode` | boolean | `true` | No | Run with sample data to test the actor without making real requests |
| `supabaseServiceKey` | string | - | Yes* | Optional: Supabase service role key to save results to database. Leave empty to only output to Apify dataset. |
| `webhookUrl` | string | - | No | Optional: URL to receive webhook notifications when analysis completes. Results will be POSTed as JSON. |

*Required when Demo Mode is off.

---

## Pricing

This actor uses **pay-per-event** billing:

| Event | Description | Price |
| --- | --- | --- |
| URL Analyzed | Each URL analyzed for AI readiness | $0.02 |

**Demo mode is free** -- no charges for sample data.

---

## Troubleshooting

### "API key is required"

You have Demo Mode turned **off** but didn't provide an API key. Either:

- Turn Demo Mode **on** to test with sample data
- Add your API key in the input

### "API error 403" or "Unauthorized"

Your API key is invalid, expired, or doesn't have access to this specific API endpoint. Double-check your key and account permissions.

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- API key without proper permissions
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**