.. meta::
   :og:description: Steps before, during and after a move to FreeUnit, from
                    nginx and PHP-FPM or from NGINX Unit, with a rollback.

.. _howto-migration-checklist:

###################
Migration checklist
###################

Use this checklist for both migrations:

- From nginx and PHP-FPM.  Map the configuration with
  :doc:`migrate-nginx-fpm`.
- From NGINX Unit.  Read :ref:`migration-behaviour-changes` and the
  :doc:`../migration` page.

The commands use the control socket of FreeUnit.  Its path depends on how
you installed FreeUnit.  The Debian packages from 1.36.0 name it
**control.freeunit.sock**.  The Docker images use
**/var/run/control.unit.sock**.  In the commands, replace
**/path/to/control.unit.sock** with your path.

The commands that start with **#** must run as root or with superuser
privileges.

******
Before
******

#. Save the configuration that runs now.

   - On NGINX Unit or FreeUnit, save the output of **GET /config**:

     .. code-block:: console

        # curl --unix-socket :nxt_ph:`/path/to/control.unit.sock <Path to the control socket in your installation>` \
               http://localhost/config > config-saved.json

   - On nginx and PHP-FPM, copy the nginx files, every file they
     **include**, the PHP-FPM pool files and **php.ini**.

#. Write down the values that you must carry over.  Read them from your own
   files, not from memory:

   - body size: **client_max_body_size**
   - timeouts: **client_header_timeout**, **client_body_timeout**,
     **send_timeout**, **keepalive_timeout**, **fastcgi_read_timeout**,
     **request_terminate_timeout**
   - processes: **pm**, **pm.max_children**, **pm.min_spare_servers**,
     **pm.process_idle_timeout**, **pm.max_requests**
   - PHP values: **php_admin_value**, **php_value**, **php_admin_flag**,
     **env[...]**

   The :ref:`mapping reference <howto-migrate-nginx-fpm-mapping>` names the
   FreeUnit option for each of them.

#. If you upgrade from NGINX Unit or from an older FreeUnit, check the stored
   configuration with the new version first.  The stored configuration is
   the **conf.json** file in the state directory.  If the new version
   refuses it, **unitd** logs **the previous configuration is invalid** and
   starts with no configuration.  Upload **config-saved.json** to a
   throwaway FreeUnit of the new version, as in
   :ref:`howto-migrate-nginx-fpm-check`.  Correct each error that it
   reports.

#. Check the new configuration in a throwaway FreeUnit.  See
   :ref:`howto-migrate-nginx-fpm-check`.  A 200 answer means that FreeUnit
   applied the configuration.  A 400 answer names the option in
   **location.path**.

#. For Drupal, uninstall **automated_cron** or set its interval to 0.  Run
   cron outside the request.  See :ref:`howto-drupal-automated-cron`.

#. Put the opcache settings that PHP reads only at start-up in the
   **php.ini** file that the **file** option names.  See
   :ref:`howto-drupal-settings`.

******
During
******

#. We recommend that you start FreeUnit on a second port first, for
   example **\*:8080**.  Keep nginx and PHP-FPM installed, and keep their
   files, until you finish the steps in `After`_.

#. Upload the configuration:

   .. code-block:: console

      # curl -X PUT --data-binary @config.json \
             --unix-socket :nxt_ph:`/path/to/control.unit.sock <Path to the control socket in your installation>` \
             http://localhost/config

   If FreeUnit refuses the upload, the configuration that runs stays as it
   was.  Read **detail** and **location.path** in the answer, correct the
   file, and upload it again.

#. Request the URLs that the deny list must block.  Each one must return
   404:

   .. code-block:: console

      $ curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/sites/default/settings.php
      $ curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/.git/config
      $ curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/core/composer.JSON

   A 404 proves nothing when the file does not exist.  Check that each file
   exists in the document root before you test it.  Create a test file if
   necessary, and remove it after the test.  **/core/composer.JSON** returns
   404 only with the case-insensitive rules of
   :ref:`the recipe <howto-migrate-nginx-fpm-recipe>`.

#. Request the URLs that must work: the front page, a page with a path such
   as **/node/1**, **/index.php/node/1**, a static file, and
   **/update.php** if you use it.  Submit a form, and upload a file close to
   **max_body_size**.

#. When the results are correct, we recommend this order: stop nginx,
   change the listener to the production port, and upload the configuration
   again.

*****
After
*****

#. Read the log.  It is the file that the **--log** option of **unitd**
   names.  Look at it after each upload.  For an access log, set the
   **access_log** option in the configuration.

#. Check the status of the applications:

   .. code-block:: console

      # curl --unix-socket :nxt_ph:`/path/to/control.unit.sock <Path to the control socket in your installation>` \
             http://localhost/status

   See :doc:`../statusapi`.

#. If **opcache.validate_timestamps** is 0, restart the application after
   each deploy:

   .. code-block:: console

      # curl -X GET --unix-socket :nxt_ph:`/path/to/control.unit.sock <Path to the control socket in your installation>` \
             http://localhost/control/applications/drupal/restart

   Replace **drupal** with the name of your application.

#. Keep **config-saved.json** and your old nginx and PHP-FPM files until the
   site has run without problems for some time.

********
Rollback
********

To go back to the previous FreeUnit configuration, upload the saved file:

.. code-block:: console

   # curl -X PUT --data-binary @config-saved.json \
          --unix-socket :nxt_ph:`/path/to/control.unit.sock <Path to the control socket in your installation>` \
          http://localhost/config

To go back to nginx and PHP-FPM, we recommend these steps:

#. Stop FreeUnit.
#. Start PHP-FPM and nginx with the files that you kept.
#. Request the URLs from `During`_ again.

To go back to an earlier FreeUnit or NGINX Unit package or image, see
:ref:`migration-roll-back`.

.. seealso::

   - :doc:`migrate-nginx-fpm`
   - :doc:`../migration`
