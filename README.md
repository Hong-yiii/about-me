# My personal Blog developed on Next.js, Markdown, and TypeScript, Deployed on Vercel

[Visit my website](https://hongyiii.dev)

## Writing

Pi discovers the [hongyi-blog skill](.agents/skills/hongyi-blog/SKILL.md) in a trusted checkout of this repo. Run `/reload` if Pi was already open.

```text
/skill:hongyi-blog Pitch a follow-up to One_Laptop_Many_Agents from these notes: …
/skill:hongyi-blog Voice-edit the opening of drafts/my-post/post.md. Show me the diff first.
```

## How a post reaches the site

- **Draft:** work in `drafts/<topic>/`, outside the site loader. This is not private storage. Every `_posts/*.md` is included, even with `preview: true` or no entry in `postOrder.json`.
- **Homepage:** [Index](src/app/page.tsx) calls [getMainIntroduction and getAllPosts](src/lib/api.ts). `_mainIntroduction/main_introduction.md` feeds `HeroPost` (“So what do I build?”). `getPostSlugs` → `getPostBySlug` reads the posts; [postOrder.json](postOrder.json) sorts them for `MoreStories` → `PostPreview` (“What I've Done!”). Unlisted slugs come last.
- **Article:** [the post route](src/app/posts/%5Bslug%5D/page.tsx) uses `getAllPosts` for `generateStaticParams`. `Post` and `generateMetadata` call `getPostBySlug`, which also finds the introduction. Frontmatter feeds `PostHeader` and link previews; the body goes through [markdownToHtml](src/lib/markdownToHtml.ts) → `PostBody`.
- **When approved:** match the [existing frontmatter](_posts/One_Laptop_Many_Agents.md), put assets under `public/assets/blog/<slug>/` and use `/assets/blog/<slug>/…` in Markdown. The filename without `.md` is the case-sensitive `/posts/<slug>` and order key. Keep existing slugs stable. Check the card, article and share image before shipping.
