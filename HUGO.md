# Course site

Install Hugo 0.147.9 or newer. Preview with:

```sh
make drafts
```

Open http://localhost:1313/course/. Use `make serve` for a release preview, `make build` for a release build, and `make check` for CI-equivalent checks. Set `BIND=0.0.0.0` explicitly if LAN preview is wanted.
The site uses Org page bundles and weight-based navigation; no theme or JS dependency. Add only modules and lessons being developed. Each module is a branch bundle (_index.org); each lesson is a leaf bundle (index.org plus adjacent assets). Use weights 10, 20, etc. Keep drafts enabled until reviewed.

Module and developed lesson sources live under content/course. Planning notes for lessons not yet created remain in outline.org until moved into their lesson sources. Do not duplicate lesson outlines. The root outline is the curriculum roadmap. Keep email drafts in marketing/email, outside Hugo content. This Hugo site is a local drafting preview and is not deployed. The course is free and is published on rustyeddy.com under /software/, with the /software/ hub as the course index (decided 2026-12-02); finished lessons move there and follow that repo's positioning, editorial rules and content process. Signup is the existing Buttondown form on rustyeddy.com.

Styling is inspired by the existing rustyeddy.com stylesheet (blue links, serif reading text, sans-serif headings), with local font fallbacks and no Bootstrap dependency.
