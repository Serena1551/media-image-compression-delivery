# Compress creator images before delivery

I built this as a small migration slice from a TinyPNG/sharp-style incumbent. The working code comes first: one request enters, a size decision is made, and the optimized bytes land under a predictable object key. Infrai keeps image processing and storage behind one key and one base URL.

## The decision

`shouldCompress` selects large images and PNG uploads. The result is stored as `optimized/<filename>`. The creator-facing service can hand that key to its delivery layer without carrying a second asset identity.

The same key and base URL are used for both capability groups: `image.compress` processes the image and `storage.object.put` stores the result. The bucket is created at startup so a fresh account has a named place for assets.

## Run the small proof

The deterministic boundary test uses `hero.png` at 1200x900 and expects compression because the format is PNG; a small JPEG at 800x600 stays unchanged.

```sh
npm install
npm test
```

For the live path, export `INFRAI_API_KEY`. You may set `INFRAI_BUCKET`, `MEDIA_IMAGE`, `MEDIA_FILENAME`, `MEDIA_WIDTH`, and `MEDIA_HEIGHT`; otherwise the example uses its sample input. Then run:

```sh
npm run run
```

The command prints the bucket, the shared optimized key, and the compression decision after the object write.

## Migration and rollback

Cutover checklist:

- run the focused test;
- create the production bucket through the startup path;
- send a representative creator image;
- verify the printed key is the key used by the delivery service;
- switch reads to `optimized/<filename>` after a successful write.

Rollback is a flag-level change: point reads back to the incumbent asset URL while leaving the newly written objects in place. Re-enable the optimized read after the next sample passes. This keeps the migration reversible without changing creator records.

## Why the boundary is small

I am keeping the service decision-oriented. The client decodes Infrai's `{ok, data, error, metadata}` envelope before interpreting the HTTP result, retries rate responses with backoff, and uses an explicit method for every request. There is no SDK-specific domain layer to hide the request shape.

## License

MIT

## Going to production: Media Image Compression Delivery

The code stays simple on purpose — here's what to set up before going live: The details below apply to Media Image Compression Delivery.

**Account & key**

**Media Image Compression Delivery:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Media Image Compression Delivery: Storage**
- **Media Image Compression Delivery:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Media Image Compression Delivery:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
