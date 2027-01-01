# Next.js & Sanity integration rules

Fetch on the server with `sanityFetch()` from `@libs/sanity/client`. It uses ISR: `revalidate` defaults to 60 seconds, and passing `tags` turns time-based revalidation off.

```typescript
const data = await sanityFetch({ query: PAGE_QUERY, params: { slug: '/' } });
```

## Caching & revalidation

### Choosing an approach

| Scenario                                 | Approach                        |
| ---------------------------------------- | ------------------------------- |
| Static marketing pages, rarely updated   | Time-based revalidation         |
| Blog posts, products with frequent edits | Tag-based revalidation          |
| Critical accuracy (stock levels, prices) | Path-based + short revalidation |

### Debugging: enable fetch logging

See every fetch with cache HIT/MISS status:

```typescript
// next.config.mjs
const nextConfig = {
  logging: {
    fetches: {
      fullUrl: true,
    },
  },
};
```

Console output shows cache status:

```text
GET /posts 200 in 39ms
 │ GET https://...apicdn.sanity.io/... 200 in 5ms (cache hit)
```

### Sanity CDN vs API

| Setting         | Speed  | Freshness            | Use When                         |
| --------------- | ------ | -------------------- | -------------------------------- |
| `useCdn: true`  | Fast   | May have brief delay | Default for all runtime fetches  |
| `useCdn: false` | Slower | Guaranteed fresh     | `generateStaticParams`, webhooks |

Override per-request:

```typescript
// For static generation, use API directly
export async function generateStaticParams() {
  const slugs = await client.withConfig({ useCdn: false }).fetch(SLUGS_QUERY);
  return slugs;
}
```

### Time-based revalidation

Simple and predictable. Good for content that changes infrequently.

```typescript
const posts = await sanityFetch({
  query: POSTS_QUERY,
  revalidate: 3600, // Revalidate every hour
});
```

**The "Typo Problem":** With time-based only, content authors may wait up to an hour to see changes. Use webhooks for instant updates.

### Path-based revalidation

Surgically revalidate specific routes when documents change.

**1. Create API Route:**

```typescript
// src/app/api/revalidate/path/route.ts
import { revalidatePath } from 'next/cache';
import { type NextRequest, NextResponse } from 'next/server';
import { parseBody } from 'next-sanity/webhook';
import { ENV } from 'varlock/env';

type WebhookPayload = { path?: string };

export async function POST(req: NextRequest) {
  try {
    const { isValidSignature, body } = await parseBody<WebhookPayload>(
      req,
      ENV.SANITY_REVALIDATE_SECRET,
      true, // Add delay to allow CDN to update
    );

    if (!isValidSignature) {
      return new Response('Invalid signature', { status: 401 });
    }
    if (!body?.path) {
      return new Response('Missing path', { status: 400 });
    }

    revalidatePath(body.path);
    return NextResponse.json({ revalidated: body.path });
  } catch (err) {
    return new Response((err as Error).message, { status: 500 });
  }
}
```

**2. Create GROQ-Powered Webhook:**

- URL: `https://yoursite.com/api/revalidate/path`
- Filter: `_type in ["post"]`
- Projection: `{ "path": "/posts/" + slug.current }`
- Add `SANITY_REVALIDATE_SECRET` to webhook, `.env.schema` and `.env.local`

### Tag-based revalidation

"Update once, revalidate everywhere" - best for referenced content.

**1. Tag Your Queries:**

```typescript
// Posts index - revalidate when ANY post, author, or category changes
const posts = await sanityFetch({
  query: POSTS_QUERY,
  tags: ['post', 'author', 'category'],
});

// Individual post - more granular, includes slug-specific tag
const post = await sanityFetch({
  query: POST_QUERY,
  params,
  tags: [`post:${params.slug}`, 'author', 'category'],
});
```

**2. Create API Route:**

```typescript
// src/app/api/revalidate/tag/route.ts
import { revalidateTag } from 'next/cache';
import { type NextRequest, NextResponse } from 'next/server';
import { parseBody } from 'next-sanity/webhook';
import { ENV } from 'varlock/env';

type WebhookPayload = { tags: string[] };

export async function POST(req: NextRequest) {
  try {
    const { isValidSignature, body } = await parseBody<WebhookPayload>(
      req,
      ENV.SANITY_REVALIDATE_SECRET,
      true,
    );

    if (!isValidSignature) {
      return new Response('Invalid signature', { status: 401 });
    }
    if (!Array.isArray(body?.tags) || !body.tags.length) {
      return new Response('Missing tags', { status: 400 });
    }

    body.tags.forEach(tag => revalidateTag(tag, { expire: 0 }));
    return NextResponse.json({ revalidated: body.tags });
  } catch (err) {
    return new Response((err as Error).message, { status: 500 });
  }
}
```

**3. Create GROQ-Powered Webhook:**

- URL: `https://yoursite.com/api/revalidate/tag`
- Filter: `_type in ["post", "author", "category"]`
- Projection: `{ "tags": [_type, _type + ":" + slug.current] }`

### Stale data after webhook?

Webhooks fire _before_ Sanity CDN updates. If you see stale data:

1. **Add delay** - Pass `true` as third arg to `parseBody`
2. **Or bypass CDN** - Set `useCdn: false` in client config (use sparingly)

## Error handling

Use `notFound()` for missing documents. Common errors:

| Error              | Cause                 | Solution                           |
| ------------------ | --------------------- | ---------------------------------- |
| 401 Unauthorized   | Invalid/missing token | Check `SANITY_READ_TOKEN`          |
| 403 Forbidden      | CORS not configured   | Add URL to CORS origins            |
| Query syntax error | Invalid GROQ          | Test in Vision plugin first        |
| Empty result       | Wrong filter/params   | Log params, check `_type` spelling |

```typescript
import { notFound } from 'next/navigation'

export default async function PostPage({ params }: Props) {
  const data = await sanityFetch({ query: POST_QUERY, params: await params })
  if (!data) notFound()
  return <Post data={data} />
}
```
