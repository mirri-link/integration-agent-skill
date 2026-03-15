---
name: mirri
description: "Share files and markdown content via mirri.link. Creates shareable URLs for reports, documents, and files. Use when the user wants to share content, create a short URL, or publish markdown as a web page."
---

# Mirri - Shareable URLs

Use mirri.link to create shareable URLs for content. Ideal for sharing reports, documents, and files.

All API endpoints return JSON with a `publicUrl` property containing the shareable URL.

## Share markdown as a web page

Converts markdown to HTML and returns a short link. Best for sharing reports, notes, and documents.

```bash
curl -s -X POST https://mirri.link/api/md \
  -H "Content-Type: application/json" \
  -d '{"content": "# Hello World\n\nThis is a test."}'
```

Make sure the JSON is properly escaped when sending from your code. The `content` field can contain any markdown, including images (use standard markdown image syntax with a URL - you can get a URL by first uploading the file to Mirri!).

## Create a short URL (redirect)

Shorten a long URL.

```bash
curl -s -X POST https://mirri.link/api/redirect \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/"}'
```

## Upload a file

Two-step process: get a pre-signed upload URL, then PUT the file.

**Step 1** - Get upload URL:

```
GET https://mirri.link/api/get-url?filename=example.txt&contentType=text/plain
```

Returns `{ "url": "<presigned-put-url>", "publicUrl": "<final-public-url>" }`.

**Step 2** - Upload the file:

```bash
curl -s -X PUT "<presigned-put-url>" \
  -H "Content-Type: text/plain" \
  --data-binary @example.txt
```

Use the `publicUrl` from Step 1 to share the file.

Make sure the content type between step 1 and step 2 matches, otherwise you'll get an error.
If you can't figure out the content type, you can use `application/octet-stream` as a fallback.

## Usage guidelines

- For markdown content, prefer the `/api/md` endpoint — it renders nicely as HTML.
- For files (images, PDFs, etc.), use the `/api/get-url` + PUT flow.
- For simple URL shortening, use `/api/redirect`.
- Always show the `publicUrl` to the user after uploading.
