# Teamworkbridge

Scopevisio exposes CenterDevice Teamwork resources under `/teamworkbridge/...`. Use the Scopevisio base URL and Scopevisio bearer token, not the CenterDevice base URL or OAuth flow.

Scopevisio maps the CenterDevice path segments into placeholder endpoints:

- CenterDevice `/document/<document-id>` -> Scopevisio `/teamworkbridge/document/<document-id>`
- CenterDevice `/folders?parent=none&collection=<collection-id>` -> Scopevisio `/teamworkbridge/folders?parent=none&collection=<collection-id>`
- CenterDevice `/documents` -> Scopevisio `/teamworkbridge/documents`

The authenticated user also needs Teamwork rights in Scopevisio: System administration -> DMS Teamwork -> Manage users.

## Access

Starting from a logged-in `sv-cli`, list collections and choose a collection `id`:

```bash
sv-cli get /teamworkbridge/collections --query all=true
```

List documents in that collection:

```bash
sv-cli get /teamworkbridge/documents \
  --query all=true \
  --query collection=<collection-id>
```

Retrieve one document resource:

```bash
sv-cli get /teamworkbridge/document/<document-id>
```

List top-level folders of a collection when folder traversal is needed:

```bash
sv-cli get /teamworkbridge/folders \
  --query parent=none \
  --query collection=<collection-id>
```

## Download

Download the latest document bytes:

```bash
sv-cli download /teamworkbridge/document/<document-id> --out ./document.bin
```

CenterDevice's document download response should include `Content-Disposition`, `Content-Type`, and `Content-Length`, but the current helper writes to the `--out` path supplied by the caller. Choose the extension yourself if the response filename is unavailable.

## Older Versions

The document resource lists every version in `version-details` (number, date, size, pages), but no REST route downloads anything except the latest version:

- Teamworkbridge ignores query parameters such as `?version=1` and returns the latest bytes.
- Teamworkbridge forwards `GET` only up to three path segments (`/teamworkbridge/{a}/{b}/{c}`); four-segment paths accept only `PUT` and `DELETE` (see `swagger.json`). So `/teamworkbridge/document/<id>/version/1` returns `405`.
- The direct Teamwork API (see below) also ignores `version`, `versionNumber`, `document-version`, `revision`, and `rev`, and returns `404` for `/document/<id>/version/<n>`, `/versions/<n>`, `/<n>`, `/versions`, and `/representation/pdf`.

`version-details` carries no per-version hash. Compare the downloaded size with the version's `size` to confirm which version you got.

The Teamwork web UI can download older versions. It is a Vaadin app: the download is served from a session-bound `https://app.teamwork.scopevisio.com/VAADIN/dynamic/resource/...` URL, not from a REST endpoint, so it cannot be called with a bearer token. To fetch an older version, log in at `https://app.teamwork.scopevisio.com/`, search the filename, open the document, open the **Versionen** tab in the detail pane, and use the download button (cloud icon) on the version's row. The other row buttons restore the version as current or delete it.

## Direct Teamwork API

`GET /teamworktoken` (Scopevisio REST) returns the Teamwork credentials Scopevisio holds for the user: `accessToken`, `refreshToken`, `expiresIn`, `teamworkTenantId`, `organisation`, and `uid`. `?force=true` fetches a new token; `DELETE /teamworktoken` invalidates the stored one. The endpoint answers `406` to `sv-cli get` (JSON `Accept`), so read it with `download`:

```bash
sv-cli download /teamworktoken --out ./teamworktoken.json
```

The output contains live credentials: keep it out of the repo and delete it after use.

The access token works as a bearer token against the CenterDevice-compatible API at `https://api.teamwork.scopevisio.com/v2` (for example `GET /v2/document/<document-id>`). `api.centerdevice.de` rejects it. This API serves the same content as Teamworkbridge, so prefer Teamworkbridge unless you need a request the bridge does not forward.

## Upload

Upload a new document with multipart form data:

```bash
sv-cli teamwork upload ./invoice.pdf \
  --collection <collection-id> \
  --tag scopeskill-test
```

Equivalent metadata shape:

```json
{
  "metadata": {
    "document": {
      "filename": "invoice.pdf",
      "size": 12345,
      "title": "Invoice",
      "author": "Automation"
    },
    "actions": {
      "add-to-collection": ["collection-id"],
      "add-tag": ["scopeskill-test"]
    },
    "extended-metadata": {}
  }
}
```

Provide custom metadata from a file:

```bash
sv-cli teamwork upload ./invoice.pdf --metadata @metadata.json
```

The helper fills `metadata.document.filename` and `metadata.document.size` from the file if omitted. It posts to `/teamworkbridge/documents`.

## Current Command Shape

The current implementation uses generic `get`, `post`, and `download` commands for simple HTTP calls and `teamwork upload` for multipart document upload. Folder and collection reads remain generic JSON calls until live Teamworkbridge tests show a strong reason to add convenience commands.

## New Version

CenterDevice supports uploading a new version by posting multipart content to `/document/<document-id>`. Through Scopevisio, that maps to `/teamworkbridge/document/<document-id>`. The helper does not yet expose a dedicated command for this; add it before doing version writes repeatedly.

## Error Interpretation

- `400`: often invalid payload, missing Teamwork setup, or file size mismatch.
- `401`/`403`: token invalid, insufficient Scopevisio profile, or insufficient Teamwork rights.
- `404`: document/collection/folder does not exist or is not visible to the user.
- `405`: the bridge does not forward this method at this path depth, e.g. a `GET` with four segments after `/teamworkbridge`.
