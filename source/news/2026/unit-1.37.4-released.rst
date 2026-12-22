.. meta::
   :og:description: FreeUnit 1.37.4 fixes security issues in the main
                    process and updates Wasmtime to 48.0.12, accepts an
                    abstract control socket, loads each language module in
                    its own process, and fixes router, controller and
                    language module bugs.

:orphan:

.. _release-1-37-4:

########################
FreeUnit 1.37.4 Released
########################

FreeUnit 1.37.4 was released on **25 December 2026**. It is a bug-fix
release with three security fixes.

The security fixes are in the main process and in Wasmtime: the name check of
a certificate or script request from the router, the unmount of ``rootfs``
mounts without a mount namespace, and the update of Wasmtime to 48.0.12. The
first two need a compromised router process or an application user who can
write to the rootfs.

The release also fixes router crashes during a configuration update, leaks
after a configuration that failed to apply, and two faults of
``idle_timeout``. unitd now starts with an abstract UNIX control socket, and
it loads each language module in its own process, which fixes the PHP modules
on Alpine Linux. There are fixes for the Python, Perl, Ruby and WebAssembly
modules and for libunit.

.. _release-1-37-4-security:

Security Fixes
==============

- **Certificate and script requests to the main process.** The router asks
  the main process for the file of a certificate bundle or an njs script by
  name. The main process opened any path that the request named, such as
  ``../`` followed by a file name, and gave the router the descriptor. A
  name without a NUL made the main process read past the message. A router
  process that an attacker controls was able to get a descriptor of a file
  that only root can open in this way. The name is now checked as for storing and deleting a bundle: it is
  not empty, has no ``/``, does not start with ``.``, and has nothing after
  the NUL. The names of script requests are checked the same way.
- **Unmount of rootfs mounts.** Without a mount namespace, the main process
  unmounted the ``rootfs`` mount destinations of an application as root, by
  path, and it followed symlinks. A rootfs that the application user can
  write could hold a symlink, such as ``proc``, that points outside the
  rootfs. The main process then detached the host mount at that place. The
  unmount now walks each destination inside the rootfs, as the mount does,
  and skips one that leaves it, with an alert. Only an application with
  ``rootfs`` isolation and no ``mount`` namespace is affected.
- **Wasmtime 48.0.12.** The ``wasm-wasi-component`` module and the ``wasm``
  module use Wasmtime 48.0.12. It fixes RUSTSEC-2026-0629 to
  RUSTSEC-2026-0648, which 48.0.11 fixed, and RUSTSEC-2026-0691,
  RUSTSEC-2026-0692 and RUSTSEC-2026-0693. In the worst case a guest could
  crash the host or corrupt its memory. The WebAssembly modules get the fix
  when they are built from this release.

.. _release-1-37-4-startup:

Startup and Control Socket
==========================

- unitd did not exit when it could not create the pid file. The reason was
  not logged, and the main process stayed, with the control socket bound and
  no other process started. The failure is now logged at alert level, and
  unitd exits with status 1.
- With an abstract UNIX socket as the control socket,
  ``--control unix:@name``, unitd failed to start with ``chmod("") failed``.
  It starts now, on Linux. Such a socket has no file and no file
  permissions. The peer credential check of the controller is its access
  control: the controller accepts root and the user that unitd runs as, and
  ``--control-user`` and ``--control-group`` only add to the peers that it
  accepts. Every process in the network namespace can connect to the name,
  so the check is what protects the socket.
- unitctl connects to an abstract control socket too. It looked for a file
  named ``@name`` and reported that the socket was not found.
- unitd that started with an empty environment, as with ``env -i``, leaked a
  buffer the size of its command line in each process.

.. _release-1-37-4-modules-startup:

Language Modules at Startup
===========================

On Alpine Linux, the PHP 8.4, 8.5 and 8.6 libraries share one file name. The
second PHP module then failed to load with ``symbol not found``, because
one process loaded all modules to read their versions. Each language
module is now loaded in its own process at startup. A module that crashes or
fails there is skipped, with an alert, and the other modules stay available.

.. _release-1-37-4-router:

Router and Configuration
========================

- The router process could crash when a connection to a TLS listener sent its
  first bytes after a configuration update had removed ``tls`` from that
  listener. Such a connection is now closed.
- A ``share`` made one nested call for each share path with no file and for
  each ``fallback``. So a long fallback chain or a fallback cycle crashed the
  router on musl, and very many share paths crashed it on glibc. The shares
  and the fallbacks are now tried in a loop. A chain of more than 127 actions
  whose fallbacks pass to the next route now gets ``500`` for GET and HEAD
  requests too.
- A configuration that failed to apply left resources behind: the engines and
  threads of ``listen_threads`` with their descriptors, the listen sockets
  that were not yet created, the njs state, and the descriptors of its
  applications. A few such requests used up the descriptors of the router,
  and it stopped accepting connections. An application whose configuration
  failed at a late step could also make the router read freed memory and
  exit. A configuration that no listener uses, or that opens an access log,
  also leaked its njs state.
- The router process could crash when an application process exited, for
  example at ``"limits": {"requests"}``, while its application was being
  removed or changed in the configuration.
- The ``idle_timeout`` of an application could stop a process that had just
  taken a request. The router then answered ``500`` for a request that the
  process ran, or left a request in the queue with no process to start for
  it. With several contexts in one process, the process count could wrap, and
  after that no process started again. A process that the idle timer stops
  now stays in the application until it exits.
- A ``sendfile()`` write was not bounded by the write limit of a connection,
  so one connection could hold the router engine for longer than intended.
- A port could stop delivering messages after a message with descriptors
  could not be held back for its marker, and queue messages could run before
  a held message that they depend on.
- A failed memory allocation for a chunk header, or for an upstream
  connection of a ``proxy`` action, leaked the request and its connection, or
  read memory that was not set.
- The controller could use freed memory when a control request waited for an
  earlier one, or for the answer of the router, for longer than 300 seconds
  after its first read found no data.

.. _release-1-37-4-languages:

Language Modules and libunit
============================

- **Python ASGI.** A task that the application left running could call
  ``send()`` or ``receive()`` after the request had finished. A body sent
  then could go into the response of the next request of the process, and a
  WebSocket ``send()`` crashed the process. Such calls now raise an error. A
  body delivery that held more than one message now serves every waiting
  ``receive()``, and a ``receive()`` that waits when a WebSocket closes now
  leaves the connection marked disconnected.
- **Python WSGI.** ``start_response()`` leaked its status string when the
  status code was not a number.
- **Perl.** Every delayed or streaming response leaked the responder
  reference and grew the Perl stack.
- **Ruby.** An application that wrote to ``rack.errors`` or read
  ``rack.input`` of a request from an ``at_exit`` block or the
  ``on_worker_shutdown`` hook read freed memory at process exit. A debug
  build could crash when a Ruby thread allocated these streams.
- **WebAssembly.** When the guest ended the response before it had read the
  whole request body, the module went on reading the body from released
  buffers. The ``wasm-wasi-component`` module answered ``400`` for a request
  header value with bytes above 127; it now gives such a value to the
  component as bytes.
- **libunit.** An application with several threads could unmap or lose a
  shared memory segment of another thread when sending a new segment failed.
  libunit also kept both descriptors of a socket pair when the
  ``SO_PASSCRED`` setup failed.

.. _release-1-37-4-docker:

Docker Images and Dependencies
==============================

- The NTS PHP 8.6 images, ``php-8.6``, are based on PHP 8.6.1.
- The ``wasm`` module builds with libunit-wasm 0.6.0.

.. _release-1-37-4-upgrade:

Upgrade Notes
=============

Some behavior changes are visible to operators and applications:

- unitd exits with status 1 when it cannot create the pid file. Before, the
  main process stayed without a working instance. Check that the pid path is
  writable, above all in a container with a read-only root file system.
- unitd starts one short process for each language module at startup. A
  module that fails to load is skipped with an alert in the log, so check the
  log if an application type is missing after the upgrade.
- A Python ASGI application gets an error from ``send()`` or ``receive()``
  on a request that has finished.
- A process that the idle timer stops stays in its application until it
  exits.
- A ``share`` with a chain of more than 127 fallback actions gets ``500`` for
  GET and HEAD requests, as for the other methods.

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
