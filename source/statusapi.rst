 .. meta::
   :og:description: Query global and per-application usage statistics
                    from FreeUnit.

.. include:: include/replace.rst

.. _configuration-stats:

****************
Status API
****************

Unit collects information about the loaded language modules, as well as
instance- and app-wide metrics, and makes them available via the **GET**-only
**/status** section of the :ref:`control API <configuration-api>`.
The same numbers are available
:ref:`in the Prometheus format <status-metrics>`,
and a :ref:`separate read-only socket <status-socket>`
can serve both without giving access to the configuration.

The **/status** section has the following options:

.. list-table::
    :header-rows: 1

    * - Option
      - Description

    * - **modules**
      - Object;
        lists currently loaded language modules.

    * - **connections**
      - Object;
        lists per-instance connection statistics.

    * - **requests**
      - Object;
        lists per-instance request statistics.

    * - **access_log**
      - Object;
        lists access log statistics.
        Present only if an
        :ref:`access log <configuration-access-log>` is configured.

        *(since 1.37.1)*

    * - **telemetry**
      - Object;
        lists span export statistics for the configured
        OpenTelemetry exporter.
        Present only if Unit was built with OpenTelemetry support,
        the **/config/settings/telemetry**
        :ref:`option <configuration-stngs>` is set,
        and the exporter was initialised successfully
        (an initialisation error is reported in the log).

        *(since 1.36.1)*

    * - **applications**
      - Object;
        each option item lists per-app process and request statistics.

Example:

.. code-block:: json

   {
       "modules": {
           "python": [
               {
                   "version": "3.12.3",
                   "lib": "/opt/unit/modules/python.unit.so"
               },
               {
                   "version": "3.8",
                   "lib": "/opt/unit/modules/python-3.8.unit.so"
               }
           ],

           "php": {
              "version": "8.3.4",
              "lib": "/opt/unit/modules/php.unit.so"
           }
       },

       "connections": {
           "accepted": 1067,
           "active": 13,
           "idle": 4,
           "closed": 1050
       },

       "requests": {
           "total": 1307
       },

       "access_log": {
           "lost": 0,
           "path": "/var/log/unit/access.log"
       },

       "telemetry": {
           "spans": {
               "exported": 1200,
               "failed": 0
           }
       },

       "applications": {
           "wp": {
               "processes": {
                   "running": 14,
                   "starting": 0,
                   "unaccounted": 0,
                   "idle": 4,
                   "detached": 0
               },

               "requests": {
                   "active": 10
               }
           }
       }
   }

The **modules** object has one member for each loaded language.
The member name is the language name, such as **python** or **php**.
The member value is an object with the options below.
If several versions of a module are loaded,
the value is an array of these objects, one for each version:

.. list-table::
    :header-rows: 1

    * - Option
      - Description

    * - **version**
      - String;
        language module version.

    * - **lib**
      - String;
        path to the language module file.

The **connections** object offers the following Unit instance metrics:

.. list-table::
    :header-rows: 1

    * - Option
      - Description

    * - **accepted**
      - Integer;
        total accepted connections during the instance's lifetime.

    * - **active**
      - Integer;
        current active connections for the instance.

    * - **idle**
      - Integer;
        current idle connections for the instance.

    * - **closed**
      - Integer;
        total closed connections during the instance's lifetime.

Example:

.. code-block:: json

   "connections": {
       "accepted": 1067,
       "active": 13,
       "idle": 4,
       "closed": 1050
   }

.. note::

   For details of instance connection management,
   refer to
   :ref:`configuration-stngs`.

The **requests** object currently exposes a single instance-wide metric:

.. list-table::
    :header-rows: 1

    * - Option
      - Description

    * - **total**
      - Integer;
        total non-API requests during the instance's lifetime.

Example:

.. code-block:: json

   "requests": {
       "total": 1307
   }

The **access_log** object reports
the state of the :ref:`access log <configuration-access-log>`:

.. list-table::
    :header-rows: 1

    * - Option
      - Description

    * - **lost**
      - Integer;
        total access log records
        that Unit couldn't build or write,
        for example, because the disk was full.
        The count restarts from zero
        when Unit restarts,
        the log path changes,
        or the access log is configured again
        after it was removed and its last requests ended.

    * - **path**
      - String;
        path to the access log file.
        Bytes that aren't valid UTF-8
        are shown as U+FFFD.

After a loss,
Unit writes a **#freeunit: lost N record(s)** line to the access log
before the next record it can write.

Example:

.. code-block:: json

   "access_log": {
       "lost": 0,
       "path": "/var/log/unit/access.log"
   }

The **telemetry** object reports the health of the OpenTelemetry span
exporter.
It is omitted entirely
unless Unit was built with OpenTelemetry support,
the **/config/settings/telemetry**
:ref:`option <configuration-stngs>` is set,
and the exporter was initialised successfully;
its absence is how you tell telemetry is off
rather than idle.
An exporter that could not be built -- an unusable endpoint or protocol --
leaves the object absent despite the option being set,
and reports the reason in the log.
Its single **spans** member exposes two counters:

.. list-table::
    :header-rows: 1

    * - Option
      - Description

    * - **exported**
      - Integer;
        spans the collector accepted.

    * - **failed**
      - Integer;
        spans whose export to the collector failed.

Both counters are cumulative
since the exporter was last built,
so changing any **telemetry** setting resets them to zero;
re-applying an identical configuration does not.
They count spans rather than export batches,
and count only spans an export was attempted for:
a span the **sampling_ratio** dropped
appears in neither.
Neither does a span the exporter discarded before attempting an export,
which is what happens once the export queue fills behind a stalled
collector -- so **failed** staying at zero
does not by itself prove that nothing was lost.

A healthy pipeline shows **exported** rising
while **failed** stays at zero.
A rising **failed** means telemetry is being lost
before it reaches the collector.

Example:

.. code-block:: json

   "telemetry": {
       "spans": {
           "exported": 1200,
           "failed": 0
       }
   }

Each item in **applications** describes an app
currently listed in the **/config/applications**
:ref:`section <configuration-applications>`:

.. list-table::
    :header-rows: 1

    * - Option
      - Description

    * - **processes**
      - Object;
        lists per-app process statistics.

    * - **requests**
      - Object;
        lists per-app request statistics.
        Its only option is **active**, an integer:
        the current active requests of the app.

Example:

.. code-block:: json

   "applications": {
       "wp": {
           "processes": {
               "running": 14,
               "starting": 0,
               "unaccounted": 0,
               "idle": 4,
               "detached": 0
           },

           "requests": {
               "active": 10
           }
       }
   }

The **processes** object exposes the following per-app metrics:

.. list-table::
    :header-rows: 1

    * - Option
      - Description

    * - **running**
      - Integer;
        current running app processes,
        including the **idle** and **detached** ones.

    * - **starting**
      - Integer;
        current starting app processes,
        not yet counted in **running**.

    * - **unaccounted**
      - Integer;
        processes of starts that ran into the start timeout.
        Such a process may still be alive,
        but it isn't counted in **running** or **starting**.
        It counts toward the **max** number of :ref:`processes
        <configuration-proc-mgmt-prcs>`
        until it reports or exits.

        *(since 1.37.0)*

    * - **idle**
      - Integer;
        current idle app processes.

    * - **detached**
      - Integer;
        processes that have sent their response
        but still work on the request,
        for example after **fastcgi_finish_request()** in PHP,
        and processes with a request
        that the router gave up on.
        They are included in **running**, but not in **idle**.

        *(since 1.37.0)*

Example:

.. code-block:: json

   "processes": {
       "running": 14,
       "starting": 0,
       "unaccounted": 0,
       "idle": 4,
       "detached": 0
   }

.. note::

   For details of per-app process management,
   refer to
   :ref:`configuration-proc-mgmt`.

.. _status-metrics:

==================
Prometheus metrics
==================

*(since 1.38.0)*

A **GET** request to **/metrics** returns the numbers of **/status**
in the `Prometheus text format
<https://prometheus.io/docs/instrumenting/exposition_formats/>`__,
version 0.0.4:

.. code-block:: console

   # curl --unix-socket :nxt_ph:`/path/to/control.unit.sock <Path to the control socket>` http://localhost/metrics

       # HELP unit_build_info The version of the server.
       # TYPE unit_build_info gauge
       unit_build_info{version="1.38.0"} 1
       ...
       # HELP unit_requests_total Client requests.
       # TYPE unit_requests_total counter
       unit_requests_total 1307
       # HELP unit_application_requests_active Requests of the application in progress.
       # TYPE unit_application_requests_active gauge
       unit_application_requests_active{application="wp"} 10
       ...

A *counter* only grows
and starts from zero again when Unit restarts;
functions such as **rate()** in Prometheus account for that.
A *gauge* goes up and down.

These metrics describe the whole instance:

.. list-table::
    :header-rows: 1

    * - Metric
      - Type
      - Description

    * - **unit_build_info**
      - Gauge
      - Always 1;
        the **version** label holds the version of Unit.

    * - **unit_module_info**
      - Gauge
      - Always 1;
        one line for each loaded language module,
        with the labels **module** and **version**.
        Absent if no modules are loaded.

    * - **unit_connections_accepted_total**
      - Counter
      - Accepted client connections;
        **/status/connections/accepted**.

    * - **unit_connections_closed_total**
      - Counter
      - Closed client connections;
        **/status/connections/closed**.

    * - **unit_connections_active**
      - Gauge
      - Client connections that are not idle;
        **/status/connections/active**.

    * - **unit_connections_idle**
      - Gauge
      - Idle client connections;
        **/status/connections/idle**.

    * - **unit_requests_total**
      - Counter
      - Client requests;
        **/status/requests/total**.

    * - **unit_access_log_lost_records_total**
      - Counter
      - Access log records that were not written;
        **/status/access_log/lost**.
        Absent if there is no access log;
        starts from zero again when the path of the log changes.

    * - **unit_telemetry_spans_exported_total**
      - Counter
      - OpenTelemetry spans that the collector accepted;
        **/status/telemetry/spans/exported**.
        Absent if telemetry is off;
        starts from zero again when the telemetry settings change.

    * - **unit_telemetry_spans_failed_total**
      - Counter
      - OpenTelemetry spans that failed to export;
        **/status/telemetry/spans/failed**.
        Absent and reset in the same cases.

These metrics describe each app.
The **application** label holds the name of the app,
and the numbers are those of **/status/applications/<name>**:

.. list-table::
    :header-rows: 1

    * - Metric
      - Type
      - Description

    * - **unit_application_requests_active**
      - Gauge
      - Requests that are in progress;
        **requests/active**.

    * - **unit_application_processes_running**
      - Gauge
      - Running processes, including the idle and the detached ones;
        **processes/running**.

    * - **unit_application_processes_starting**
      - Gauge
      - Processes that are being started;
        **processes/starting**.

    * - **unit_application_processes_idle**
      - Gauge
      - Idle processes;
        **processes/idle**.

    * - **unit_application_processes_unaccounted**
      - Gauge
      - Processes that did not become ready in time
        and are not known to have exited;
        **processes/unaccounted**.

    * - **unit_application_processes_detached**
      - Gauge
      - Processes that work on after their response;
        **processes/detached**.

Unit doesn't stop to take a snapshot:
it reads the counters one by one while requests are served,
so under load two related numbers can differ by a few units for a moment.
Reading them doesn't delay requests.

To collect the metrics,
open a :ref:`status socket <status-socket>`
and add it to the Prometheus configuration:

.. code-block:: yaml

   scrape_configs:
     - job_name: unit
       static_configs:
         - targets: ["127.0.0.1:9180"]

Some queries to start with:

.. list-table::
    :header-rows: 1

    * - Query
      - Meaning

    * - **rate(unit_requests_total[5m])**
      - Requests per second.

    * - **unit_application_processes_running - unit_application_processes_idle**
      - Busy processes of each app.

    * - **unit_application_processes_unaccounted > 0**
      - An app hangs while it starts.

    * - **increase(unit_access_log_lost_records_total[1h]) > 0**
      - The access log is incomplete.

.. _status-socket:

=============
Status socket
=============

*(since 1.38.0)*

A process that can use the control API can change the configuration,
and a monitoring agent doesn't need that right.
The **--status** :ref:`startup option <source-startup>`
opens a second socket that can only read the statistics:

.. code-block:: console

   # unitd --status 127.0.0.1:9180

.. code-block:: console

   # unitd --status :nxt_hint:`unix:/path/to/status.unit.sock <Note the unix: prefix>` --status-group :nxt_ph:`monitoring <Group of the monitoring agent>` --status-mode 0660

The socket is off by default.
It answers **GET** requests
to **/status**, its subsections, and **/metrics**;
any other method gets a 405 response,
and any other path gets a 404 one.
Unlike the control API,
it leaves out the file names:
the **lib** option of modules
and the **path** option of the access log.

.. warning::

   The status socket has no authentication and no TLS.
   Anyone who can connect to it can see the names of your apps
   and how busy they are.
   Prefer a UNIX domain socket or a loopback address;
   for any other address, Unit logs a warning at startup.

   A UNIX domain socket is protected by its file permissions,
   0600 by default;
   use **--status-mode**, **--status-user**, and **--status-group**
   to change them.
   Abstract sockets (**unix:@name**) are refused
   because they have no file permissions.

The socket serves up to 16 connections at a time
and closes any connection above that number.
A client has 5 seconds to send its request.
The limit is for all clients together:
on a TCP address, a client that holds all 16 connections
keeps your monitoring out,
so limit who can reach the port.
The control API isn't affected.

In Kubernetes, Prometheus connects to the address of the pod,
so a loopback address isn't enough:

- Use **--status 0.0.0.0:9180**,
  limit access to the port with a **NetworkPolicy**,
  and don't add the port to a **Service** that is open to the outside.

- Point the readiness probe at the port of the app,
  not at the status socket:
  a response from **/status** means that Unit itself runs,
  not that your app can serve requests.

.. note::

   A PHP runtime statistics endpoint is planned for a future release.
   Track progress at https://github.com/freeunitorg/freeunit/issues/43.
