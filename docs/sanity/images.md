# Sanity image rules

## Schema definition

**Always** enable `hotspot: true`. This allows editors to control cropping and the focal point.

```typescript
defineField({
  name: 'mainImage',
  title: 'Main Image',
  type: 'image',
  options: {
    hotspot: true, // CRITICAL
  },
  fields: [
    defineField({
      name: 'alt',
      type: 'string',
      title: 'Alternative Text',
      validation: rule => [
        rule.required().warning('Alt text is important for SEO'),
      ],
    }),
  ],
});
```

## URL builder (`urlFor`)

Use `urlFor` from `@libs/sanity/assets/image` to generate optimized URLs (resize, crop, format).

**Usage:** The URL builder automatically uses hotspot/crop data when available:

```typescript
const imageUrl = urlFor(mainImage)
  .width(800)
  .height(600)
  .fit('crop') // Respects hotspot when cropping
  .url();
```

## Next.js image component pattern

Create a reusable `SanityImage` component that handles the `urlFor` logic and `next/image` props.

```typescript
import Image from 'next/image'
import { urlFor } from '@libs/sanity/assets/image'

interface SanityImageProps {
  value: any // SanityImageSource
  width?: number
  height?: number
  className?: string
  preload?: boolean
}

export function SanityImage({ value, width = 800, height, className, preload }: SanityImageProps) {
  if (!value?.asset) return null

  return (
    <Image
      className={className}
      src={urlFor(value)
        .width(width)
        .height(height || Math.round(width / 1.5)) // Default aspect ratio if no height
        .url()}
      alt={value.alt || ''}
      width={width}
      height={height || Math.round(width / 1.5)}
      preload={preload}
      // Optional: Use LQIP (Low Quality Image Placeholder)
      placeholder={value.asset.metadata?.lqip ? 'blur' : 'empty'}
      blurDataURL={value.asset.metadata?.lqip}
    />
  )
}
```

## Querying images

**Critical:** LQIP (Low Quality Image Placeholder) is **not automatic**. You must explicitly query it via `asset->{ metadata { lqip } }`. `IMAGE_FRAGMENT` in `fragments/base.ts` already does.

### Minimal query (no LQIP)

```groq
mainImage {
  asset->{ _id, url },
  alt
}
```

### Full query (with LQIP & dimensions)

```groq
mainImage {
  asset->{
    _id,
    url,
    metadata {
      lqip,                          // Base64 blur placeholder
      dimensions { width, height }   // For aspect ratio
    }
  },
  alt,
  hotspot,  // Include if using hotspot cropping
  crop      // Include if using cropping
}
```

**Why this matters:** Without querying `metadata.lqip`, the `blurDataURL` in your component will be `undefined` and the blur effect won't work.

## Performance tips

- **Auto Format:** Sanity CDN automatically serves WebP/AVIF if the browser supports it (no need to specify `.format('webp')` manually in most cases, but `next/image` handles this too).
- **Sizing:** Always request the exact size you need using `.width()` and `.height()` in `urlFor`. Don't download a 4000px image for a thumbnail.
