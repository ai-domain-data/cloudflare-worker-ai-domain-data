# Cloudflare Worker for AI Domain Data Standard

A production-ready Cloudflare Worker that serves `domain-profile.json` files according to the [AI Domain Data Standard](https://ai-domain-data.org) v0.1.1.

## Features

- ✅ Serves `/.well-known/domain-profile.json` with proper CORS headers
- ✅ Configurable via environment variables or Cloudflare KV
- ✅ Built-in validation against the AIDD schema
- ✅ TypeScript with full type safety
- ✅ Production-ready with proper caching headers
- ✅ Zero dependencies (pure TypeScript)

## Quick Start

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Edit `wrangler.toml` or set environment variables in the Cloudflare dashboard:

```toml
[vars]
AIDD_NAME = "Your Site Name"
AIDD_DESCRIPTION = "Your site description"
AIDD_WEBSITE = "https://example.com"
AIDD_CONTACT = "contact@example.com"
AIDD_LOGO = "https://example.com/logo.png"  # Optional
AIDD_ENTITY_TYPE = "Organization"  # Optional
```

### 3. Deploy

```bash
npm run deploy
```

### 4. Configure Route

In the Cloudflare dashboard, set up a route:
- **Route:** `example.com/.well-known/domain-profile.json`
- **Worker:** `ai-domain-data-worker`

Or use Workers Routes with a custom domain.

## Configuration

### Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `AIDD_NAME` | Yes | Site/organization name |
| `AIDD_DESCRIPTION` | Yes | Description of the site |
| `AIDD_WEBSITE` | Yes | Website URL |
| `AIDD_CONTACT` | Yes | Contact email or URL |
| `AIDD_SPEC` | No | Spec version URL (default: `https://ai-domain-data.org/spec/v0.1`) |
| `AIDD_LOGO` | No | Logo URL |
| `AIDD_ENTITY_TYPE` | No | Entity type (Organization, Person, Blog, etc.) |
| `AIDD_JSONLD` | No | JSON-LD object as JSON string |

### Using Cloudflare KV (Optional)

For dynamic updates or multiple profiles, you can use KV storage:

1. Create a KV namespace in Cloudflare dashboard
2. Add the binding to `wrangler.toml`:

```toml
[[kv_namespaces]]
binding = "AIDD"
id = "your-kv-namespace-id"
```

3. Store the profile JSON in KV with key `profile`:

```javascript
// Via Cloudflare dashboard or API
await env.AIDD.put('profile', JSON.stringify({
  spec: "https://ai-domain-data.org/spec/v0.1",
  name: "Your Site",
  description: "Description",
  website: "https://example.com",
  contact: "contact@example.com"
}));
```

The worker will check KV first, then fall back to environment variables.

## Development

### Local Development

```bash
npm run dev
```

This starts a local development server. You'll need to set environment variables in `wrangler.toml` or use `wrangler dev --var` flags.

### View Logs

```bash
npm run tail
```

## Example Response

```json
{
  "spec": "https://ai-domain-data.org/spec/v0.1",
  "name": "Example Site",
  "description": "A description of the site",
  "website": "https://example.com",
  "contact": "contact@example.com",
  "logo": "https://example.com/logo.png",
  "entity_type": "Organization",
  "jsonld": {
    "@context": "https://schema.org",
    "@type": "Organization",
    "name": "Example Site"
  }
}
```

## Validation

The worker automatically validates the domain profile against the AIDD schema. If validation fails, it returns a 500 error with details:

```json
{
  "error": "Invalid domain profile",
  "errors": [
    "Missing or invalid \"name\" field"
  ]
}
```

## CORS

The worker includes CORS headers to allow cross-origin requests:

- `Access-Control-Allow-Origin: *`
- `Access-Control-Allow-Methods: GET, OPTIONS`
- `Access-Control-Allow-Headers: Content-Type`

This allows tools like the [AI Domain Data Checker](https://ai-domain-data.org/checker) to fetch profiles from any domain.

## Caching

The worker sets `Cache-Control: public, max-age=300` (5 minutes) to balance freshness with performance. Adjust as needed for your use case.

## Deployment Options

### Option 1: Workers Routes (Recommended)

1. Deploy the worker: `npm run deploy`
2. In Cloudflare dashboard → Workers & Pages → Routes
3. Add route: `example.com/.well-known/domain-profile.json`
4. Select your worker

### Option 2: Custom Domain

1. Deploy the worker
2. Add a custom domain in Workers & Pages
3. The worker will automatically handle `/.well-known/domain-profile.json`

**Important:** The AI Domain Data Standard requires the profile to be served at the main domain's `/.well-known/domain-profile.json` path. Tools and resolvers will check the main domain, not subdomains. Ensure your route configuration points to your main domain.

## Testing

Test your deployment:

```bash
curl https://example.com/.well-known/domain-profile.json
```

Or use the [AI Domain Data Checker](https://ai-domain-data.org/checker).

## Related Projects

- [AI Domain Data Standard](https://ai-domain-data.org) - The specification
- [WordPress Plugin](https://wordpress.org/plugins/ai-domain-data/) - WordPress implementation
- [Jekyll Plugin](https://github.com/ai-domain-data/jekyll-ai-domain-data) - Jekyll implementation
- [GitHub Action](https://github.com/ai-domain-data/ai-domain-data-validate-action) - Validation action

## License

MIT

## Contributing

Issues and pull requests welcome at https://github.com/ai-domain-data/spec

