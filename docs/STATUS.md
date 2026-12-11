# Status

## Acceptance criteria (design §18)

| # | Criterion | How it is verified |
| - | --------- | ------------------ |
| 1 | `docker compose up` on an empty volume gives a working UI | By hand: image built, healthy, bootstrap token logged, UI served (2026-11-02) |
| 2 | Article → id at once, then `ready` with page/content/fetch, searchable | `test_library.py::TestArticle::test_ingest_fetch_index`, `test_interfaces.py::TestRest::test_ingest_flow`; by hand against a real blog |
| 3 | Small GitHub repo → tar.gz; restore gives every branch, tag, commit; big → shallow | `TestGit::test_full_and_shallow`, `TestGit::test_github_metadata`; by hand: octocat/Spoon-Knife restored with all branches |
| 4 | No `why` → inbox; adding one → kept | `TestInboxAndUpdate::test_inbox_then_kept`, `TestUi::test_pages_and_add_flow` |
| 5 | Known URL → existing resource, `duplicate: true` | `TestArticle::test_duplicate_returns_existing`, `TestRest::test_ingest_flow` |
| 6 | Delete DB + reindex → identical search results | `TestReindex::test_delete_db_and_reindex_is_identical` |
| 7 | read can't ingest; write can't delete | `TestRest::test_scopes`, `TestMcp::test_tools` |
| 8 | `192.168.1.1` / `localhost` rejected | `TestSSRF`, `TestArticle::test_ssrf_rejected`, `TestRest::test_ssrf`, redirect case too |
| 9 | Re-fetch → second snapshot, first kept | `TestArticle::test_refetch_keeps_old_snapshot` |
| 10 | Suite runs without network | `conftest.py` blocks sockets and DNS for every test |

## Beyond the design

| Feature | Verified by |
| ------- | ----------- |
| Documents: upload, extract (PDF, DOCX, EPUB, HTML, MD, text), dedupe by hash, re-extract | `test_documents.py`, `TestDocumentsAndImport`; by hand in Chrome (upload of 4 files) |
| PDF/DOCX/EPUB behind a URL are extracted | `TestDocuments::test_pdf_url_is_extracted` |
| Hostile files: zip bomb, XML entities, corrupt PDF, binary-as-text | `TestExtract` |
| Bulk import from text and bookmarks exports | `TestImport`, `TestDocumentsAndImport`; by hand |
| Activity dashboard: 30-day capture chart, latest captures, live job table | by hand in Chrome |
| Attachments: drop several files at once, links through a modal, repository links cloned, delete (admin) | `test_attach_several_files_and_a_link`, `test_attach_github_page_clones_project`, `test_delete_attachment_and_edit_in_place` |
| Blocked sites: warning before saving, clear failure on bot checks; attachment text extracted, searched and shown in place (ADR-0017) | `test_walls.py`; by hand against the real Reddit post |
| Delete old snapshots (admin; never the last one) | `test_delete_snapshots`, `test_delete_snapshot_ui_and_api` |
| Token management in the UI: create (secret shown once), scope, revoke; self and last admin protected (ADR-0018) | `test_manage_tokens`, `test_last_admin_is_kept`; by hand |
| Library export/import in independent ~2 GB tar parts (ADR-0015) | `test_transfer.py` (round trip, any order, duplicates, hostile tars, UI) |
| Videos with yt-dlp: transcript by default, audio or capped video on request, played in the page; every request through a guarded proxy (ADR-0021, ADR-0022) | `test_media.py`, `test_proxy.py`, `TestMedia` in `test_interfaces.py`; by hand against YouTube (transcript, audio, video, re-fetch reusing the file) |
| Video resolution: the highest up to the cap, on the shorter side (vertical Shorts get 1080x1920); yt-dlp's real format choice tested offline | `TestFormatChoice`; by hand: a 1080p film and 19 Shorts re-fetched |
| One video download at a time per site (job lanes), after YouTube answered 403 to parallel downloads | `TestOneDownloadPerSite` |
| Video options for a bulk import, in the UI, REST and CLI | `TestMedia::test_import` |
| Command line for every common action, bulk refetch and snapshot prune by filters, locks shared with the server (ADR-0023) | `test_cli.py`, `TestBulkAndLocks`, `TestPrune`; by hand in the container |
| Build version: `git describe` and build date in the footer, `/healthz` and `alexandria version` | `test_build.py`; by hand |

## Known limits

- DNS-rebinding TOCTOU between the SSRF check and the connection (ADR-0007).
- A server restart wipes work a CLI process is staging at that moment (ADR-0023).
- Trafilatura sometimes turns lines starting with `#` inside unfenced code into headings.
- Git clone timeout falls back to shallow on *any* non-"not found" failure, not only size.
- A review on 2026-11-02 found 8 issues, all fixed (ADR-0014), each with a regression test.
- A whole-codebase review on 2026-11-04 led to DNS-rebinding pinning (ADR-0019), parsers
  in a child process (ADR-0020), link imports as jobs, and fixes to jobs, reindex,
  limits, accessibility and the UI, plus inbox keyboard triage, tag completion and
  "already saved" on the add page. Still open from it: search snippets for every match
  before the limit, no HTTP connection reuse, no time limit on a whole job (only on
  downloads, parsing and git clones), bulk actions in the UI (the CLI has bulk refetch
  and prune), tag rename/merge, a projects page.
- Fetches ignore `HTTP_PROXY`/`HTTPS_PROXY`: a proxy would bypass the SSRF guard.
- No incremental `git fetch` on re-fetch: each snapshot is a full new clone.
- `stars`, `topics`… are refreshed only on re-fetch.
- No OCR: scanned PDFs are kept and flagged `extraction: poor`.
- Sites behind logins or bot checks (Reddit, LinkedIn…) cannot be fetched; the workaround
  is attaching a PDF of the page (ADR-0017).
- Videos: no speech-to-text, so a video without captions keeps only its description. No
  cookies, so members-only and age-restricted videos fail, and an address YouTube flags
  gets "confirm you're not a bot" until the flag lifts. yt-dlp is updated weekly on
  `:latest` (ADR-0024); a version tag keeps its yt-dlp. Playlists are refused, not imported.
  YouTube sometimes refuses a stream link (HTTP 403) during a burst; the job retries a
  minute later. A long video download holds one of the two worker slots.
- The CLI has no date filters or paging on `list`/`search`, and `refetch` has no `--now`.
- MCP cannot upload files (agents pass a URL to `ingest_url` instead).
- Export/import: UI and CLI only (no REST/MCP); an export is consistent per resource, not
  for the whole library at one instant; import never merges edits made on both sides.

## Next steps

See design §15 (LLM enrichment, embeddings) and the ideas in the roadmap.
