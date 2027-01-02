.. meta::
   :og:description: Move a PHP or Drupal site from nginx and PHP-FPM to
                    FreeUnit: map the configuration by hand and check it
                    with a throwaway FreeUnit.

.. _howto-migrate-nginx-fpm:

##############################
Migrate from nginx and PHP-FPM
##############################

FreeUnit runs PHP itself, so it replaces both nginx and PHP-FPM.  Your code,
Composer, Drush and the database do not change.  The examples use Drupal; the
same steps apply to other PHP applications with one front controller.

This page maps the configuration by hand.  A converter is planned
(`freeunit-exp #179
<https://github.com/freeunitorg/freeunit-exp/issues/179>`__).  For the steps
before, during and after the switch, use the :doc:`migration-checklist`.

.. _howto-migrate-nginx-fpm-order:

******************************
How FreeUnit selects a handler
******************************

FreeUnit checks the route steps in the order that you write them.  The first
step whose **match** succeeds handles the request.  A step without **match**
handles every request that reaches it.

nginx selects a **location** block by `other rules
<https://nginx.org/en/docs/http/ngx_http_core_module.html#location>`__, so do
not copy the order of your **location** blocks.

.. _howto-migrate-nginx-fpm-recipe:

****************************
Start from the Drupal recipe
****************************

Do not translate your nginx file line by line.  Start from this configuration,
and add only what your nginx and pool files do in addition.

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
                       "/core/authorize.php",
                       "/core/install.php",
                       "/core/install.php/*",
                       "/core/modules/statistics/statistics.php",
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

Set **processes** from your pool file, as in `PHP-FPM pool`_.  The
:doc:`drupal` page explains each step.

.. warning::

   Keep the deny list as the first step.  If a **share** comes before it, a
   request for **/sites/default/settings.php** returns the file as text, with
   your database password in it.

.. warning::

   A pattern that starts with **!** exempts its paths from every other
   pattern of the deny list: **/.git/config** gets 404, but
   **/.well-known/acme** goes on to the next step.  Add such a pattern only
   for a path that must pass all of them.

Globs are case-sensitive: **\*.yml** does not match **/a.YML**.  The
**~(?i)** expressions of this recipe ignore case, so **/core/composer.JSON**
and **/a.YML** also get 404.  The recipe on the :doc:`drupal` page uses globs;
if the document root can be on a case-insensitive file system, use this one.

.. _howto-migrate-nginx-fpm-mapping:

*****************
Mapping reference
*****************

Read each value from your own files.  If a directive is not there, find its
default in the nginx or PHP-FPM documentation for your version.

Listeners and server blocks
===========================

.. list-table::
   :header-rows: 1

   * - nginx
     - FreeUnit

   * - **listen 80;**
     - A listener: **"\*:80": {"pass": "routes"}**.

   * - **listen ... backlog=N**
     - The listener option **backlog**.

   * - **listen 443 ssl;**, **ssl_certificate**, **ssl_certificate_key**
     - The listener option **tls**, with **certificate** set to the name of a
       certificate bundle.  Upload the bundle first.  See
       :ref:`configuration-ssl`.

   * - **server_name**
     - **host** in the **match** of a route step.  For several **server**
       blocks, use one step or one named route for each host.

   * - **set_real_ip_from**, **real_ip_header**, a **X-Forwarded-Proto**
       header from a proxy
     - The listener option **forwarded**: **source** (required),
       **client_ip**, **protocol**, **recursive**.  See the example below.

A listener behind a proxy.  Replace the **source** list with the addresses of
your proxy:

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
**X-Forwarded-Proto: https**.  This replaces a **fastcgi_param HTTPS** line.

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
     - **response_headers** in the **action**, except **Content-Length** and
       **Transfer-Encoding**.  Set a site-wide header, such as
       **X-Frame-Options**, in each **action** and also in each **fallback**:
       the headers of a **share** are not sent for its **fallback**.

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
     - The **index** option of the **share** action, for a static file, or of
       the PHP application.  Test directory URIs after the switch.

PHP-FPM pool
============

Without **processes**, FreeUnit runs one process for the application, and one
slow request blocks the site.  The :doc:`drupal` page has more advice on
**spare**.

.. list-table::
   :header-rows: 1

   * - PHP-FPM
     - FreeUnit application option

   * - **pm = static**, **pm.max_children = N**
     - **"processes": N**

   * - **pm = dynamic**, **pm.max_children**, **pm.min_spare_servers**
     - **"processes": {"max": M, "spare": S}**, with S not greater than M.

   * - **pm = ondemand**, **pm.process_idle_timeout**
     - **"processes": {"max": M, "spare": 0, "idle_timeout": T}**.
       **idle_timeout** is in seconds, 15 by default.

   * - **pm.max_requests**
     - **"limits": {"requests": N}**

   * - **request_terminate_timeout**, and **fastcgi_read_timeout** in nginx
     - **"limits": {"timeout": T}**, in seconds.  The default is 0: no
       timeout.  From 1.37.0, it also bounds the wait for a free process.
       It cannot interrupt a running PHP script; for long jobs, see "Bounding
       a job" on the :doc:`drupal` page.

   * - **user**, **group**
     - **user**, **group**

   * - **chdir**
     - **working_directory**

   * - **env[NAME] = value**
     - **"environment": {"NAME": "value"}**.  PHP reads the values with
       **getenv()**.

   * - **clear_env**
     - No option.  List in **environment** each variable that your code
       reads.

   * - **pm.status_path**, **ping.path**
     - No option.  Use **GET /status** on the control socket.  See
       :doc:`../statusapi`.

   * - **security.limit_extensions**
     - No option.  The route steps decide which scripts run.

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

Every value in **admin** and **user** must be a JSON string:
**"opcache.enable": "1"**, not **"opcache.enable": 1**.

PHP reads some settings only at start-up, such as
**opcache.memory_consumption**, **opcache.jit_buffer_size** and
**opcache.preload**.  Put them in the **php.ini** file that **file** names.
See :ref:`howto-drupal-settings`.

In the application object:

.. code-block:: json

   {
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
       }
   }

With **opcache.validate_timestamps** set to 0, restart the application after
each deploy.

To compare the PHP settings, run a short script that prints **ini_get()** for
the values you care about under PHP-FPM and under FreeUnit.  Remove the script
after the test.

Server-wide HTTP settings
=========================

In FreeUnit these options are global, in **settings.http**.  If your nginx
file sets different values in several blocks, choose one.  Write sizes in bytes
and times in seconds.

.. list-table::
   :header-rows: 1

   * - nginx
     - **settings.http**
     - FreeUnit default

   * - **client_max_body_size**
     - **max_body_size**.  Do not copy a 0: set a value above the largest
       upload of your site.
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
     - **large_header_buffers** (N) and **large_header_buffer_size** (SIZE)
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
     - **compression**, with **compressors** (required) and **types**.
       Without **types**, FreeUnit compresses all types.
     - off

Logs and start options
======================

.. list-table::
   :header-rows: 1

   * - nginx
     - FreeUnit

   * - **access_log /path/to/access.log;**
     - The top-level **access_log** option, one for the whole configuration:
       a path, or an object with **path**, **format** and **if**.

   * - **error_log**
     - The **--log FILE** option of **unitd**.

   * - **worker_processes**
     - No equal.  Leave **settings.listen_threads** unset.  See
       :ref:`howto-drupal-settings`.

FastCGI parameters
==================

FreeUnit does not use FastCGI.  The PHP module sets these variables in
**$_SERVER** when the request has a value for them:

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

Check the other **fastcgi_param** lines of your nginx file and of the
**fastcgi_params** files that it includes:

- For a fixed value, add the name to **environment**.  The value is then in
  **getenv()**, not in **$_SERVER**.  Change the code if it reads
  **$_SERVER**.
- For any other line, make sure that your code works without the value.

.. _howto-migrate-nginx-fpm-check:

****************
Check the result
****************

FreeUnit has no command that checks a configuration file offline.  Upload the
new configuration to a throwaway **unitd** before you use it.  In the Debian
packages from 1.36.0, the binary is **/usr/sbin/freeunitd**.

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

From 1.37.4, you can instead start **unitd** with **--config FILE**.  It exits
with status 1 when the file cannot be read, is not valid, or cannot be applied,
and the log has the reason.

The answer to the upload is one of these:

- **200**: FreeUnit applied the configuration.  It opened the listeners and
  started the application.

- **400** with **"error": "Invalid configuration."**: a schema error.
  **location.path** is a JSON pointer to the option, or to the object that
  holds it:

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

For the check:

- Use a build with the PHP module and the features that the configuration
  needs.  For example, a build without TLS refuses the **tls** option as
  unknown.
- Change the listener ports to free ports.  A port in use gives 500.
- Run it where the document root exists.  A missing one gives 500.
- Keep the control socket path short, such as **c.sock** above.  A long path
  can fail with **bind(...) failed (22: Invalid argument)** in the log.

.. _howto-migrate-nginx-fpm-not-converted:

*************************
What this page leaves out
*************************

Do each of these by hand, or keep the function in another component in front of
FreeUnit.

From the nginx file:

- **rewrite** with regular expression captures, **if**, **map**, **set**
- **auth_basic**
- **limit_req**, **limit_conn**
- **error_page**
- **internal** and **X-Accel-Redirect**
- **fastcgi_cache**, **proxy_cache**
- **fastcgi_buffers** and other buffer settings
- **fastcgi_intercept_errors**
- **include** files: open each one and map its content
- **http2**, **http3**
- **sendfile**, **open_file_cache**
- **log_format**, **log_not_found**, and **access_log off** in one
  **location**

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
