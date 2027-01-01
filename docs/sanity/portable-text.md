# Sanity Portable Text rules

Portable Text is Sanity's rich text format, used for content like article bodies (`body[]`). This guide covers rendering and creating custom PTE components.

## The component

Use the `PortableText` component from `@portabletext/react`.

```typescript
import { PortableText } from "@portabletext/react";

export function Content({ value }: { value: any }) {
  return <PortableText value={value} components={components} />;
}
```

## Custom components (`components` prop)

**Always** define a typed components object to handle custom blocks, marks, and list styles.

```typescript
import { type PortableTextComponents } from "@portabletext/react";

const components: PortableTextComponents = {
  // 1. Block styles (paragraphs, headings)
  block: {
    h1: ({ children }) => <h1>{children}</h1>,
    h2: ({ children }) => <h2>{children}</h2>,
    blockquote: ({ children }) => <blockquote>{children}</blockquote>,
  },

  // 2. Custom types (non-text blocks like images, videos)
  types: {
    image: ({ value }) => <SanityImage value={value} />,
    callToAction: ({ value }) => <Button href={value.url}>{value.text}</Button>,
  },

  // 3. Marks (inline decorators and annotations)
  marks: {
    strong: ({ children }) => <strong>{children}</strong>,
    em: ({ children }) => <em>{children}</em>,
    link: ({ children, value }) => {
      const rel = !value.href.startsWith("/") ? "noreferrer noopener" : undefined;
      return <a href={value.href} rel={rel}>{children}</a>;
    },
  },

  // 4. Lists
  list: {
    bullet: ({ children }) => <ul>{children}</ul>,
    number: ({ children }) => <ol>{children}</ol>,
  },
};
```

## Component categories

Portable Text has three types of custom components, each with different patterns:

| Type             | Examples                   | Pattern                           |
| ---------------- | -------------------------- | --------------------------------- |
| **Block styles** | h1, h2, blockquote, normal | Text blocks with `children` prop  |
| **Custom types** | image, video, callToAction | Non-text blocks with `value` prop |
| **Marks**        | link, strong, productRef   | Inline annotations wrapping text  |

## Creating block style components

Block styles are text blocks like headings and paragraphs. For simple styling, inline components work fine:

```typescript
block: {
  h2: ({ children }) => <h2>{children}</h2>,
  normal: ({ children }) => <p>{children}</p>,
}
```

## Creating custom type components

Custom types are non-text blocks like images, videos, or CTAs embedded in rich text.

### Schema definition

```typescript
// schemaTypes/objects/pteImageBlock.ts
import { defineType, defineField } from 'sanity';

export const pteImageBlock = defineType({
  name: 'pteImage',
  title: 'Image',
  type: 'object',
  fields: [
    defineField({ name: 'image', type: 'image', options: { hotspot: true } }),
    defineField({ name: 'caption', type: 'string' }),
    defineField({
      name: 'alt',
      type: 'string',
      validation: rule => [rule.required()],
    }),
  ],
  preview: {
    select: { title: 'caption', media: 'image' },
  },
});
```

### Register in body schema

```typescript
defineField({
  name: 'body',
  type: 'array',
  of: [
    defineArrayMember({ type: 'block' }), // Standard text
    defineArrayMember({ type: 'pteImage' }), // Custom image block
    defineArrayMember({ type: 'pteVideo' }), // Custom video block
  ],
});
```

### Frontend component

```typescript
// PteImageComponent.tsx
'use client'

type PteImageProps = {
  value: {
    _key: string
    image: any
    caption?: string
    alt: string
  }
}

export function PteImageComponent({ value }: PteImageProps) {
  if (!value.image) return null

  return (
    <figure>
      <SanityImage value={value.image} alt={value.alt} />
      {value.caption && (
        <figcaption>{value.caption}</figcaption>
      )}
    </figure>
  )
}

// Register in components
const components: PortableTextComponents = {
  types: {
    pteImage: PteImageComponent,
  },
}
```

## Creating mark components

Marks are inline annotations that wrap text - links, highlights, or custom references.

### Schema definition (annotation)

```typescript
// In your block configuration
defineField({
  name: 'body',
  type: 'array',
  of: [
    {
      type: 'block',
      marks: {
        decorators: [
          { title: 'Strong', value: 'strong' },
          { title: 'Emphasis', value: 'em' },
          { title: 'Highlight', value: 'highlight' },
        ],
        annotations: [
          {
            name: 'link',
            type: 'object',
            title: 'Link',
            fields: [
              { name: 'href', type: 'url', title: 'URL' },
              {
                name: 'openInNewTab',
                type: 'boolean',
                title: 'Open in new tab',
              },
            ],
          },
          {
            name: 'productRef',
            type: 'object',
            title: 'Product Reference',
            fields: [
              { name: 'product', type: 'reference', to: [{ type: 'product' }] },
            ],
          },
        ],
      },
    },
  ],
});
```

### Frontend component

```typescript
// LinkMark.tsx
type LinkMarkProps = {
  children: React.ReactNode
  value: {
    href: string
    openInNewTab?: boolean
  }
}

export function LinkMark({ children, value }: LinkMarkProps) {
  const { href, openInNewTab } = value
  const target = openInNewTab ? '_blank' : undefined
  const rel = openInNewTab ? 'noopener noreferrer' : undefined

  return (
    <a href={href} target={target} rel={rel}>
      {children}
    </a>
  )
}

// Register in components
const components: PortableTextComponents = {
  marks: {
    link: LinkMark,
    highlight: ({ children }) => <mark>{children}</mark>,
  },
}
```

## GROQ fragment for PTE

When querying documents with Portable Text, expand custom blocks:

```groq
*[_type == "article" && slug.current == $slug][0]{
  ...,
  body[]{
    ...,
    _type == "pteImage" => {
      ...,
      "imageUrl": image.asset->url
    },
    _type == "pteVideo" => {
      ...,
      video->{ title, url }
    }
  }
}
```

For Visual Editing in Portable Text, see [Visual editing](visual-editing.md).

## Type safety

When using TypeGen, the Portable Text value usually has a complex generated type. You can often use `any` or `PortableTextBlock[]` for the _prop_, but cast specific blocks if needed.

```typescript
import { type PortableTextBlock } from '@portabletext/types';

type Props = {
  value: PortableTextBlock[];
};
```

## Best practices

- **Handling Nulls:** Always check if `value` exists and is an array before rendering.
- **Keys:** The `PortableText` component handles React keys automatically using the `_key` from Sanity. Do not add keys manually.
- **Separate from Page Builder:** PTE blocks live in `body[]` (rich text fields), not `pageBuilder[]` (page layout). Keep these patterns separate.
