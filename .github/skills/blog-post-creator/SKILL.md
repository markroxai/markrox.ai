---
name: blog-post-creator
description: Create a complete blog post for this Gatsby site from the author's ideas and references, following templates/index.md and adding a 4:3 cover image. Use when drafting or publishing a blog post.
---

# Blog Post Creator

Create a polished, source-grounded post for this repository. The post belongs in `src/posts/YYYY-MM-DD-{slug}/` and follows `templates/index.md`.

## Gather the brief

Before creating files, ask for any information the user has not already provided. Ask in one concise message, and accept partial answers:

- Topic and main point or takeaway.
- Notes, examples, personal experience, or details the user wants included. Never invent the author's experience, opinions, or claims.
- Intended readers and what they should learn or do.
- References, URLs, documents, or quotes to use. Say that references are optional; you can find and verify suitable sources when research tools are available.
- Preferred title, date, tags/categories, or cover-image idea, if they have preferences.

Do not ask again for information already in the conversation. If the topic or evidence is too vague to write accurately, ask a focused follow-up before drafting.

## Research and references

- Read user-provided references. When web research tools are available, find additional reputable sources for factual claims, preferring primary sources and current documentation.
- Verify that each source supports the claim and that its URL is real and relevant. Never fabricate citations, quotes, statistics, or source details.
- Cite sources inline where useful and list them as Markdown links under `## References`. Clearly distinguish sourced facts from analysis and the author's perspective.
- If research tools are unavailable and a claim needs outside verification, ask the user for sources or omit/qualify the claim.
- Do not reproduce substantial copyrighted text. Use only brief quotations when necessary, with a verified attribution and source; otherwise paraphrase.

## Write the post

1. Read `templates/index.md` and use it as the source of truth. Preserve its front-matter keys and section structure; replace every placeholder with finished content and remove placeholder text.
2. Use a clear, specific title; an accurate, concise excerpt; useful tags and a category; and a meaningful image alt description. Set the author to `Mark Roxberry`. Use the requested publication date or today's local date. Use the template's `featured: true` and `pinned: false` defaults unless the user requests otherwise.
3. Use an original descriptive subtitle by default. Only use a quotation if it is user-provided or verified and appropriately brief; never invent a quote or attribution.
4. Organize the article with descriptive headings, a clear narrative, and practical details. Preserve the author's voice without making up personal anecdotes or unsupported opinions. Use Mermaid diagrams in fenced `mermaid` blocks when they clarify the topic; check the diagram syntax and keep it compatible with this repository's Gatsby Mermaid plugin.
5. Include `## References` and the template's `## Credits` sections. Credit any quote and image accurately. If no external quote is used, state that in the quote credits rather than inventing one.

## Create the cover image

- Provide a polished, topic-relevant landscape image at exactly 4:3, preferably 800x600 pixels, saved as `post.png` in the post directory. The site's README specifies 800x600 post images.
- Prefer a newly generated, original image with a simple, minimal composition. Avoid unnecessary text, logos, recognizable copyrighted characters, and imitations of living artists or specific protected works. If using an image-generation tool, compose for a 4:3 crop with the main subject safely inside the frame, then crop/resize and verify the final dimensions.
- Do not claim that an AI-generated image is public domain or copyright-free; identify it as AI-generated in `### Image` credits.
- If using an existing image instead, only use one whose public-domain or CC0 status and source can be verified, and record its source and license in `### Image` credits. Do not use an image with unclear rights. If neither image generation nor a verified public-domain/CC0 image is available, ask the user how they want to proceed.

## Save and verify

- Create `src/posts/YYYY-MM-DD-{slug}/index.md` and its `post.png`. Use the publication date in the directory name as `YYYY-MM-DD`; make the slug lowercase, concise, and hyphen-separated. Check for an existing directory first and do not overwrite existing post content.
- Ensure the post's `postimage.src` is `post.png`, the alt text describes the image, the YAML front matter is valid, and no template placeholders remain.
- Confirm Mermaid fences are closed and source links are included. If practical, run the smallest relevant site build or validation command; report any validation that could not be run.
- Finish by telling the user the created directory and a brief summary of the post and its sources/image credits.
