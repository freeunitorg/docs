.. meta::
   :og:description: FreeUnit 1.37.4 is a bug-fix release with security
                    fixes and three advisories: it adds the --pid none, --control none and
                    --config FILE options, makes the mounts of a rootfs in
                    a mount namespace, and fixes router, controller and
                    language module bugs.

:orphan:

.. _release-1-37-4:

########################
FreeUnit 1.37.4 Released
########################

FreeUnit 1.37.4 was released on **31 December 2026**. It is a bug-fix release
of the 1.37 line. The changelog has 148 entries: 3 marked as security, 3 new
start options, 131 bug fixes and 11 changes.

The release fixes security issues: three with published advisories (WebSocket
clients against the router and Python ASGI applications, and the files of Unix
sockets), the name check of a certificate or script request in the main
process, the mounts of a ``rootfs``, and the update of Wasmtime to 48.0.12.

The release fixes crashes of the router during configuration updates and
application restarts, faults of ``idle_timeout``, large responses of the
control API, and the PHP modules on Alpine Linux. There are fixes for the
Python, Perl, PHP, Java, Node.js, Go, Ruby and WebAssembly modules and for
libunit.

Some changes can affect a working setup. Among them: the mounts of a
``rootfs`` are now made in a mount namespace of the application, and unitd
exits when it cannot create the pid file. Applications that use libunit, such
as Go and Node.js applications, must be built again with libunit 1.37.4, and Go
applications with the new Go package. Read all of
:ref:`release-1-37-4-upgrade` before you upgrade.

.. _release-1-37-4-options:

New Start Options
=================

These options help in a container with a read-only root file system.

- ``--pid none`` starts unitd with no pid file.
- ``--control none`` starts unitd with no control socket. The controller
  still loads the stored configuration.
- ``--config FILE`` loads the configuration from a file and does not read or
  write the state directory. unitd exits with status 1 when the file cannot
  be read, is not valid, or cannot be applied. The control API then answers
  only GET requests.

.. _release-1-37-4-security:

Security Fixes
==============

- **Router and WebSocket clients.** When an application process exited while
  its WebSocket connections were in use, the router could crash, and in rare
  cases a small internal message went to another client.
  `GHSA-x4fc-9mjh-8cm6
  <https://github.com/freeunitorg/freeunit/security/advisories/GHSA-x4fc-9mjh-8cm6>`_
- **Python ASGI.** A WebSocket client could crash an application process.
  `GHSA-685j-h3jr-xrr6
  <https://github.com/freeunitorg/freeunit/security/advisories/GHSA-685j-h3jr-xrr6>`_
- **Unix sockets.** A local user who could change the directory of a socket
  could make unitd change the mode of another file.
  `GHSA-qjjx-pjm7-gm6m
  <https://github.com/freeunitorg/freeunit/security/advisories/GHSA-qjjx-pjm7-gm6m>`_
- The main process opened any certificate bundle path that a router process
  named in a CERT_GET request, such as ``../`` followed by a file name, and
  gave the router the descriptor. A name without a NUL made it read past the
  message. The name is now checked as for storing and deleting a bundle: not
  empty, without ``/``, not starting with ``.``, and with nothing after the
  NUL. The names of njs script requests are checked the same way.
- Without a mount namespace, the main process unmounted the ``rootfs`` mount
  destinations of an application as root, by path and following symlinks. A
  rootfs that the application user can write could hold a symlink such as
  ``proc`` pointing outside it, and the main process then detached the host
  mount at that place. The mounts of a rootfs are now made in a mount
  namespace of the application, and on Linux the main process unmounts
  nothing. Where the host refuses that namespace, the unmount follows no
  symlink, and a mount behind a link stays, with an alert.
- The ``wasm-wasi-component`` module and the ``wasm`` module use Wasmtime
  48.0.12. It fixes RUSTSEC-2026-0629 to RUSTSEC-2026-0648 (fixed in 48.0.11)
  and RUSTSEC-2026-0691, RUSTSEC-2026-0692 and RUSTSEC-2026-0693: in the
  worst case a guest could crash the host or corrupt its memory.

.. _release-1-37-4-rootfs:

Applications with a rootfs
==========================

The mounts of an application with ``rootfs`` isolation are made in another
way. Read this section before you upgrade if you use ``rootfs``.

- The mounts of a ``rootfs`` are made in a mount namespace of the
  application. They are not visible on the host, and applications with the
  same ``rootfs`` do not share /tmp any more. With private host mounts, a
  volume that the host unmounts stays busy until the application stops, and
  the application does not see what the host mounts in the rootfs later.
- If the host refuses unshare(CLONE_NEWNS), the mounts of a ``rootfs`` of an
  application without ``mount`` in ``namespaces`` are made on the host as
  before, with a warning. This is deprecated, and 1.38 will not start such an
  application.
- After a restart, a new application process with a ``rootfs`` could get or
  lose the /tmp of the old one, and a restart could answer 503.
- If the host refuses a mount namespace, a restart of an application with a
  ``rootfs`` could answer 503, or the application could lose its /proc, /tmp
  or a language directory.
- The main process crashed when an application had a ``rootfs`` and unitd ran
  without root and without CAP_SETUID; the bug had appeared in NGINX Unit
  1.21.0.

.. _release-1-37-4-startup:

Startup, Signals and Logs
=========================

- unitd did not exit when it could not create the pid file. The reason was
  not logged, and the main process stayed, with the control socket bound and
  no other process started. The failure is now logged at alert level, and
  unitd exits with status 1.
- After SIGTERM or SIGQUIT, unitd could wait for ever and leave a prototype
  or an application process behind when the signal arrived while an
  application process was starting or exiting. A prototype that got such a
  signal while it was starting could read freed memory.
- When the parent of unitd ignored SIGCHLD, unitd did not exit on SIGTERM,
  and did not restart a router or a controller that had ended. unitd now sets
  SIGCHLD to its default action at start.
- When fork() failed for a store of the configuration, the main process did
  not answer the controller, so the client and every later change of the
  configuration waited for ever.
- With an abstract UNIX socket as the control socket, ``--control
  unix:@name``, unitd failed to start with ``chmod("") failed``. It starts
  now, on Linux. Such a socket has no file permissions: the peer credential
  check of the controller is its access control, and ``--control-user`` and
  ``--control-group`` only add to the peers that it accepts. unitctl connects
  to such a socket too; it looked for a file named ``@name`` and reported
  that the socket was not found. The title of the main process shows the
  address as it was given.
- unitd stayed running and served nothing when the discovery process failed
  before it reported the language modules, for example as root without the
  SETGID capability. A request to the control API hung. The failure is now
  logged, and unitd exits with status 1.
- An unitd that runs without the capability to switch users refused an
  application whose ``user`` or ``group`` was the one unitd runs as, when
  that was not the default user. It accepted the default user instead. It now
  accepts both.
- unitd started with an empty environment leaked a buffer the size of its
  command line in each process.
- unitd did not log why it could not open its log file at start or at log
  rotation, or why it did not use a stored certificate or script.
- A log rotation with the USR1 signal while an application process was
  starting could stall the application: the first request of the process got
  no response, and with one process the application answered no more
  requests; the process also kept writing to the old log file.
- Only the current access log was reopened by SIGUSR1; other logs that were
  still in use kept the old file.
- The ``stderr`` file of an application was replaced by the main log when
  logs were rotated with SIGUSR1.
- When unitd refuses the stored configuration at start, the log now says that
  it runs an empty configuration and that the next change replaces
  ``conf.json``, and how to save this file. A ``conf.json`` or ``version``
  file that cannot be read is an alert now; it was passed over in silence.
  Only the log changes. FreeUnit 1.38 will keep the refused file, and will
  leave only the TLS listener closed that cannot be set up.
- When the main log or the access log is a pipe, as ``/dev/stderr`` is in a
  container, unitd gives it a buffer of 1 MB on Linux in place of the usual
  64 KB. A reader that is late for a moment does not lose records so soon,
  and a write of an application to its stderr does not fail so soon with
  EAGAIN. When the system refuses the larger buffer, unitd logs a notice and
  the size stays.
- With OpenTelemetry, the span of an application response that came in one
  message, such as a redirect without a body, had no
  ``unit.application.name`` and ``unit.application.type``.
- With OpenTelemetry over OTLP/HTTP, spans for a collector on ``localhost``,
  127.0.0.0/8 or [::1] were sent to the proxy of the ``http_proxy``
  environment variable, which cannot reach it. They now go directly, and a
  redirect from such a collector is followed only to a loopback address.

.. _release-1-37-4-http:

Routes, Static Files and HTTP
=============================

- The router process could crash on SIGSEGV when a connection to a TLS
  listener sent its first bytes after a reconfiguration had removed ``tls``
  from that listener. Such a connection is now closed.
- The router could crash when a configuration with TLS was replaced.
- A ``share`` made one nested call for each share path with no file and for
  each ``fallback``, so a long fallback chain or a fallback cycle crashed the
  router on musl, and very many share paths crashed it on glibc. The shares
  and the fallbacks are now tried in a loop. A chain of more than 127 actions
  whose fallbacks pass to the next route now gets status 500 for GET and HEAD
  requests too.
- For methods other than GET and HEAD, the ``fallback`` of a ``share`` did
  not use its own ``rewrite``: that of the ``share`` was applied a second
  time. If the ``fallback`` did not pass to a route, the ``response_headers``
  of the ``share`` were also added to the response in place of those of the
  ``fallback``. Now those of the ``fallback`` are used: set on it the headers
  of the ``share`` that are still needed, such as security headers. A
  ``fallback`` that passes to a route uses the ``response_headers`` of the
  action that the route selects, as before.
- The index file was not found with a constant ``share`` and ``chroot``.
- The router process could crash on SIGBUS when it compressed a static file
  that another process truncated, or when the temporary file had no space
  left. Such a request now gets 500.
- A ``chroot`` of a ``share`` that a variable made empty opened the file with
  no chroot. The request now gets 404 or goes to the ``fallback``. A literal
  ``"chroot": ""`` still means no chroot.
- A ``pass`` with variables applied the ``rewrite`` of the original action a
  second time.
- A response was not released when a ``response_headers`` template failed.
- The last character of a path or the newline of an access log record could
  be lost when a JavaScript template used an operator.
- JavaScript templates could get the value of another variable.
- A failure of a JavaScript module was not handled in the next template of
  the same request.
- A compression encoding could be chosen wrongly when ``compressors`` had
  many entries.
- With an old PCRE library, regular expressions in routes failed for requests
  without a query or a host.
- A response had the field ``Transfer-Encoding: chunked`` twice if the
  application set it, too; some clients, for example those written in Go and
  nginx as a proxy, refused such a response.
- On x86-64, a date before 1970 in ``If-Modified-Since`` gave a 304 response,
  and in ``If-Unmodified-Since`` never gave a 412 response.
- An IPv6 address that ends with ``::`` after seven groups, such as
  ``1:2:3:4:5:6:7::/112``, was refused.
- A certificate bundle with an ``EC PARAMETERS`` block, which ``openssl
  ecparam -genkey`` writes by default, was refused.
- A WebSocket PONG or CLOSE frame could be sent inside a large frame of the
  application.

.. _release-1-37-4-proxy:

Proxy and Access Log Variables
==============================

- The $response_header_* variables of a proxied response could have a wrong
  value in the access log.
- The $response_header_* variables of an application response could have a
  wrong value in the access log.
- The router could crash when a proxied request timed out.
- A proxied request whose sending failed did not release its memory.
- A proxied response with ``Content-Length: 0`` was not completed until the
  upstream server closed the connection.
- The proxy now reads a response from the upstream at most about 1 MB ahead
  of the client. With a slow client, the upstream has to wait too, and its
  own send timeout can end a large response.

.. _release-1-37-4-config:

Configuration Updates and Listeners
===================================

- A configuration that failed to apply left resources behind: the engines and
  threads of ``listen_threads``, with their descriptors, so a few such
  requests used up the descriptors of the router and it stopped accepting
  connections; the listen sockets not yet created; the njs state; and the
  descriptors of its applications. An application whose configuration failed
  at a late step could also make the router read freed memory and exit. A
  configuration that no listener uses, or that opens an access log, also
  leaked its njs state.
- The file of a Unix domain socket could stay after a failed reconfiguration
  or a restart of the router, and the socket could not be bound again.
- A listener could keep an old configuration after a failed reconfiguration.
- The files of the Unix sockets of listeners and of the control socket get
  their mode when they are created.
- After an unclean exit, the server did not start with its stored
  configuration if a listener used a Unix socket file. On Linux, unitd now
  removes such a file if it belongs to the same user and nothing listens on
  it.
- The router could use freed memory at the end of a configuration update when
  a second update arrived before the first one was applied, for example after
  a restart of the controller.
- The configuration was replaced by an empty one if the router process exited
  while it applied the configuration at its start.
- On Linux, unitd now logs a warning when it attempts to change the mode or
  the owner of a Unix socket file and cannot check that the file is the
  socket that it created. For the control socket the warning goes to standard
  error, because the log file is not open yet. The check needs Linux 4.11 and
  CAP_NET_ADMIN, which, for example, a container that uses --control-user may
  not have.

.. _release-1-37-4-processes:

Application Processes
=====================

- The router process could crash on SIGSEGV when an application process
  exited, for example at ``"limits": {"requests"}``, while its application
  was being removed or changed in the configuration.
- The router process could crash when an application process exited while its
  WebSocket connections were in use.
- The router process could crash on SIGSEGV when an application was restarted
  while requests waited in its queue. A waiting request now goes to the new
  processes, and a request that an old process already took is run by that
  process, once. A request whose body is still being sent to the process can
  still fail.
- After an application with ``threads`` above 1 was removed, the router kept
  freed ports of its processes, and a later process with the same pid could
  get one of them.
- The router could read freed memory when the last process of an application
  died with requests that it had not acknowledged.
- A request could stay without an answer when its application process ended
  after ``listen_threads`` was decreased.
- A process that did not answer within ``start_timeout`` could hold its slot
  until the application was reconfigured.
- A client could get 500 instead of the last response of a process that exits
  at the ``requests`` limit.
- The ``idle_timeout`` of an application could stop a process that had just
  taken a request, so the router answered 500 for a request that the process
  ran, or left a request in the queue with no process to start for it. With
  several contexts in one process the process count could wrap, after which
  no process started again. A process that the idle timer stops now stays in
  the application until it exits. A request waits for it only while it may
  still take requests, for about 2 seconds at most; then its place is given
  to a new process, so there can be more processes than ``max`` until the old
  process exits.
- On Alpine Linux, where the PHP 8.4, 8.5 and 8.6 libraries share one file
  name, the second PHP module failed to load with ``symbol not found``. Each
  language module is now loaded in its own process at startup; a module that
  crashes or fails there is skipped with an alert.
- A sendfile() write was not bounded by the write limit of a connection, so
  one connection could hold the router engine for longer than intended.
- A port could stop delivering messages after a message with descriptors
  could not be held back for its marker, and queue messages could run before
  a held message that they depend on.
- Error handling of messages between Unit processes.
- A failed memory allocation for a chunk header, or for an upstream
  connection of a ``proxy`` action, leaked the request and its connection, or
  read memory that was not set.
- An application did not get a request if the router sent a very small part
  of the request body without shared memory; the client waited until a
  timeout.
- A request with a body of about 16 KB or more waited for its body as long as
  other requests waited in the queue of the application. PHP, Perl, Ruby,
  Java, WebAssembly and Python WSGI applications were affected. The bug was
  in 1.19.0 and later.
- An application process might stop answering for good if its message queue
  was full when it asked the router for a shared memory segment or a port.
- The start of an application process could stay unfinished, and requests or
  the control API could get no answer, if the router had no free file
  descriptor for the new process.
- When a process had no free file descriptor, a port or a shared memory
  segment sent between the router, the main process and an application
  process could be lost for good: the start of a process never ended, an
  application with one process could stop answering, later responses failed
  or timed out, or the process served with fewer threads. Such a process is
  now replaced.
- The router process could crash on a port message that names a missing
  shared memory segment.
- With ``spare`` set to 0, an application might not answer requests in the
  last ``idle_timeout`` before each 49.7 days of system uptime.
- The router keeps more freed request memory for the next requests, up to 590
  KiB in each thread with the sizes that it uses; this can save CPU on
  systems with musl, such as Alpine Linux.
- The router logs a warning when processes that have not exited after a QUIT
  make an application run more processes than ``"processes": {"max"}``.
- The router did not release the shared memory that it had sent to an
  application process which then died. The fix works on Linux only.
- On systems with musl, such as Alpine Linux, some application processes
  could map and unmap the same memory many times in a request, because they
  inherited the pool memory of the prototype process; the bug had appeared in
  1.37.1.
- The router could stop reading messages from an application after an
  application process exited.
- A request with a body in a temporary file could get a 503 response when the
  process that took it ended in another request before the body came. The
  application had not seen such a request, and on Linux the router now sends
  it to another process. Python ASGI applications are not changed.
- unitd did not exit while an application was waiting for shared memory
  (``"limits": {"shm": N}``); the application process stayed. Go applications
  are not changed.
- A restart of an application could leave it with fewer processes than
  configured until the next request.
- The main process could log the alert ``not a child of the sender`` when an
  application prototype exited.
- After a request timed out, the router could fail to start another process
  of the application, and later requests got 503.
- The router accepted a WebSocket upgrade for a request that no application
  process held.
- Messages, including WebSocket data, that waited for an application process
  which had exited held open files and memory in the router; they are now
  dropped, and a request that had not started is sent to another process.
- The event of a closed connection between unitd processes could stay
  registered with the kernel; it is now removed before the descriptor is
  closed.

.. _release-1-37-4-control:

Control API
===========

- The controller could use freed memory when a control request waited for an
  earlier one, or for the answer of the router, for longer than 300 seconds
  after its first read found no data.
- The control API closed the connection after the first partial write of a
  response, so a large response, such as a configuration of several hundred
  kilobytes, arrived cut, with a correct ``Content-Length``. The whole
  response is sent now.
- With some hundreds of applications, or with very long names of
  applications, ``GET /status`` returned wrong names or the controller
  process crashed.
- The control API could answer with a wrong error text, or the controller
  process could crash, when an error in a JavaScript module or in the
  configuration had a text of about 2 KB or more.
- The control API did not report the line and the column of a JSON error when
  the text before the error in that line was not valid UTF-8.
- After a failed store or a failed start, a DELETE could remove a certificate
  or a JS module that the stored configuration names, and the next start came
  up with an empty configuration. The controller now refuses to delete what
  the stored configuration names. After a stored configuration is refused, no
  certificate or JS module can be deleted until a configuration change is
  successfully stored.
- A malformed IPv4 address with a prefix in ``source`` or ``destination``,
  such as ``10.0.0/8``, is accepted, but it does not match the network that
  it seems to name: ``10.0.0/8`` matches 255.0.0.0/8, as before. The log has
  a warning now; correct such an address.
- The control API could stop answering configuration changes until a restart
  if the router or the main process had no free file descriptor for the
  configuration or for a new listener; the bug had appeared in 1.37.0.
- The control API or a request could get no answer if there was no free
  memory to queue an answer between the processes of the server.
- The control API could read past the version of a module when it checked an
  application ``type``.
- On macOS, a TLS certificate bundle or an njs module could not be uploaded:
  the request failed with ``Failed to store certificate.`` or a similar
  script error, because macOS has no pread() on shared memory.

.. _release-1-37-4-languages:

Language Modules and libunit
============================

- **Python ASGI.** A task that the application left running could call send()
  or receive() after the request had finished. A body sent then could go into
  the response of the next request of the process, and a WebSocket send()
  crashed the process. Such a send() now raises an error, and an HTTP
  receive() returns ``http.disconnect``. A body delivery that held more than
  one message now serves every waiting receive().
- **Python ASGI.** A WebSocket handshake request with a body larger than
  ``body_buffer_size`` crashed the application process. The body is now
  ignored.
- **Python ASGI.** An application process could crash when it sent a
  WebSocket text that is not valid Unicode; send() raises an exception now.
- **Python ASGI.** receive() waited for ever after a large last response body
  that had to wait for shared memory. receive() calls that were cancelled
  behind a waiting one stayed in memory until the end of the request.
- **Python ASGI.** When a WebSocket client sent a CLOSE frame, only the
  newest receive() got ``websocket.disconnect``, and an older one, or one
  called later, waited for ever. A receive() that still waited when the
  application returned also waited for ever. All of them now get
  ``websocket.disconnect``. A CLOSE between the fragments of a message was
  taken for its last fragment.
- **Python ASGI.** The headers of a response given as a generator or an
  iterator were lost. A process whose application returned from ``lifespan``
  without waiting for ``lifespan.shutdown`` stayed after the application was
  removed, and unitd did not stop on SIGTERM.
- **Python ASGI.** A request or lifespan task that waited for a future of its
  own could be dropped by the garbage collector.
- **Python ASGI.** A small WebSocket message that the application had not
  read yet used more shared memory than necessary.
- **Python WSGI.** start_response() leaked its status string when the status
  code was not a number.
- **Python WSGI.** After a failed start_response() call, the body of the
  response was no longer limited to its ``Content-Length``, so extra bytes
  went out as the start of the next response. A status above 999 is now
  refused; ``65736`` was sent as 200.
- **Python.** With Python before 3.13, daemon threads were not awaited at
  exit in applications that use logging in more than one thread; the bug had
  appeared in 1.35.2.
- **Python and Ruby.** A response body of 4 GiB or more from a Ruby file or a
  Python ``bytes`` object could be cut or not sent.
- **Perl.** Every delayed or streaming response leaked the responder
  reference and grew the Perl stack.
- **Perl.** An application that returned a file handle got no complete
  response when the file size was zero or a multiple of 16 KiB.
- **PHP.** A process that was in a request while Unit stopped could crash
  after the request.
- **Java, Python and Perl on musl, as in the Alpine images.** Worker threads
  got a 128K stack when ``thread_stack_size`` was not set, so with
  ``threads`` above 1 a Java request could get 500 and a Python process could
  crash. The default stack is now as large as the soft stack limit, up to 8M.
- **Java.** ServletInputStream.skip() read the wrong part of a body that was
  in a file. A servlet that failed after HttpServletRequest.upgrade() left
  the request open. A request that ended before the handler saw it could
  crash the JVM. An exception of the WebSocket close handler was not logged
  and stayed pending.
- **Java.** request.getHeaderNames() could omit a header.
  response.getHeaders() and response.getHeaderNames() also returned replaced
  and removed headers, and getHeaders() could miss a value added later.
- **Java.** request.getLocalPort() returned 80 for an IPv4 listener on any
  port; it now returns the port of the listener. Check an application that
  builds links with it.
- **Java.** request.getRemoteHost() and request.getLocalName() cut an IPv6
  address at the first colon, and log messages with non-ASCII characters lost
  their end.
- **Java.** request.login() logs only the user name, and the module no longer
  writes the links of an application to the log (encodeURL(),
  encodeRedirectURL(), sendRedirect()).
- **Java.** request.login() is deprecated: the server has no login mechanism
  and does not check the password. A warning is now logged; in 1.38 the call
  will throw ServletException.
- **Node.js.** write() after end() still sent its data; a short string in an
  encoding other than UTF-8 was sent wrong or cut; end() could finish a
  response before its queued output; ``drain`` reached only the last waiting
  response; and a WebSocket close that the server started took 5 seconds and
  emitted no ``close`` event.
- In the Node.js module, setHeader(), appendHeader(), removeHeader() and
  writeHead() called after the response headers were sent do not change the
  response; this now logs a warning. It is deprecated: they will throw
  ERR_HTTP_HEADERS_SENT in 1.38, as in Node.js. Node.js counts writeHead() as
  sending them: setHeader() and a second writeHead() after writeHead() still
  change the response here, and now log a warning too.
- In the Node.js module, the response object had no appendHeader(); Next.js
  answered requests for prerendered pages with status 500.
- **Go.** A large response could hang when the answer of the router came
  while Write() waited for shared memory.
- **Go.** A request with a body could stay without an answer; the application
  has to be built again with the new package.
- A Go application with the ``requests`` limit could stop answering, because
  a process that had reached the limit did not exit. Applications must be
  built again with the new Go package.
- **Ruby.** An application that wrote to ``rack.errors`` or read
  ``rack.input`` of a request from an at_exit block or the
  ``on_worker_shutdown`` hook read freed memory at process exit. A debug
  build could crash when a Ruby thread allocated these streams.
- **WebAssembly.** When the guest ended the response before it had read the
  whole request body, the module went on reading the body from released
  buffers.
- **WebAssembly.** A request whose ``request_init_handler`` ended the
  response was used after that.
- **libunit.** An application with several threads could unmap or lose a
  shared memory segment of another thread when sending a new segment failed,
  or count the lost segment against the ``shm`` limit until the process
  exited, and kept both descriptors of a socket pair when SO_PASSCRED setup
  failed.
- **libunit.** An application with several threads could write to freed
  memory when it was restarted under load.
- The Node.js module sent a CR, LF or NUL in a response header name or value
  as is; such a byte is now replaced, with a space in a value and ``_`` in a
  name, and a warning is logged.
- A ``wasm`` or ``wasm-wasi-component`` application could fail to start if
  its ``access`` ``filesystem`` array had an entry that is not a string, and
  a ``wasm-wasi-component`` application answered 500 if a path there had a
  null character. Both modules now skip an entry that is not a string, and
  ``wasm-wasi-component`` also skips such a path, with a warning. Thanks to
  theraw.
- As with each release, Go and Node.js applications, and other applications
  built with libunit, must be built again with version 1.37.4. An application
  built with another version of libunit cannot serve requests through Unit.
- A wasm-wasi-component application with ``"limits": {"requests": N}`` could
  stop answering after a worker reached the limit, and unitd then did not
  stop on a graceful quit.
- A wasm-wasi-component response that did not fit into the free shared memory
  could stop and never end. libunit has a new function for this,
  nxt_unit_response_init_nb(), which returns NXT_UNIT_AGAIN instead of
  waiting.
- On macOS, unitd started as root could fail to load a language module, such
  as the Homebrew Python or Ruby: the Objective-C runtime aborted the
  discovery child for that module.
- On macOS, a trap in the guest code of a ``wasm`` application killed the
  application process.

.. _release-1-37-4-docker:

Docker Images and Dependencies
==============================

- **Docker images.** With more than one ``.json`` file in
  ``/docker-entrypoint.d/``, each file replaced the whole configuration, and
  which one stayed depended on the directory order. A warning now names the
  file that stays.
- The ``wasm`` module builds with libunit-wasm 0.6.0, and the NTS PHP 8.6
  Docker images are based on PHP 8.6.1.

.. _release-1-37-4-next:

Announced for 1.38
==================

1.37.4 does not make these changes yet. For several of them it logs a
warning, so that you can prepare.

- The ``java-26`` Docker images will no longer be built: Java 26 is past its
  upstream end of life. Use ``java-27``, or ``java-25`` for a long-term
  support version. unitctl moves to https://github.com/freeunitorg/unitctl,
  and 1.37.4 is its last release from this repository.

  1.38 will match route regexes in UTF-8 mode, where ``\x80`` to ``\xff`` in
  a pattern is a character and no longer a byte. A pattern with such an
  escape now gets a warning when the configuration is loaded or updated.
  Write a non-ASCII character as itself, or ``[^\x00-\x7f]+`` for any of
  them, and check route rules that deny access.

  1.38 will apply the files of /docker-entrypoint.d/ in name order. The
  Docker entrypoint now warns when that changes the result, and when the
  image is ``java-26``.

  1.38 will not start when a regular file with data is at the path of the
  control socket, and will use only the bytes that ``Content-Length`` counts
  as the body of a control request. Both now get a warning: the first one on
  standard error, because the log file is not open yet, the second one in the
  log.

  1.38 will refuse a configuration, also a stored one, with a Python
  ``module`` or ``callable`` that is empty or has a null character, a number
  out of the range 0 to 4294967295 in ``uidmap`` or ``gidmap``, or an entry
  of the ``access`` ``filesystem`` array of a WebAssembly application that is
  not a string or has a null character. Such a value is accepted as before
  and now gets a warning in the log.

  1.38 will keep to ``"processes": {"max"}``: a process that has not exited
  after a QUIT counts against it, and gets SIGKILL 60 seconds after the QUIT,
  or after ``"limits": {"timeout"}`` if that is longer. The time can be
  configured. A request that still runs then is cut off.

  1.38 plans to let a restart of an application wait for the requests that
  the old processes are running. A response that never ends, such as
  server-sent events, will then keep an old process, and with ``"processes":
  {"max"}`` reached, new requests will wait.

  1.38 plans to stop the Docker images with SIGQUIT: ``docker stop`` will
  then give responses in progress up to 8 seconds, and will wait for
  application processes to finish their requests, within the stop timeout of
  the container.

  1.38 also plans that a second stop signal no longer ends the main process
  while other processes of unitd still run.

.. _release-1-37-4-upgrade:

Upgrade Notes
=============

See :ref:`installation-docker` for the images.

Some behavior changes are visible to operators and applications:

- unitd exits with status 1 when it cannot create the pid file. Before, the
  main process stayed and no other process started. Make the pid path
  writable, or start unitd with ``--pid none``.
- The mounts of a ``rootfs`` are made in a mount namespace of the
  application. They are not visible on the host, and unless ``tmpfs`` is
  turned off in ``automount``, applications with the same ``rootfs`` do not
  share ``/tmp`` any more. If the host refuses the mount namespace and
  ``namespaces`` has no ``"mount": true``, the mounts are made on the host as
  before, with a warning; 1.38 will not start such an application. With
  ``"mount": true``, a refused namespace fails the start, as before.
- Each language module is loaded in its own process at startup. A module that
  crashes or fails there is skipped with an alert, so look for it in the log
  if an application type is missing.
- While the idle timer stops a process, an application can have more
  processes than ``max`` until the old process exits.
- A Python ``module`` or ``callable`` that is empty or has a null character,
  and a number out of range in ``uidmap`` or ``gidmap``, are accepted as
  before, with a warning in the log. Correct them before 1.38, which will
  refuse them.
- A malformed IPv4 address with a prefix in ``source`` or ``destination`` is
  still accepted, with a warning in the log. Correct such an address.
- The controller refuses to delete a certificate or a JS module that the
  stored configuration names. After a stored configuration is refused, no
  certificate or JS module can be deleted until a configuration change is
  successfully stored.
- Python ASGI: ``send()`` on a request that has finished raises an error, and
  an HTTP ``receive()`` returns ``http.disconnect``. ``send()`` of a
  WebSocket text that is not valid Unicode raises an exception.
- Python WSGI: a status above 999 in ``start_response()`` is refused.
- Node.js: ``setHeader()``, ``appendHeader()``, ``removeHeader()`` and
  ``writeHead()`` called after the response headers were sent do not change
  the response, and now log a warning. 1.38 will throw
  ``ERR_HTTP_HEADERS_SENT``, as Node.js does. Node.js counts ``writeHead()``
  as sending them: ``setHeader()`` and a second ``writeHead()`` after
  ``writeHead()`` still change the response here, and now log a warning too.
- Java: ``request.getLocalPort()`` returns the port of the listener; it
  returned 80 for an IPv4 listener on any port. Check an application that
  builds links with it. ``request.login()`` logs a warning and will throw
  ``ServletException`` in 1.38.
- unitd exits with status 1 when the discovery process fails before it
  reports the language modules. Before, it stayed running and served nothing.
- An entry of the ``"access"`` ``"filesystem"`` array of a ``wasm`` or
  ``wasm-wasi-component`` application that is not a string or has a null
  character is accepted as before, with a warning in the log. Correct it
  before 1.38, which will refuse it.
- The Node.js module replaces a CR, LF or NUL in a response header name or
  value, with a space in a value and ``_`` in a name, and logs a warning.
- Applications that use libunit, such as Go and Node.js applications, must be
  built again with libunit 1.37.4. One built with libunit 1.37.3 cannot serve
  requests through Unit: the log says ``versions mismatch``.
- Go: build with the new Go package as well. Two fixes are in the package: a
  request with a body that could stay without an answer, and a process that
  did not exit at the ``requests`` limit.
- Java, Python and Perl on musl, as in the Alpine images: the default stack
  of a worker thread is as large as the soft stack limit, up to 8M, when
  ``thread_stack_size`` is not set.
- For methods other than GET and HEAD, a ``fallback`` of a ``share`` that
  does not pass to a route now uses its own ``response_headers``, not those
  of the ``share``. Set on it the headers of the ``share`` that are still
  needed, such as security headers.
- A ``share`` with a chain of more than 127 actions whose fallbacks pass to
  the next route gets status 500 for GET and HEAD requests too.
- On Linux, unitd logs a warning when it attempts to change the mode or the
  owner of a Unix socket file and cannot check that the file is the socket
  that it created; for the control socket the warning goes to standard error.
- The proxy reads a response from the upstream at most about 1 MB ahead of
  the client. With a slow client, the upstream has to wait too, and its own
  send timeout can end a large response.
- The Docker entrypoint warns when ``/docker-entrypoint.d/`` has more than
  one ``.json`` file, and names the file that stays.

Review the changelog for the complete list of changes and for the exact
wording of each entry.

Release Details and Contributors
================================

- `Published release notes and contributor acknowledgments
  <https://github.com/freeunitorg/freeunit/releases/tag/1.37.4>`_.
- `Complete 1.37.4 changelog
  <https://github.com/freeunitorg/freeunit/blob/1.37.4/CHANGES>`_.
- `unitctl changelog
  <https://github.com/freeunitorg/freeunit/blob/1.37.4/tools/unitctl/CHANGELOG.md>`_.
- `Changes since 1.37.3
  <https://github.com/freeunitorg/freeunit/compare/1.37.3...1.37.4>`_.
