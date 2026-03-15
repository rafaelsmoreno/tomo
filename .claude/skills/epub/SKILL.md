---
name: epub
description: EPUB format reference — OPF metadata, NCX/nav structure, content parsing, and epub.js API patterns. Use when working with EPUB parsing or rendering.
---

# EPUB Reference

## Container Structure

```
mimetype                           # "application/epub+zip" (uncompressed, first file)
META-INF/
  container.xml                    # points to rootfile (.opf)
OEBPS/ (or content/)
  content.opf                      # package document (metadata + manifest + spine)
  toc.ncx                          # EPUB 2 navigation (legacy)
  nav.xhtml                        # EPUB 3 navigation (HTML5)
  chapters/                        # XHTML content files
  images/                          # image assets
  styles/                          # CSS stylesheets
```

## OPF Package Document

### Metadata
```xml
<metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
  <dc:title>Book Title</dc:title>
  <dc:creator>Author Name</dc:creator>
  <dc:identifier id="uid">urn:uuid:...</dc:identifier>
  <dc:language>en</dc:language>
  <meta property="dcterms:modified">2024-01-01T00:00:00Z</meta>
</metadata>
```

### Manifest
Lists every file in the EPUB:
```xml
<manifest>
  <item id="ch1" href="chapters/ch1.xhtml" media-type="application/xhtml+xml"/>
  <item id="nav" href="nav.xhtml" media-type="application/xhtml+xml" properties="nav"/>
  <item id="cover" href="images/cover.jpg" media-type="image/jpeg" properties="cover-image"/>
</manifest>
```

### Spine
Reading order:
```xml
<spine toc="ncx">
  <itemref idref="ch1"/>
  <itemref idref="ch2"/>
  <itemref idref="appendix" linear="no"/>  <!-- not in main reading flow -->
</spine>
```

### Guide (deprecated but common in Calibre)
```xml
<guide>
  <reference type="cover" title="Cover" href="cover.xhtml"/>
  <reference type="toc" title="Table of Contents" href="toc.xhtml"/>
</guide>
```

## Calibre Conventions

- `metadata.opf` in each book folder (Calibre's library structure)
- Custom columns: `<meta name="calibre:series" content="Series Name"/>`
- Series index: `<meta name="calibre:series_index" content="1.0"/>`
- Calibre identifiers: `<dc:identifier opf:scheme="calibre">uuid</dc:identifier>`
- Calibre may write non-standard OPF — parse defensively

## epub.js 0.3 API

### Initialization
```typescript
import ePub from 'epubjs';
const book = ePub(urlOrArrayBuffer);
```

### Rendition
```typescript
const rendition = book.renderTo("viewer-element", {
  width: "100%",
  height: "100%",
  spread: "none",     // or "auto" for two-page
  flow: "paginated"   // or "scrolled"
});
rendition.display();  // display first page
```

### Navigation
```typescript
rendition.next();                    // next page
rendition.prev();                    // previous page
rendition.display("epubcfi(/6/4)");  // jump to CFI location
rendition.display("chapter1.xhtml"); // jump to href
```

### Locations
```typescript
await book.locations.generate(1024);  // generate ~1024-char locations
const currentLocation = rendition.currentLocation();
const percentage = book.locations.percentageFromCfi(cfi);
```

### Annotations
```typescript
rendition.annotations.highlight(cfiRange, {}, (e) => { /* click handler */ });
rendition.annotations.underline(cfiRange);
rendition.annotations.remove(cfiRange, "highlight");
```

### Themes
```typescript
rendition.themes.default({ body: { "font-size": "16px" } });
rendition.themes.register("dark", { body: { background: "#1a1a1a", color: "#e0e0e0" } });
rendition.themes.select("dark");
```

## fast-xml-parser for OPF

```typescript
import { XMLParser } from 'fast-xml-parser';

const parser = new XMLParser({
  ignoreAttributes: false,
  attributeNamePrefix: "@_",
  isArray: (name) => ['item', 'itemref', 'dc:creator'].includes(name)
});
const opf = parser.parse(opfXmlString);
```

Key options: `ignoreAttributes: false` (required — OPF relies on attributes), `attributeNamePrefix` to avoid name collisions, `isArray` for elements that may appear once or multiple times.

## Content Security

- Sanitize EPUB HTML before rendering — EPUBs can contain arbitrary HTML/JS
- Strip `<script>` tags, event handlers (`onclick`, `onerror`, etc.)
- Restrict CSS `url()` to within-EPUB resources only
- Validate image sources — no external URLs without user consent
- epub.js sandboxes content in an iframe, but additional CSP headers recommended

## Common Pitfalls

- Malformed OPF: missing required elements, undeclared namespaces — parse with fallbacks
- Missing spine items: manifest item exists but not in spine — still accessible via direct href
- Encoding: EPUB spec requires UTF-8, but older books may use other encodings
- DRM: encrypted EPUBs will fail to parse — detect and surface error early
- Calibre quirks: non-standard meta elements, guide element in EPUB 3 files
