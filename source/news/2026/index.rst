############
News of 2026
############


News archive for the year 2026.

.. nxt_news_entry::
   :author: FreeUnit Team
   :description: Security fixes in the main process and Wasmtime 48.0.12;
                 an abstract control socket; each language module is loaded
                 in its own process, which fixes PHP on Alpine Linux; fixes
                 for router crashes, idle_timeout, leaks after a failed
                 configuration, and the Python, Perl, Ruby and WebAssembly
                 modules.
   :email: team@freeunit.org
   :title: FreeUnit 1.37.4 Released
   :url: news/2026/unit-1.37.4-released
   :date: 2026-12-23

.. nxt_news_entry::
   :author: FreeUnit Team
   :description: Security fixes for the request path of the Java module,
                 for WebSocket, timer and proxy buffers in the router, and
                 for route rules with rewrite and pass; variable values in
                 rewrite and pass are now used as data; PHP 8.6 images and
                 the Homebrew tap.
   :email: team@freeunit.org
   :title: FreeUnit 1.37.3 Released
   :url: news/2026/unit-1.37.3-released
   :date: 2026-11-27

.. nxt_news_entry::
   :author: FreeUnit Team
   :description: Wasmtime 48.0.8 and safer unitd discovery in unitc,
                 setup-unit and unitctl; re-encoded rewritten proxy targets;
                 compression of unknown-length responses; stricter HTTP
                 parsing; WebSocket, queue and TLS fixes; PHP 8.7 and Python
                 3.15 images.
   :email: team@freeunit.org
   :title: FreeUnit 1.37.2 Released
   :url: news/2026/unit-1.37.2-released
   :date: 2026-11-09

.. nxt_news_entry::
   :author: FreeUnit Team
   :description: Optional PCRE2 regex JIT and USDT tracing probes;
                 HTTP, compression and application queue fixes;
                 Wasmtime 48.0.7; PHP image hardening and release checks.
                 Both new build options are off by default.
   :email: team@freeunit.org
   :title: FreeUnit 1.37.1 Released
   :url: news/2026/unit-1.37.1-released
   :date: 2026-10-30

.. nxt_news_entry::
   :author: FreeUnit Team
   :description: Byte-range and conditional requests for static files;
                 certificate replacement without a restart; hardening of the
                 messages between Unit's processes; Accept-Encoding
                 negotiation fixes; a --hardening configure option.
                 Five advisories: GHSA-qjcm-mqc4-83p5, GHSA-r8gw-f8h9-vc5q,
                 GHSA-pr6c-9w58-qw6g, GHSA-33mh-v5x6-3vj4 and
                 GHSA-46w9-v4vj-9w35.
   :email: team@freeunit.org
   :title: Unit 1.37.0 Released
   :url: news/2026/unit-1.37.0-released
   :date: 2026-10-04

.. nxt_news_entry::
   :author: FreeUnit Team
   :description: Peer-message hardening across the port protocol; chunked
                 trailers and response-length correctness; OpenTelemetry
                 export health in /status and a leaner traced request path;
                 session tickets fixed on no-deprecated builds; OpenSSL
                 1.1.1 floor and 4.0 support.
   :email: team@freeunit.org
   :title: Unit 1.36.1 Released
   :url: news/2026/unit-1.36.1-released
   :date: 2026-08-28

.. nxt_news_entry::
   :author: FreeUnit Team
   :description: Security and correctness hardening — config NUL/empty
                 rejection, rootfs mount TOCTOU, proxy response-smuggling,
                 libunit/Java bounds; SIGQUIT graceful stop; wasmtime 36.
                 Two advisories: GHSA-768w-qrh2-jjvh and GHSA-g6v8-r577-76jm.
   :email: team@freeunit.org
   :title: Unit 1.36.0 Released
   :url: news/2026/unit-1.36.0-released
   :date: 2026-07-16

.. nxt_news_entry::
   :author: FreeUnit Team
   :description: Promote chunked_transform out of experimental (auto-convert
                 chunked request bodies to Content-Length); fix a TLS SSL_write
                 busy-loop on peer close; plug cert/script-store and
                 port-machinery memory/fd leaks; upgrade njs to 0.9.8.
   :email: team@freeunit.org
   :title: Unit 1.35.5 Released
   :url: news/2026/unit-1.35.5-released
   :date: 2026-05-29

.. nxt_news_entry::
   :author: FreeUnit Team
   :description: Fix router CPU spin and connection hang under port scanning
                 load; reduce default HTTP keep-alive idle_timeout to 30s.
   :email: team@freeunit.org
   :title: Unit 1.35.4 Released
   :url: news/2026/unit-1.35.4-released
   :date: 2026-04-30

.. nxt_news_entry::
   :author: FreeUnit Team
   :description: Migrate contrib mirror to packages.freeunit.org; upgrade njs
                 to 0.9.6, libunit-wasm to 0.5.0, wasmtime to 43; add Java 17
                 and 21; eliminate QEMU for ARM64 CI builds; bump Rust to 1.94.1.
   :email: team@freeunit.org
   :title: Unit 1.35.3 Released
   :url: news/2026/unit-1.35.3-released
   :date: 2026-04-07

.. nxt_news_entry::
   :author: FreeUnit Team
   :description: Bug-fix release — PHP workers in TrueAsync mode now shut down
                 cleanly on quit signal; fix builds against PHP versions without
                 pre_request_init; fix Ruby clang-ast CI on debian:testing.
   :email: team@freeunit.org
   :title: Unit 1.35.2 Released
   :url: news/2026/unit-1.35.2-released
   :date: 2026-04-04

.. nxt_news_entry::
   :author: FreeUnit Team
   :description: First FreeUnit release — Docker images on GHCR, trixie base
                 images, PHP 8.4/8.5 and Python 3.14 in CI, OpenSSL 3.6 CI,
                 community fork rebrand.
   :email: team@freeunit.org
   :title: Unit 1.35.1 Released
   :url: news/2026/unit-1.35.1-released
   :date: 2026-04-03
