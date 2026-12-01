# Photo gallery security review

## Scope

This review covers `src/components/upload/UploadZone.tsx` and `next.config.ts`.
The upload endpoint, authentication, storage, metadata handling, dependencies,
and deployed response headers were not reviewed. No exploitable server-side
vulnerability is established by these files alone. Severity describes the
observed client-side behavior, not an assumed backend exploit.

## Findings

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟡 MEDIUM | `src/components/upload/UploadZone.tsx` | 63-70, 107-108 | The advertised 10 MB per-file limit is not enforced by the dropzone. Server-side enforcement is unknown. | 10/10 |
| 2 | ⚪ LOW | `src/components/upload/UploadZone.tsx` | 36-60 | Upload success is simulated after two seconds, independently of the actual upload result. | 10/10 |

### 1. Unenforced client-side size limit

The dropzone does not set `maxSize` despite displaying a 10 MB limit. Add a
10 MiB client-side limit and display rejection reasons. Client checks are for
usability, not security: enforce file size, request body size, file count, and
quotas on the server or gateway, including limits applied before or during body
reading. `maxFiles` is not a cumulative limit across separate drops.

### 2. Simulated upload success

The timer marks files successful regardless of whether `onUpload` is present,
whether an upload succeeded, or whether the server rejected the files. Drive
progress and status from the actual upload operation, and show errors.

## Priority recommendations

1. **Secure the upload boundary (OWASP A01, A04, A05).** Require
   authentication and per-object authorization for uploads, reads, and
   deletions. Protect cookie-authenticated requests against CSRF. Apply request
   and file limits before or while reading the body. Treat extensions,
   client-provided MIME types, and the dropzone `accept` option as untrusted.
   Allowlist required raster formats, inspect signatures, and decode with a
   maintained image library; signatures alone are insufficient. Bound
   dimensions, decoded pixels, animation frames, processing time, and memory.
   Reject malformed images and SVG unless an explicit safe handling design
   exists. Re-encode accepted images, strip unnecessary metadata, use generated
   storage keys, and consider malware scanning and quarantine. Store originals
   privately and serve processed files from an isolated origin where practical,
   with the correct content type and `X-Content-Type-Options: nosniff`.
2. **Validate metadata and prevent XSS (A03).** On the server, require title
   and tag values to be strings; trim and normalize Unicode, enforce lengths
   and a maximum tag count, and reject unwanted control characters. Store
   plain text and render it through JSX, such as `<h2>{photo.title}</h2>`.
   Avoid `dangerouslySetInnerHTML`; if HTML is required, use a maintained HTML
   sanitizer and context-appropriate output handling. Validate user-supplied
   URLs separately, and use parameterized database queries. The filename and
   `alt` shown in the reviewed component are rendered through JSX; that is not
   evidence of XSS.
3. **Configure and verify CSP (A05).** An empty `next.config.ts` does not prove
   deployed headers are absent. Verify actual responses. A starting production
   policy is:

   ```text
   default-src 'self'; script-src 'self' 'nonce-<per-response-nonce>'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'; img-src 'self' blob:; form-action 'self'
   ```

   Allow only the additional image, API, font, and style sources the
   application requires. `blob:` permits the existing local image previews.
   Generate a cryptographically random nonce per request and forward the nonce
   and CSP through Next.js middleware to the request and response so Next.js
   can apply the nonce. Nonce-based rendering requires dynamic pages. Test
   styles and integrations, and first deploy the policy as
   `Content-Security-Policy-Report-Only`. Do not use the placeholder as a
   static nonce; development may have different requirements.
4. **Limit upload abuse (A04).** Use distributed, atomic rate limits at the
   gateway or upload service, primarily per authenticated user and additionally
   by trusted client IP where appropriate. Limit request frequency, concurrent
   uploads, bytes over time, and total storage. Set request-size and processing
   time limits, return `429` with `Retry-After`, and monitor rejection and
   quota events without logging sensitive content. Per-instance in-memory
   limits alone do not protect a multi-instance deployment.
