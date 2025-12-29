# Deployment Guide

## Quick Start

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure environment variables:**
   
   Edit `wrangler.toml` and add your configuration:
   ```toml
   [vars]
   AIDD_NAME = "Your Site Name"
   AIDD_DESCRIPTION = "Your site description"
   AIDD_WEBSITE = "https://example.com"
   AIDD_CONTACT = "contact@example.com"
   AIDD_LOGO = "https://example.com/logo.png"  # Optional
   AIDD_ENTITY_TYPE = "Organization"  # Optional
   ```

3. **Login to Cloudflare:**
   ```bash
   npx wrangler login
   ```

4. **Deploy:**
   ```bash
   npm run deploy
   ```

5. **Set up route in Cloudflare Dashboard:**
   - Go to Workers & Pages → Your Worker → Settings → Triggers
   - Add route: `example.com/.well-known/domain-profile.json`
   - Or use Workers Routes for custom domains

## Alternative: Using Cloudflare Dashboard

1. Deploy the worker via CLI or upload via dashboard
2. Go to Workers & Pages → Your Worker → Settings → Variables
3. Add environment variables:
   - `AIDD_NAME`
   - `AIDD_DESCRIPTION`
   - `AIDD_WEBSITE`
   - `AIDD_CONTACT`
   - (Optional) `AIDD_LOGO`, `AIDD_ENTITY_TYPE`, `AIDD_JSONLD`

4. Set up route as above

## Testing

After deployment, test with:

```bash
curl https://example.com/.well-known/domain-profile.json
```

Or use the [AI Domain Data Checker](https://ai-domain-data.org/checker).

## Using KV Storage (Advanced)

For dynamic updates:

1. Create KV namespace in Cloudflare dashboard
2. Add binding to `wrangler.toml`:
   ```toml
   [[kv_namespaces]]
   binding = "AIDD"
   id = "your-kv-namespace-id"
   ```
3. Store profile JSON in KV with key `profile`
4. Worker will use KV data instead of environment variables

