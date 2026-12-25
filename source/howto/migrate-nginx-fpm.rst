.. meta::
   :og:description: Move a PHP or Drupal site from nginx and PHP-FPM to
                    FreeUnit: map the configuration by hand and check it
                    with a throwaway FreeUnit.

.. _howto-migrate-nginx-fpm:

##############################
Migrate from nginx and PHP-FPM
##############################

This page is for teams that run a PHP site on nginx and PHP-FPM and want to
run it on FreeUnit.  The examples use Drupal.  The same steps apply to other
PHP applications with one front controller.

FreeUnit runs PHP itself.  For this site, it replaces both nginx and
PHP-FPM.  Your code, Composer, Drush and the database do not change.

.. note::

   A converter from nginx and PHP-FPM files to FreeUnit JSON is planned
   (`freeunit-exp #179
   <https://github.com/freeunitorg/freeunit-exp/issues/179>`__).  It does
   not exist yet.  This page shows the mapping by hand.

For the steps before, during and after the switch, use the
:doc:`migration-checklist`.

.. _howto-migrate-nginx-fpm-order:

******************************
How FreeUnit selects a handler
******************************

FreeUnit checks the route steps in the order that you write them.  The first
step whose **match** succeeds handles the request.  A step without **match**
handles every request that reaches it.

nginx selects a **location** block by its own rules.  Do not copy your
**location** blocks in the order of your nginx file.  Read the rules for
**location** in the nginx documentation for your nginx version.  Then write
the route steps in the order that gives the result you want.

.. _howto-migrate-nginx-fpm-recipe:

****************************
Start from the Drupal recipe
****************************

Do not translate your nginx file line by line.  Start from the configuration
below.  Then add only what your nginx file and your pool file do in addition.

The route steps have this order:

#. The deny list returns 404.
#. The PHP entry points go to the **direct** target.
#. Every other **.php** URI returns 404.
#. The **share** serves static files.  Its **fallback** sends all other
   requests to the **index** target, which runs **index.php**.

.. code-block:: json

   {
       "listeners": {
           "*:80": {
               "pass": "routes"
           }
       },

       "routes": [
           {
               "match": {
                   ":nxt_hint:`uri <The deny list.  Regular expressions that start with ~(?i) ignore case>`": [
                       "!*/.well-known/*",
                       "*/.*",
                       "/vendor/*",
                       "/sites/*/settings*.php",
                       "/sites/*/private/*",
                       "/sites/*/files/private/*",
                       "~(?i)\\.(engine|inc|install|make|module|po|profile|sh|theme|tpl|twig|xtmpl|ya?ml|[^/.]*sql|bak|orig|save|swo|swp)$",
                       "*~",
                       "~(?i)/(composer\\.(json|lock)|package(-lock)?\\.json|yarn\\.lock|web\\.config)$",
                       "~/(Entries[^/]*|Repository|Root|Tag|Template)$"
                   ]
               },

               "action": {
                   "return": 404
               }
           },
           {
               "match": {
                   ":nxt_hint:`uri <The PHP entry points.  The /* forms keep PATH_INFO>`": [
                       "/index.php",
                       "/index.php/*",
                       "/update.php",
                       "/update.php/*",
                       "/core/install.php",
                       "/core/install.php/*",
                       "/core/rebuild.php",
                       "~^/core/modules/system/tests/https?\\.php"
                   ]
               },

               "action": {
                   "pass": "applications/drupal/direct"
               }
           },
           {
               "match": {
                   ":nxt_hint:`uri <Every other .php URI, in any letter case>`": "~(?i)\\.php(/|$)"
               },

               "action": {
                   "return": 404
               }
           },
           {
               "action": {
                   ":nxt_hint:`share <Serves static files>`": ":nxt_ph:`/path/to/app/web <Path to the web/ directory; use a real path in your configuration>`$uri",
                   "fallback": {
                       "pass": ":nxt_hint:`applications/drupal/index <Sends all other requests to index.php>`"
                   }
               }
           }
       ],

       "applications": {
           "drupal": {
               "type": "php",
               "processes": {
                   "max": 8,
                   "spare": 1
               },

               "targets": {
                   "direct": {
                       "root": ":nxt_ph:`/path/to/app/web/ <Path to the web/ directory; use a real path in your configuration>`"
                   },

                   "index": {
                       "root": ":nxt_ph:`/path/to/app/web/ <Path to the web/ directory; use a real path in your configuration>`",
                       "script": "index.php"
                   }
               }
           }
       }
   }

Set **processes** from your pool file.  See `Processes`_.

.. warning::

   Keep the deny list as the first step.  Do not move the deny patterns into
   a step that passes requests on.  Do not put a **share** step before the
   deny list.  If a **share** comes first, a request for
   **/sites/default/settings.php** returns the file as text, with your
   database password in it.  The :doc:`drupal` page explains each step.

.. warning::

   A pattern that starts with **!** is a negation.  FreeUnit checks the
   negated patterns of a **uri** array first.  If the URI matches a negated
   pattern, the whole **match** fails, and the request goes to the next
   step.  So **"!\*/.well-known/\*"** exempts **/.well-known/** from every
   other pattern in the deny list.  For example, **/.git/config** gets 404,
   and **/.well-known/acme** goes on to the next step.  Add a negated
   pattern to the deny list only for a path that must pass every deny
   pattern.

Letter case
===========

A glob such as **\*.yml** matches case-sensitively.  It does not match
**/a.YML**.  A regular expression that starts with **~(?i)** ignores case.
The recipe above uses such expressions for the file types, so
**/core/composer.JSON** and **/a.YML** also get 404.

The :doc:`drupal` page uses case-sensitive globs.  Read its warning about
letter case before you choose a version.  If the document root can be on a
case-insensitive file system, use the recipe on this page.

.. _howto-migrate-nginx-fpm-mapping:

*****************
Mapping reference
*****************

The tables below name an nginx or PHP-FPM directive and the FreeUnit option
for it.  They do not repeat the nginx or PHP-FPM defaults.  Read each value
from your own files.  If a directive is not in your files, find its default
in the nginx or PHP-FPM documentation for your version.

Listeners and server blocks
===========================

.. list-table::
   :header-rows: 1

   * - nginx
     - FreeUnit

   * - **listen 80;**
     - A listener: **"\*:80": {"pass": "routes"}**.  A listener must have
       **pass** or **application**.

   * - **listen ... backlog=N**
     - The listener option **backlog**.

   * - **listen 443 ssl;**, **ssl_certificate**, **ssl_certificate_key**
     - The listener option **tls**, with **certificate** set to the name of a
       certificate bundle.  Upload the bundle first.  See :ref:`configuration-ssl`.
       FreeUnit refuses a configuration that names a bundle it does not
       have.

   * - **server_name**
     - **host** in the **match** of a route step.  For several **server**
       blocks, use one route step for each host, or one named route for
       each host.

   * - **set_real_ip_from**, **real_ip_header**, a **X-Forwarded-Proto**
       header from a proxy
     - The listener option **forwarded**: **source** (required),
       **client_ip**, **protocol**, **recursive**.  See the example below.

A listener behind a proxy, from the DDEV add-on.  Replace the **source**
list with the addresses of your proxy:

.. code-block:: json

   {
       "listeners": {
           "*:80": {
               "pass": "routes",
               "forwarded": {
                   "client_ip": "X-Forwarded-For",
                   "protocol": "X-Forwarded-Proto",
                   "source": [
                       "127.0.0.1",
                       "10.0.0.0/8",
                       "172.16.0.0/12",
                       "192.168.0.0/16"
                   ]
               }
           }
       }
   }

With **protocol** set, PHP sees **HTTPS** when the proxy sends
**X-Forwarded-Proto: https**.  You do not need a **fastcgi_param HTTPS**
line.

location blocks
===============

.. list-table::
   :header-rows: 1

   * - nginx
     - FreeUnit route step

   * - **location = /x**
     - **"uri": "/x"**

   * - **location /p/**, **location ^~ /p/**
     - **"uri": "/p/\*"**

   * - **location ~ RE**
     - **"uri": "~RE"**.  FreeUnit refuses an invalid regular expression
       with 400.

   * - **location ~\* RE**
     - **"uri": "~(?i)RE"**

   * - **deny all;** or **return 404;** in a **location**
     - A step with **"action": {"return": 404}**.  Put it in the deny list.

   * - **allow** and **deny** with addresses
     - **source** in the **match** of a route step.

   * - **return 301 URL;**
     - **"action": {"return": 301, "location": "URL"}**

   * - **add_header**, **expires**
     - **response_headers** in the **action**.  Write the header and the
       value that you want.  FreeUnit refuses **Content-Length** and
       **Transfer-Encoding** here.

try_files and the front controller
==================================

.. list-table::
   :header-rows: 1

   * - nginx
     - FreeUnit

   * - **root /path/to/app/web;**
     - **"share": "/path/to/app/web$uri"** on the **share** action, and
       **"root": "/path/to/app/web/"** in each PHP target.

   * - **try_files $uri /index.php?$query_string;**
     - The last route step: a **share** with
       **"fallback": {"pass": "applications/drupal/index"}**.  The **index**
       target has **"script": "index.php"**.

   * - **location @rewrite { rewrite ^ /index.php; }**
     - The same **fallback**.

   * - **location ~ \\.php$ { fastcgi_pass ...; }**
     - A step that lists the allowed scripts and passes to
       **applications/drupal/direct**.  Then a step that returns 404 for
       every other **.php** URI.

   * - **fastcgi_split_path_info**
     - No option.  The **direct** target handles **/index.php/...** when
       the route step lists **/index.php/\***.

   * - **try_files $uri $uri/ ...**, **index index.php;**
     - The **share** action has an **index** option for a static index
       file.  The PHP application has an **index** option too.  Test
       directory URIs after the switch.

PHP-FPM pool
============

.. list-table::
   :header-rows: 1

   * - PHP-FPM
     - FreeUnit application option

   * - **pm = static**, **pm.max_children = N**
     - **"processes": N**.  N is an integer, 1 or more.

   * - **pm = dynamic**, **pm.max_children**, **pm.min_spare_servers**
     - **"processes": {"max": M, "spare": S}**.  **spare** must not be
       greater than **max**.

   * - **pm = ondemand**, **pm.process_idle_timeout**
     - **"processes": {"max": M, "spare": 0, "idle_timeout": T}**.
       **idle_timeout** is in seconds.  Its default is 15.

   * - **pm.max_requests**
     - **"limits": {"requests": N}**

   * - **request_terminate_timeout**, and **fastcgi_read_timeout** in nginx
     - **"limits": {"timeout": T}**, in seconds.  The default is 0: no
       timeout.  From 1.37.0, it also bounds the wait for a free process.
       See the note below the table.

   * - **user**, **group**
     - **user**, **group**

   * - **chdir**
     - **working_directory**

   * - **env[NAME] = value**
     - **"environment": {"NAME": "value"}**.  Values are strings.  PHP
       reads them with **getenv()**.  See `FastCGI parameters`_.

   * - **clear_env**
     - No option.  List in **environment** each variable that your code
       reads.

   * - **pm.status_path**, **ping.path**
     - No option.  Use **GET /status** on the control socket.  See
       :doc:`../statusapi`.

   * - **security.limit_extensions**
     - No option.  The route steps decide which scripts run.

FreeUnit cannot interrupt a running PHP script.  Do not use
**limits.timeout** as the only bound for long jobs.  See "Bounding a job" on
the :doc:`drupal` page.

PHP values
==========

.. list-table::
   :header-rows: 1

   * - PHP-FPM
     - FreeUnit, in the application **options**

   * - **php_admin_value[NAME] = VALUE**
     - **"admin": {"NAME": "VALUE"}**

   * - **php_value[NAME] = VALUE**
     - **"user": {"NAME": "VALUE"}**

   * - **php_admin_flag[NAME] = on**
     - **"admin": {"NAME": "1"}**

   * - **php -c** or the **php.ini** of the pool
     - **"file": "/path/to/php.ini"**.  Set the scan directory with
       **PHP_INI_SCAN_DIR** in **environment**.

Every value in **admin** and **user** must be a JSON string.  Write
**"opcache.enable": "1"**, not **"opcache.enable": 1**.  A number is refused:

.. code-block:: none

   The "opcache.enable" PHP option must be a string.

Some settings work only in the **php.ini** file that **file** names, because
PHP reads them only at start-up.  Examples are
**opcache.memory_consumption**, **opcache.jit_buffer_size** and
**opcache.preload**.  See :ref:`howto-drupal-settings`.

An application with PHP options:

.. code-block:: json

   {
       "applications": {
           "drupal": {
               "type": "php",
               "processes": {
                   "max": 8,
                   "spare": 1
               },

               "limits": {
                   "requests": 10000
               },

               "options": {
                   "file": ":nxt_ph:`/path/to/php.ini <The php.ini file for this application>`",
                   "admin": {
                       "memory_limit": "256M",
                       "opcache.validate_timestamps": "0"
                   },

                   "user": {
                       "display_errors": "0"
                   }
               },

               "environment": {
                   "PHP_INI_SCAN_DIR": ":nxt_ph:`/path/to/conf.d <Scan directory; an empty string turns the scan off>`"
               },

               "targets": {
                   "direct": {
                       "root": ":nxt_ph:`/path/to/app/web/ <Path to the web/ directory; use a real path in your configuration>`"
                   },

                   "index": {
                       "root": ":nxt_ph:`/path/to/app/web/ <Path to the web/ directory; use a real path in your configuration>`",
                       "script": "index.php"
                   }
               }
           }
       }
   }

With **opcache.validate_timestamps** set to 0, restart the application after
each deploy.  See :ref:`howto-drupal-settings`.

Server-wide HTTP settings
=========================

In FreeUnit these options are global, in **settings.http**.  If your nginx
file sets one of these directives in more than one block, with different
values, choose one value.  Write sizes in bytes and times in seconds.

.. list-table::
   :header-rows: 1

   * - nginx
     - **settings.http**
     - FreeUnit default

   * - **client_max_body_size**
     - **max_body_size**, in bytes.  Must not be negative.
     - 8388608 (8 MiB)

   * - **client_header_timeout**
     - **header_read_timeout**
     - 30

   * - **client_body_timeout**
     - **body_read_timeout**
     - 30

   * - **send_timeout**
     - **send_timeout**
     - 30

   * - **keepalive_timeout**
     - **idle_timeout**
     - 30

   * - **large_client_header_buffers N SIZE**
     - **large_header_buffers** (N) and **large_header_buffer_size**
       (SIZE in bytes)
     - 4 and 8192

   * - **client_body_buffer_size**
     - **body_buffer_size**
     - 16384

   * - **client_body_temp_path**
     - **body_temp_path**
     -

   * - **server_tokens off;**
     - **"server_version": false**
     -

   * - **gzip**, **gzip_types**
     - **compression**, with **types** and **compressors**.  Both are
       required.
     - off

If your nginx file has **client_max_body_size 0**, do not copy the 0.  Find
out what the largest upload of your site is, and set **max_body_size** to a
value above it.

An example **settings** object:

.. code-block:: json

   {
       "settings": {
           "http": {
               "max_body_size": 134217728,
               "header_read_timeout": 30,
               "body_read_timeout": 30,
               "send_timeout": 30,
               "idle_timeout": 30,
               "server_version": false
           }
       }
   }

Logs and start options
======================

.. list-table::
   :header-rows: 1

   * - nginx
     - FreeUnit

   * - **access_log /path/to/access.log;**
     - The top-level **access_log** option: a path, or an object with
       **path**, **format** and **if**.  There is one access log for the
       whole configuration.

   * - **error_log**
     - Not in the configuration.  Start **unitd** with **--log FILE**.

   * - **worker_processes**
     - No equal.  Leave **settings.listen_threads** unset.  See
       :ref:`howto-drupal-settings`.

.. code-block:: json

   {
       "access_log": ":nxt_ph:`/path/to/access.log <Path to the access log>`"
   }

********
Settings
********

PHP settings
============

Put each **php_admin_value** and **php_value** of your pool into **admin** or
**user**, as in `PHP values`_.  Then compare the result with the running
site.  A short script that prints **ini_get()** for the values you care about
shows what PHP uses.  Run it under PHP-FPM and under FreeUnit, then compare
the two outputs.  Remove the script after the test.

Processes
=========

Without a **processes** option, FreeUnit runs one process for the
application.  One slow request then blocks the site.  Set **processes** from
your pool file, as in `PHP-FPM pool`_.  The :doc:`drupal` page has more
advice on **spare** and on router threads.

FastCGI parameters
==================

FreeUnit does not use FastCGI between the router and PHP.  The PHP module
fills **$_SERVER** itself.  It sets these variables when the request has a
value for them:

- **DOCUMENT_ROOT**, **SCRIPT_FILENAME**, **SCRIPT_NAME**, **PHP_SELF**,
  **PATH_INFO**
- **REQUEST_METHOD**, **REQUEST_URI**, **QUERY_STRING**, **SERVER_PROTOCOL**
- **REMOTE_ADDR**, **SERVER_ADDR**, **SERVER_NAME**, **SERVER_PORT**,
  **HTTPS**, **SERVER_SOFTWARE**
- **CONTENT_LENGTH**, **CONTENT_TYPE**
- one **HTTP_\*** variable for each request header

PHP adds **REQUEST_TIME** and **REQUEST_TIME_FLOAT**.  Other names are not
set, for example **REMOTE_PORT**, **REQUEST_SCHEME**, **DOCUMENT_URI** and
**GATEWAY_INTERFACE**.

Check each **fastcgi_param** line in your nginx file, and each
**fastcgi_params** file that it includes:

- For a name in the list above, you do not need to write anything.
- For a line that sets **HTTPS** from a proxy header, use
  **forwarded.protocol** on the listener.
- For a line that sets a fixed value, add the name to **environment**.
  PHP then returns the value from **getenv()**.  The value is not in
  **$_SERVER**.  If your code reads it from **$_SERVER**, change the code.
- For any other line, find the code that reads the value.  Make sure that
  the code still works without it.

Cron
====

Drupal's **automated_cron** module runs cron in a visitor's request.  On
FreeUnit, run cron outside the request.  See
:ref:`howto-drupal-automated-cron`.

.. _howto-migrate-nginx-fpm-check:

****************
Check the result
****************

FreeUnit has no command that checks a configuration file offline.  FreeUnit
checks a configuration when you upload it with **PUT /config**.  So upload
the new configuration to a throwaway FreeUnit before you use it.

The commands below start a throwaway **unitd** in a new directory and upload
the file.  In the Debian packages from 1.36.0, the binary is
**/usr/sbin/freeunitd**.

.. code-block:: console

   $ cd "$(mktemp -d)" && mkdir state tmp
   $ unitd --no-daemon --user "$(id -un)" --control unix:c.sock \
           --pid "$PWD/u.pid" --statedir "$PWD/state" --tmpdir "$PWD/tmp" \
           --log "$PWD/u.log" \
           --modulesdir :nxt_ph:`/path/to/modules <The language module directory of your installation>` &
   $ curl -sS --fail-with-body -X PUT --unix-socket c.sock \
          --data-binary @:nxt_ph:`/path/to/config.json <The configuration to check>` http://localhost/config

**unitd --help** prints the default module directory of your build.

To stop the throwaway **unitd**:

.. code-block:: console

   $ kill "$(cat u.pid)"

The answer has one of these forms:

- **200** with **{"success": "Reconfiguration done."}**: FreeUnit applied the
  configuration.

- **400** with **"error": "Invalid configuration."**: a schema error.
  **curl --fail-with-body** exits with code 22 and prints the body.
  **location.path** is a JSON pointer (RFC 6901) to the option, or to the
  object that holds it.  **suggestion** is present only when FreeUnit finds
  a close spelling.  An example:

  .. code-block:: json

     {
         "error": "Invalid configuration.",
         "detail": "Unknown parameter \"listners\".",
         "location": {
             "path": ""
         },

         "suggestion": "listeners"
     }

- **400** with **"error": "Invalid JSON."**: a syntax error.
  **location.offset**, **location.line** and **location.column** show where.

- **500** with **"error": "Failed to apply new configuration."**: the
  configuration is valid, but FreeUnit cannot run it.  Read the log file.

A 200 answer means "applied", not only "valid".  FreeUnit opens the listeners
and starts the application.  Note these limits:

- The throwaway **unitd** needs the PHP module.  Without it, the answer is
  400 with this **detail**:

  .. code-block:: none

     The module to run "php" is not found among the available application modules.

- The build must have the features that the configuration uses.  For
  example, a build without TLS refuses the **tls** option with
  **Unknown parameter "tls".**

- A listener that FreeUnit cannot open gives 500.  For example, a port that
  another program already uses.  For the check, change the listener ports
  to free ports.

- A document root that does not exist gives 500, because the application
  does not start.  Run the check where the document root exists.

- Keep the control socket path short.  A long absolute path can fail with
  **bind(...) failed (22: Invalid argument)** in the log.  The relative path
  **c.sock** above works.

- If FreeUnit refuses a **PUT**, the running configuration stays as it was.

.. _howto-migrate-nginx-fpm-not-converted:

*************************
What this page leaves out
*************************

This page has no mapping for the items below.  Do each of them by hand, or
keep the function in another component in front of FreeUnit.

From the nginx file:

- **rewrite** with regular expression captures, **if**, **map**, **set**
- **auth_basic**
- **limit_req**, **limit_conn**
- **error_page**
- **internal** and **X-Accel-Redirect**
- **fastcgi_cache**, **proxy_cache**
- **fastcgi_buffers** and other buffer settings
- **fastcgi_intercept_errors**
- **fastcgi_param** lines that use nginx variables (see `FastCGI
  parameters`_)
- **include** files: open each one and map its content
- **http2**, **http3**
- **sendfile**, **open_file_cache**
- **log_format**, **log_not_found**, and **access_log off** in one
  **location**
- **client_max_body_size 0**

From the pool file:

- **listen** and the other **listen.\*** settings
- **pm.start_servers**, **pm.max_spare_servers**
- **slowlog**, **request_slowlog_timeout**
- **chroot**, **rlimit_files**, **rlimit_core**
- **catch_workers_output**

.. seealso::

   - :doc:`migration-checklist`
   - :doc:`drupal`
   - :ref:`migration-behaviour-changes`, if you come from NGINX Unit
