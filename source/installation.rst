.. meta::
   :og:description: Download official packages,
                    use third-party repositories,
                    or configure a custom build from source.

.. include:: include/replace.rst

############
Installation
############

.. warning::
   **FreeUnit has no APT or YUM package repository yet.**
   FreeUnit releases have **.deb** packages for
   :ref:`Debian 13 (trixie) <installation-debian-13>` on amd64
   as release assets.
   Other install paths are Docker images, source builds,
   and pre-built ``unitctl`` binaries from GitHub Releases.
   The ``packages.nginx.org/unit/*`` repositories described below
   belong to the archived NGINX Unit project and will not receive further
   updates — use them only to migrate off.
   See the :doc:`migration` guide for the current install paths
   and for maintainer instructions on rebasing community packages.

You can install FreeUnit in four alternative ways:

- Install our official :ref:`binary packages <installation-precomp-pkgs>`.
  FreeUnit publishes **.deb** packages
  for :ref:`Debian 13 (trixie) <installation-debian-13>` on amd64.
  On other systems, see the :doc:`migration guide <migration>`
  for the :ref:`Docker <migration-docker>` and :ref:`Source <migration-source>`
  install paths.

- If your preferred OS or language version
  is missing from the official package list,
  try :ref:`third-party repositories <installation-community-repos>`.
  Be warned, though: we don't maintain them.
  Packagers updating those recipes should follow the
  :ref:`maintainer guide <migration-community-repos>`.

- Run our :ref:`Docker official images <migration-docker>`,
  prepackaged with varied language combinations.

- To fine-tune FreeUnit to your goals,
  download the :ref:`sources <source>`,
  install the :ref:`toolchain <source-prereq-build>`,
  and :ref:`build <source-config-src>` a custom binary from scratch;
  just make sure you know what you're doing.

.. note::
   The commands in this document starting with a hash (#) must be run as root or
   with superuser privileges.


.. _installation-ai-agent:

************************
Install with an AI agent
************************

An AI agent that has a shell on the server machine
can set up a new local installation
and check it with a PHP demo on port 8300.
It chooses Docker, packages or a source build,
tells you which one, and lets you choose another.
Give it this prompt:

.. code-block:: none

   Install FreeUnit on this machine and check it with a PHP demo.
   Follow https://freeunit.org/install.md
   Stop if Unit or FreeUnit is already installed, and ask me before you
   install packages, use root or open a port.

The `instructions <https://freeunit.org/install.md>`__ cover Docker, packages
and a build from source, and end with a check that the server answers.


.. _source-prereqs:

*************
Prerequisites
*************

Unit compiles and runs on various Unix-like operating systems, including:

- FreeBSD |_| 10 or later
- Linux |_| 2.6 or later
- macOS |_| 10.7 or later
- Solaris |_| 11

It also supports most modern instruction set architectures, such as:

- ARM
- IA-32
- PowerPC
- MIPS
- S390X
- x86-64

App languages and platforms that Unit can run
(including several versions of the same language):

- Go |_| 1.6 or later
- Java |_| 8 or later
- Node.js |_| 8.11 or later
- PHP |_| 5, 7, 8
- Perl |_| 5.12 or later
- Python |_| 2.6, 2.7, 3
- Ruby |_| 2.0 or later
- WebAssembly Components WASI |_| 0.2

Optional dependencies:

- OpenSSL 1.1.1 or later for :ref:`TLS <configuration-ssl>` support

- PCRE (8.0 or later) or PCRE2 (10.23 or later)
  for :ref:`regular expression matching
  <configuration-routes-matching-patterns-regex>`

- The
  `njs <https://nginx.org/en/docs/njs/>`__
  scripting language

- Wasmtime for WebAssembly Support


.. _installation-precomp-pkgs:

*****************
Official packages
*****************

.. warning::
   **FreeUnit has no RPM or DEB package repository yet.**
   FreeUnit publishes **.deb** packages for
   :ref:`Debian 13 (trixie) <installation-debian-13>` as release assets.
   The other repositories, keys, and package names documented in this section
   (``packages.nginx.org/unit/*``, ``nginx-keyring.gpg``, ``unit``,
   ``unit-php``, …) refer to the **archived NGINX Unit** project and
   are kept here for reference only.
   On other systems, install via :ref:`Docker <migration-docker>` or a
   :ref:`source build <migration-source>`.

Historically, official precompiled Unit binary packages
have been available for:

- Amazon |_| Linux :ref:`AMI <installation-amazon-ami>`,
  Amazon |_| Linux |_| :ref:`2 <installation-amazon-20lts>`,
  Amazon |_| Linux |_| :ref:`2023 <installation-amazon-2023>`

- Debian |_| :ref:`11 <installation-debian-11>`,
  :ref:`12 <installation-debian-12>`

- Fedora |_| :ref:`41 <installation-fedora-41>`

- RHEL |_| :ref:`8 <installation-rhel-8x>`,
  :ref:`9 <installation-rhel-9x>`

- Ubuntu |_| :ref:`16.04 <installation-ubuntu-1604>`,
  :ref:`18.04 <installation-ubuntu-1804>`,
  :ref:`20.04 <installation-ubuntu-2004>`,
  :ref:`22.04 <installation-ubuntu-2204>`,
  :ref:`24.04 <installation-ubuntu-2404>`

The packages include core executables,
developer files,
and support for individual languages.
We also maintain a Homebrew :ref:`tap <installation-macos-homebrew>` for
macOS users and a :ref:`module <installation-nodejs-package>` for Node.js
at the `npm <https://www.npmjs.com/package/unit-http>`_ registry.

.. note::

   For details of packaging custom modules
   that install alongside the official Unit,
   see :ref:`here <modules-pkg>`.

.. nxt_details:: Repo installation script
   :hash: repo-install

   .. warning::

      This script targets the archived NGINX Unit repositories
      (``packages.nginx.org/unit/*``) and is **not** compatible with FreeUnit.
      Use the manual steps below for each distribution,
      or install via :ref:`Docker <installation-docker>` /
      :ref:`source build <source>`.

   The original script is archived at
   `github.com/nginx/unit/tree/master/tools
   <https://github.com/nginx/unit/tree/master/tools>`__ for reference only.


.. _installation-precomp-amazon:

============
Amazon Linux
============

.. tabs::
   :prefix: amazon

   .. tab:: 2023

      Supported architecture: x86-64.

      #. To configure Unit's repository,
         create the following file named
         **/etc/yum.repos.d/unit.repo**:

         .. code-block:: ini

            [unit]
            name=unit repo
            baseurl=https://packages.nginx.org/unit/amzn/2023/$basearch/
            gpgkey=https://unit.nginx.org/keys/nginx-keyring.gpg
            gpgcheck=1
            enabled=1

      #. Install the core package
         and other packages you need:

         .. code-block:: console

            # yum install unit

         .. code-block:: console

            # yum install :nxt_hint:`unit-devel <Required to install the Node.js module>` unit-jsc17 unit-perl  \
                  unit-php unit-python39 unit-python311 unit-wasm

         .. code-block:: console

            # systemctl restart unit  # Necessary for Unit to pick up any changes in language module setup

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <sec-socket>`
           - **/var/run/unit/control.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**


   .. tab:: 2.0 LTS

      Supported architecture: x86-64.

      #. To configure Unit's repository,
         create the following file named
         **/etc/yum.repos.d/unit.repo**:

         .. code-block:: ini

            [unit]
            name=unit repo
            baseurl=https://packages.nginx.org/unit/amzn2/$releasever/$basearch/
            gpgkey=https://unit.nginx.org/keys/nginx-keyring.gpg
            gpgcheck=1
            enabled=1

      #. Install the core package
         and other packages you need:

         .. code-block:: console

            # yum install unit

         .. code-block:: console

            # yum install :nxt_hint:`unit-devel <Required to install the Node.js module>` unit-jsc8 unit-perl  \
                  unit-php unit-python27 unit-python37 unit-wasm

         .. code-block:: console

            # systemctl restart unit  # Necessary for Unit to pick up any changes in language module setup

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <sec-socket>`
           - **/var/run/unit/control.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**


   .. tab:: AMI

      .. warning::

         Unit's 1.22+ packages aren't built for Amazon Linux AMI.
         This distribution is obsolete;
         please update.

      Supported architecture: x86-64.

      #. To configure Unit's repository,
         create the following file named
         **/etc/yum.repos.d/unit.repo**:

         .. code-block:: ini

            [unit]
            name=unit repo
            baseurl=https://packages.nginx.org/unit/amzn/$releasever/$basearch/
            gpgkey=https://unit.nginx.org/keys/nginx-keyring.gpg
            gpgcheck=1
            enabled=1

      #. Install the core package
         and other packages you need:

         .. code-block:: console

            # yum install unit

         .. code-block:: console

            # yum install :nxt_hint:`unit-devel <Required to install the Node.js module>` unit-jsc8 unit-perl unit-php  \
                  unit-python27 unit-python34 unit-python35 unit-python36

         .. code-block:: console

            # systemctl restart unit  # Necessary for Unit to pick up any changes in language module setup

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <sec-socket>`
           - **/var/run/unit/control.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**


.. _installation-precomp-deb:

======
Debian
======

.. tabs::
   :prefix: debian

   .. tab:: 13

      Supported architecture: x86-64.

      FreeUnit has no apt repository yet.
      The **.deb** packages for Debian 13 (trixie) are assets of a
      `FreeUnit release <https://github.com/freeunitorg/freeunit/releases>`__
      on GitHub.
      Install the **freeunit** package and one language module.
      The PHP embed SAPI allows only one PHP version in one Unit instance.

      #. Install the tools that download and check the packages:

         .. code-block:: console

            # apt-get update

         .. code-block:: console

            # apt-get install -y --no-install-recommends ca-certificates curl

      #. To install the PHP 8.3 or 8.5 module,
         enable the deb.sury.org repository.
         These modules depend on **libphpX.Y-embed** from that repository.
         Skip this step for the PHP 8.4 and Python 3.13 modules:
         Debian 13 has what they need.

         .. code-block:: console

            # curl -fsSL https://packages.sury.org/php/apt.gpg  \
                   -o /usr/share/keyrings/sury-php.gpg

         Create the following file named
         **/etc/apt/sources.list.d/sury-php.sources**:

         .. code-block:: none

            Types: deb
            URIs: https://packages.sury.org/php/
            Suites: trixie
            Components: main
            Signed-By: /usr/share/keyrings/sury-php.gpg

         .. code-block:: console

            # apt-get update

      #. Download the packages and the **SHA256SUMS** file,
         check the packages, and install them:

         .. subs-code-block:: console

            $ DEB=|version|-1~trixie    # Version as it appears in the SHA256SUMS file names
            $ ASSET=|version|-1.trixie  # The same version in the asset URLs
            $ MOD=:nxt_ph:`php8.4 <One of: php8.3, php8.4, php8.5, python3.13>`
            $ BASE=https://github.com/freeunitorg/freeunit/releases/download/|version|

         .. code-block:: console

            $ curl -fLO "$BASE/SHA256SUMS"
            $ curl -fL -o "freeunit_${DEB}_amd64.deb" "$BASE/freeunit_${ASSET}_amd64.deb"
            $ curl -fL -o "freeunit-${MOD}_${DEB}_amd64.deb" "$BASE/freeunit-${MOD}_${ASSET}_amd64.deb"

         .. code-block:: console

            $ sha256sum -c --ignore-missing SHA256SUMS

         .. code-block:: console

            $ sudo apt-get install -y "./freeunit_${DEB}_amd64.deb" "./freeunit-${MOD}_${DEB}_amd64.deb"

         GitHub replaces ``~`` with ``.`` in the name of a release asset.
         The **curl** commands save each file under the name
         that **SHA256SUMS** lists.
         :command:`sha256sum -c --ignore-missing` checks only the files
         that you downloaded.
         It fails if a digest does not match.
         **SHA256SUMS** proves integrity only.
         It does not prove who made the files.

      #. Start Unit:

         .. code-block:: console

            # systemctl enable --now freeunit

         .. code-block:: console

            # systemctl status freeunit

      The release also has **-dbg** packages with debug symbols
      and a **freeunit-dev** package.

      Runtime details:

      .. list-table::

         * - Daemon binary and service
           - **/usr/sbin/freeunitd**, **freeunit**

         * - Control :ref:`socket <sec-socket>`
           - **/var/run/control.freeunit.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/freeunit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **freeunit**


   .. tab:: 12

      Supported architectures: arm64, x86-64.

      #. Download and save NGINX's signing key:

         .. code-block:: console

            # curl --output /usr/share/keyrings/nginx-keyring.gpg  \
                  https://unit.nginx.org/keys/nginx-keyring.gpg

         This eliminates the
         "packages cannot be authenticated"
         warnings
         during installation.

      #. To configure Unit's repository,
         create the following file named
         **/etc/apt/sources.list.d/unit.list**:

         .. code-block:: none

            deb [signed-by=/usr/share/keyrings/nginx-keyring.gpg] https://packages.nginx.org/unit/debian/ bookworm unit
            deb-src [signed-by=/usr/share/keyrings/nginx-keyring.gpg] https://packages.nginx.org/unit/debian/ bookworm unit

      #. Install the core package
         and other packages you need:

         .. code-block:: console

            # apt update

         .. code-block:: console

            # apt install unit

         .. code-block:: console

            # apt install :nxt_hint:`unit-dev <Required to install the Node.js module>` unit-jsc17 unit-perl  \
                  unit-php unit-python3.11 unit-ruby unit-wasm

         .. code-block:: console

            # systemctl restart unit  # Necessary for Unit to pick up any changes in language module setup


      Runtime details:

      .. list-table::

         * - Control :ref:`socket <sec-socket>`
           - **/var/run/control.unit.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**


   .. tab:: 11

      Supported architectures: arm64, x86-64.

      #. Download and save NGINX's signing key:

         .. code-block:: console

            # curl --output /usr/share/keyrings/nginx-keyring.gpg  \
                  https://unit.nginx.org/keys/nginx-keyring.gpg

         This eliminates the
         "packages cannot be authenticated"
         warnings
         during installation.

      #. To configure Unit's repository,
         create the following file named
         **/etc/apt/sources.list.d/unit.list**:

         .. code-block:: none

            deb [signed-by=/usr/share/keyrings/nginx-keyring.gpg] https://packages.nginx.org/unit/debian/ bullseye unit
            deb-src [signed-by=/usr/share/keyrings/nginx-keyring.gpg] https://packages.nginx.org/unit/debian/ bullseye unit

      #. Install the core package
         and other packages you need:

         .. code-block:: console

            # apt update

         .. code-block:: console

            # apt install unit

         .. code-block:: console

            # apt install :nxt_hint:`unit-dev <Required to install the Node.js module>` unit-jsc11 unit-perl  \
                  unit-php unit-python2.7 unit-python3.9 unit-ruby unit-wasm

         .. code-block:: console

            # systemctl restart unit  # Necessary for Unit to pick up any changes in language module setup


      Runtime details:

      .. list-table::

         * - Control :ref:`socket <sec-socket>`
           - **/var/run/control.unit.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**


.. _installation-precomp-fedora:

======
Fedora
======

.. tabs::
   :prefix: fedora

   .. tab:: 41

      Supported architecture: x86-64.

      #. To configure Unit's repository,
         create the following file named
         **/etc/yum.repos.d/unit.repo**:

         .. code-block:: ini

            [unit]
            name=unit repo
            baseurl=https://packages.nginx.org/unit/fedora/$releasever/$basearch/
            gpgkey=https://unit.nginx.org/keys/nginx-keyring.gpg
            gpgcheck=1
            enabled=1

      #. Install the core package
         and other packages you need:

         .. code-block:: console

            # dnf install unit
            # dnf install :nxt_hint:`unit-devel <Required to install the Node.js module>` unit-jsc17 unit-perl  \
                  unit-php unit-python312 unit-ruby
            # systemctl restart unit  # Necessary for Unit to pick up any changes in language module setup

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <sec-socket>`
           - **/var/run/unit/control.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**


.. _installation-precomp-centos:
.. _installation-precomp-rhel:

====================
RHEL and derivatives
====================

.. tabs::
   :prefix: rhel

   .. tab:: 9.x

      Supported architecture: x86-64.

      #. To configure Unit's repository,
         create the following file named
         **/etc/yum.repos.d/unit.repo**:

         .. code-block:: ini

            [unit]
            name=unit repo
            baseurl=https://packages.nginx.org/unit/rhel/$releasever/$basearch/
            gpgkey=https://unit.nginx.org/keys/nginx-keyring.gpg
            gpgcheck=1
            enabled=1

      #. Install the core package
         and other packages you need:

         .. code-block:: console

            # yum install unit

         .. code-block:: console

            # yum install :nxt_hint:`unit-devel <Required to install the Node.js module and build Go apps>` unit-go unit-jsc8 unit-jsc11  \
                  unit-perl unit-php unit-python39 unit-wasm

         .. code-block:: console

            # systemctl restart unit  # Necessary for Unit to pick up any changes in language module setup

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <sec-socket>`
           - **/var/run/unit/control.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**


   .. tab:: 8.x

      Supported architecture: x86-64.

      #. To configure Unit's repository,
         create the following file named
         **/etc/yum.repos.d/unit.repo**:

         .. code-block:: ini

            [unit]
            name=unit repo
            baseurl=https://packages.nginx.org/unit/rhel/$releasever/$basearch/
            gpgkey=https://unit.nginx.org/keys/nginx-keyring.gpg
            gpgcheck=1
            enabled=1

      #. Install the core package
         and other packages you need:

         .. code-block:: console

            # yum install unit

         .. code-block:: console

            # yum install :nxt_hint:`unit-devel <Required to install the Node.js module>` unit-jsc8 unit-jsc11  \
                  unit-perl unit-php unit-python27 unit-python36 unit-python38 unit-python39 unit-wasm

         .. code-block:: console

            # systemctl restart unit  # Necessary for Unit to pick up any changes in language module setup

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <sec-socket>`
           - **/var/run/unit/control.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**

.. note::

   Use these steps
   for binary-compatible distributions:
   AlmaLinux,
   CentOS,
   Oracle Linux,
   or Rocky Linux.


.. _installation-precomp-ubuntu:

======
Ubuntu
======

.. tabs::
   :prefix: ubuntu

   .. tab:: 24.04

      Supported architectures: arm64, x86-64.

      #. Download and save NGINX's signing key:

         .. code-block:: console

            # curl --output /usr/share/keyrings/nginx-keyring.gpg  \
                  https://unit.nginx.org/keys/nginx-keyring.gpg

         This eliminates the
         "packages cannot be authenticated"
         warnings
         during installation.

      #. To configure Unit's repository,
         create the following file named
         **/etc/apt/sources.list.d/unit.list**:

         .. code-block:: none

            deb [signed-by=/usr/share/keyrings/nginx-keyring.gpg] https://packages.nginx.org/unit/ubuntu/ noble unit
            deb-src [signed-by=/usr/share/keyrings/nginx-keyring.gpg] https://packages.nginx.org/unit/ubuntu/ noble unit

      #. Install the core package
         and other packages you need:

         .. code-block:: console

            # apt update

         .. code-block:: console

            # apt install unit

         .. code-block:: console

            # apt install :nxt_hint:`unit-dev <Required to install the Node.js module and build Go apps>` unit-go unit-jsc11 unit-jsc17 unit-jsc21 \
                          unit-perl unit-php unit-python3.12 unit-ruby unit-wasm

         .. code-block:: console

            # systemctl restart unit  # Necessary for Unit to pick up any changes in language module setup

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <sec-socket>`
           - **/var/run/control.unit.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**


   .. tab:: 22.04

      Supported architectures: arm64, x86-64.

      #. Download and save NGINX's signing key:

         .. code-block:: console

            # curl --output /usr/share/keyrings/nginx-keyring.gpg  \
                  https://unit.nginx.org/keys/nginx-keyring.gpg

         This eliminates the
         "packages cannot be authenticated"
         warnings
         during installation.

      #. To configure Unit's repository,
         create the following file named
         **/etc/apt/sources.list.d/unit.list**:

         .. code-block:: none

            deb [signed-by=/usr/share/keyrings/nginx-keyring.gpg] https://packages.nginx.org/unit/ubuntu/ jammy unit
            deb-src [signed-by=/usr/share/keyrings/nginx-keyring.gpg] https://packages.nginx.org/unit/ubuntu/ jammy unit

      #. Install the core package
         and other packages you need:

         .. code-block:: console

            # apt update

         .. code-block:: console

            # apt install unit

         .. code-block:: console

            # apt install :nxt_hint:`unit-dev <Required to install the Node.js module and build Go apps>` unit-go unit-jsc11 unit-jsc16 unit-jsc17 unit-jsc18  \
                          unit-perl unit-php unit-python2.7 unit-python3.10 unit-ruby unit-wasm

         .. code-block:: console

            # systemctl restart unit  # Necessary for Unit to pick up any changes in language module setup

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <sec-socket>`
           - **/var/run/control.unit.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**


   .. tab:: 20.04

      Supported architectures: arm64, x86-64.

      #. Download and save NGINX's signing key:

         .. code-block:: console

            # curl --output /usr/share/keyrings/nginx-keyring.gpg  \
                  https://unit.nginx.org/keys/nginx-keyring.gpg

         This eliminates the
         "packages cannot be authenticated"
         warnings
         during installation.

      #. To configure Unit's repository,
         create the following file named
         **/etc/apt/sources.list.d/unit.list**:

         .. code-block:: none

            deb [signed-by=/usr/share/keyrings/nginx-keyring.gpg] https://packages.nginx.org/unit/ubuntu/ focal unit
            deb-src [signed-by=/usr/share/keyrings/nginx-keyring.gpg] https://packages.nginx.org/unit/ubuntu/ focal unit

      #. Install the core package
         and other packages you need:

         .. code-block:: console

            # apt update

         .. code-block:: console

            # apt install unit

         .. code-block:: console

            # apt install :nxt_hint:`unit-dev <Required to install the Node.js module>` unit-jsc11 unit-perl  \
                  unit-php unit-python2.7 unit-python3.8 unit-ruby unit-wasm

         .. code-block:: console

            # systemctl restart unit  # Necessary for Unit to pick up any changes in language module setup

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <sec-socket>`
           - **/var/run/control.unit.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**


   .. tab:: 18.04

      .. warning::

         Unit's 1.31+ packages aren't built for Ubuntu 18.04.
         This distribution is obsolete;
         please update.

      Supported architectures: arm64, x86-64.

      #. Download and save NGINX's signing key:

         .. code-block:: console

            # curl --output /usr/share/keyrings/nginx-keyring.gpg  \
                  https://unit.nginx.org/keys/nginx-keyring.gpg

         This eliminates the
         "packages cannot be authenticated"
         warnings
         during installation.

      #. To configure Unit's repository,
         create the following file named
         **/etc/apt/sources.list.d/unit.list**:

         .. code-block:: none

            deb [signed-by=/usr/share/keyrings/nginx-keyring.gpg] https://packages.nginx.org/unit/ubuntu/ bionic unit
            deb-src [signed-by=/usr/share/keyrings/nginx-keyring.gpg] https://packages.nginx.org/unit/ubuntu/ bionic unit

      #. Install the core package
         and other packages you need:

         .. code-block:: console

            # apt update

         .. code-block:: console

            # apt install unit

         .. code-block:: console

            # apt install :nxt_hint:`unit-dev <Required to install the Node.js module>` unit-jsc8 unit-jsc11 unit-perl  \
                  unit-php unit-python2.7 unit-python3.6 unit-python3.7 unit-ruby

         .. code-block:: console

            # systemctl restart unit  # Necessary for Unit to pick up any changes in language module setup

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <sec-socket>`
           - **/var/run/control.unit.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**


   .. tab:: 16.04

      .. warning::

         Unit's 1.24+ packages aren't built for Ubuntu 16.04.
         This distribution is obsolete;
         please update.

      Supported architectures: arm64, i386, x86-64.

      #. Download and save NGINX's signing key:

         .. code-block:: console

            # curl --output /usr/share/keyrings/nginx-keyring.gpg  \
                  https://unit.nginx.org/keys/nginx-keyring.gpg

         This eliminates the
         "packages cannot be authenticated"
         warnings
         during installation.

      #. To configure Unit's repository,
         create the following file named
         **/etc/apt/sources.list.d/unit.list**:

         .. code-block:: none

            deb [signed-by=/usr/share/keyrings/nginx-keyring.gpg] https://packages.nginx.org/unit/ubuntu/ xenial unit
            deb-src [signed-by=/usr/share/keyrings/nginx-keyring.gpg] https://packages.nginx.org/unit/ubuntu/ xenial unit

      #. Install the core package
         and other packages you need:

         .. code-block:: console

            # apt update

         .. code-block:: console

            # apt install unit

         .. code-block:: console

            # apt install :nxt_hint:`unit-dev <Required to install the Node.js module>` unit-jsc8 unit-perl unit-php  \
                  unit-python2.7 unit-python3.5 unit-ruby

         .. code-block:: console

            # systemctl restart unit  # Necessary for Unit to pick up any changes in language module setup

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <sec-socket>`
           - **/var/run/control.unit.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**


.. _installation-macos:
.. _homebrew:

=====
macOS
=====
.. tabs::
   :prefix: macos
   :toc:

   .. tab:: Homebrew

      Unit on macOS comes from the official Homebrew tap
      `freeunitorg/homebrew-unit <https://github.com/freeunitorg/homebrew-unit>`_.
      The tap is a separate, community maintained repository.
      It builds the released FreeUnit sources on its own CI,
      version `1.37.3` today, and follows the FreeUnit releases.

      Tap the repository and install Unit:

      .. code-block:: console

         $ brew tap freeunitorg/unit https://github.com/freeunitorg/homebrew-unit
         $ brew install freeunitorg/unit/unit

      This deploys the core unitd binary with njs
      and the released unitctl command-line tool.

      To install the language modules from the tap:

      .. code-block:: console

         $ brew install freeunitorg/unit/unit-java \
                       freeunitorg/unit/unit-perl \
                       freeunitorg/unit/unit-php \
                       freeunitorg/unit/unit-python3 \
                       freeunitorg/unit/unit-ruby \
                       freeunitorg/unit/unit-wasm

      .. note::

         The old ``unit-python`` formula is the Python 2 module.
         Apple removed Python 2 from macOS,
         so that formula cannot build on macOS that Homebrew supports.
         Use ``unit-python3``.

      Restart Unit after a module install:

      .. code-block:: console

         # pkill unitd  # Stop Unit

      .. code-block:: console

         # unitd        # Start Unit to pick up any changes in language module setup

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <sec-socket>`
           - **/usr/local/var/run/unit/control.sock** (Intel), **/opt/homebrew/var/run/unit/control.sock** (Apple Silicon)

         * - Log :ref:`file <troubleshooting-log>`
           - **/usr/local/var/log/unit/unit.log** (Intel), **/opt/homebrew/var/log/unit/unit.log** (Apple Silicon)

         * - Non-privileged :ref:`user and group <security-apps>`
           - **nobody**

.. note::

   To run Unit as **root** on macOS:

   .. code-block:: console

      $ export OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES

   .. code-block:: console

      $ sudo --preserve-env=OBJC_DISABLE_INITIALIZE_FORK_SAFETY :nxt_ph:`/path/to/unitd <Unit's executable pathname>` ...


.. _installation-nodejs-package:

=======
Node.js
=======

Unit's npm-hosted Node.js `module <https://www.npmjs.com/package/unit-http>`__
is called :program:`unit-http`.
Install it to run Node.js apps on Unit:

#. First, install the **unit-dev/unit-devel**
   :ref:`package <installation-precomp-pkgs>`; it's needed to build :program:`unit-http`.

#. Next, build and install :program:`unit-http` globally (this requires
   :program:`npm` and :program:`node-gyp`):

    .. warning::

       The versions of :program:`unit-http` and :program:`Unit` must match, and
       the npm registry stops at 1.34.2.  For a newer Unit, skip this command;
       :ref:`configure <howto/source-modules-nodejs>` and
       :ref:`install <source-bld-src-ext>` the module from sources.

    .. code-block:: console

       # npm install -g --allow-scripts=unit-http unit-http

    .. note::

       npm 12 and later build the module only with this option.  npm 6 and
       older need **--unsafe-perm** instead.

    .. warning::

       The :program:`unit-http` module is platform dependent due to optimizations;
       you can't move it across systems with the rest of **node-modules**.
       Global installation avoids such scenarios; just :ref:`relink <configuration-nodejs>`
       the migrated app.

#. It's entirely possible to run :ref:`Node.js apps <configuration-nodejs>`
   on Unit without mentioning **unit-http** in your app sources.
   However, you can explicitly use **unit-http** in your code instead of the
   built-in **http**, but mind that such frameworks as Express may require extra
   :doc:`changes <howto/express>`.

If you update Unit later, build and install the module from sources again.
Don't run :program:`npm update` for it: npm tries to replace your build with
version 1.34.2 from the registry.

.. nxt_details:: Working with multiple Node.js versions
   :hash: multiple-nodejs-versions

   To use Unit with multiple Node.js versions side by side, we recommend
   `Node Version Manager <https://github.com/nvm-sh/nvm>`__:

   .. code-block:: console

      $ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/:nxt_ph:`x.y.z <nvm version>`/install.sh | bash

   Install the versions you need and select the one you want to use with Unit:

   .. code-block:: console

      $ nvm install 18

   .. code-block:: console

      $ nvm install 16

   .. code-block:: console

      $ nvm use 18
            Now using node :nxt_hint:`v18.12.1 <Note the version numbers>` (npm v8.19.2)

   Having selected the specific version, install the :program:`node-gyp` module:

   .. code-block:: console

      $ npm install -g node-gyp

   Next, clone the FreeUnit source to build a :program:`unit-http` module
   for the selected Node.js version:

   .. code-block:: console

      $ git clone https://github.com/freeunitorg/freeunit

   .. code-block:: console

      $ cd freeunit

   .. code-block:: console

      $ pwd
            :nxt_hint:`/home/user/freeunit <Note the path to the source code>`

   .. code-block:: console

      $ ./configure

   .. code-block:: console

      $ ./configure nodejs

            configuring nodejs module
            checking for node ... found
             + node version :nxt_hint:`v18.12.1 <Should be the version selected with nvm>`
            checking for npm ... found
             + npm version :nxt_hint:`8.19.2 <Should be the version selected with npm>`
            checking for node-gyp ... found
             + node-gyp version v9.3.0

   Point to Unit's header files and libraries in the source code directory
   to build the module:

   .. code-block:: console

      $ CPPFLAGS="-I/home/user/freeunit/include/" LDFLAGS="-L/home/user/freeunit/lib/"  \
            make node-install

   .. code-block:: console

      $ npm list -g

            /home/vagrant/.nvm/versions/node/v18.12.1/lib
            ├── corepack@0.14.2
            ├── node-gyp@9.3.0
            ├── npm@8.19.2
            └── unit-http@1.29.0

   That's all;
   use the newly built module to run your
   :ref:`Node.js apps <configuration-nodejs>`
   on Unit as usual.


.. _installation-precomp-startup:

====================
Startup and shutdown
====================

.. tabs::
   :prefix: startup-shutdown
   :toc:

   .. tab:: Amazon, Debian, Fedora, RHEL, Ubuntu

      Enable Unit to launch automatically at system startup:

      .. code-block:: console

         # systemctl enable unit

      Start or restart Unit:

      .. code-block:: console

         # systemctl restart unit

      Stop a running Unit:

      .. code-block:: console

         # systemctl stop unit

      Disable Unit's automatic startup:

      .. code-block:: console

         # systemctl disable unit


   .. tab:: macOS (Homebrew)

      Start Unit as a daemon:

      .. code-block:: console

         # unitd

      Stop all Unit's processes:

      .. code-block:: console

         # pkill unitd

      For startup options, see
      :ref:`below <source-startup>`.

.. note::

   Restarting Unit is necessary
   after installing or uninstalling any language modules
   to pick up the changes.


.. _installation-community-repos:

**********************
Community Repositories
**********************

.. warning::

   These distributions are maintained by their respective communities,
   not the FreeUnit project.
   Use them with caution — they still ship the archived ``unit``/
   ``nginx-unit`` packages and may lag several releases behind.

.. note::
   **For package maintainers:** the steps to rebase these recipes onto
   ``freeunitorg/freeunit`` (rename the package, swap the source URL,
   add ``provides``/``obsoletes`` aliases, refresh checksums) are
   documented in
   :ref:`Community Repository Maintainers <migration-community-repos>`
   in the migration guide.

..
   Legacy anchors are left here so that external links remain valid

.. _installation-alpine-apk:
.. _installation-archlinux-aur:
.. _installation-scls:
.. _installation-freebsd-pkgs-prts:
.. _installation-gnt-prtg:
.. _installation-nix:
.. _installation-remirepo:

.. tabs::
   :prefix: community
   :toc:

   .. tab:: Alpine

      The Alpine Linux
      `packages <https://pkgs.alpinelinux.org/packages?name=freeunit*>`_
      are named **freeunit**, not **unit**.
      Alpine 3.24 and Alpine edge ship FreeUnit 1.37.2
      (checked on 10 November 2026).
      Alpine 3.23 and 3.22 have no **freeunit** package.
      On these releases, :ref:`build from source <source-alpine>`.
      To install FreeUnit's core executables:

      .. code-block:: console

         # apk update

      .. code-block:: console

         # apk upgrade

      .. code-block:: console

         # apk add freeunit

      To install service manager files
      and specific language modules:

      .. code-block:: console

         # apk add freeunit-openrc freeunit-perl freeunit-php85 freeunit-python3 freeunit-ruby

      .. code-block:: console

         # service freeunit restart  # Necessary for Unit to pick up any changes in language module setup

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <source-startup>`
           - **/run/control.unit.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**

         * - Startup and shutdown
           - .. code-block:: console

                # :nxt_hint:`service freeunit enable <Enable Unit to launch automatically at system startup>`

             .. code-block:: console

                # :nxt_hint:`service freeunit restart <Start or restart Unit; one-time action>`

             .. code-block:: console

                # :nxt_hint:`service freeunit stop <Stop a running Unit; one-time action>`

             .. code-block:: console

                # :nxt_hint:`service freeunit disable <Disable Unit's automatic startup>`


   .. tab:: ALT

      To install Unit's core executables
      and specific language modules
      from the Sisyphus
      `packages <https://packages.altlinux.org/en/sisyphus/srpms/unit>`__:

      .. code-block:: console

         # apt-get update

      .. code-block:: console

         # apt-get install unit

      .. code-block:: console

         # apt-get install unit-perl unit-php unit-python3 unit-ruby

      .. code-block:: console

         # service unit restart  # Necessary for Unit to pick up any changes in language module setup

      Versions of these packages
      with the ***-debuginfo** suffix
      contain symbols for
      :ref:`debugging <troubleshooting-core-dumps>`.

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <source-startup>`
           - **/run/unit/control.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **_unit** (mind the **_** prefix)

         * - Startup and shutdown
           - .. code-block:: console

                # :nxt_hint:`service unit enable <Enable Unit to launch automatically at system startup>`

             .. code-block:: console

                # :nxt_hint:`service unit restart <Start or restart Unit; one-time action>`

             .. code-block:: console

                # :nxt_hint:`service unit stop <Stop a running Unit; one-time action>`

             .. code-block:: console

                # :nxt_hint:`service unit disable <Disable Unit's automatic startup>`


   .. tab:: Arch

      To install Unit's core executables and all language modules,
      clone the
      `Arch User Repository (AUR)
      <https://aur.archlinux.org/pkgbase/nginx-unit/>`_:

      .. code-block:: console

         $ git clone https://aur.archlinux.org/nginx-unit.git
         $ cd nginx-unit

      Before proceeding further,
      verify that the **PKGBUILD** and the accompanying files
      aren't malicious or untrustworthy.
      AUR packages are user produced without pre-moderation;
      use them at your own risk.

      Next, build the package:

      .. code-block:: console

         $ makepkg -si

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <source-startup>`
           - **/run/nginx-unit.control.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/nginx-unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **nobody**

         * - Startup and shutdown
           - .. code-block:: console

                # :nxt_hint:`systemctl enable unit <Enable Unit to launch automatically at system startup>`

             .. code-block:: console

                # :nxt_hint:`systemctl restart unit <Start or restart Unit; one-time action>`

             .. code-block:: console

                # :nxt_hint:`systemctl stop unit <Stop a running Unit; one-time action>`

             .. code-block:: console

                # :nxt_hint:`systemctl disable unit <Disable Unit's automatic startup>`


   .. tab:: FreeBSD

        To install
        `FreeUnit
        <https://www.freshports.org/www/freeunit/>`_,
        get the core package and other packages you need:

        .. code-block:: console

           # pkg install -y freeunit

        .. code-block:: console

           # pkg install -y freeunit-php85 freeunit-python312

        .. code-block:: console

           # service unitd restart  # Necessary for Unit to pick up any changes in language module setup

        Runtime details:

        .. list-table::

           * - Rc script
             - **/usr/local/etc/rc.d/unitd**

           * - Control :ref:`socket <source-startup>`
             - **/var/run/unit/control.unit.sock**

           * - Log :ref:`file <troubleshooting-log>`
             - **/var/log/freeunit/freeunit.log**

           * - Non-privileged :ref:`user and group <security-apps>`
             - **www**

           * - Startup and shutdown
             - .. code-block:: console

                  # :nxt_hint:`service unitd enable <Enable FreeUnit to launch automatically at system startup>`

               .. code-block:: console

                  # :nxt_hint:`service unitd restart <Start or restart FreeUnit; one-time action>`

               .. code-block:: console

                  # :nxt_hint:`service unitd stop <Stop a running FreeUnit; one-time action>`

               .. code-block:: console

                  # :nxt_hint:`service unitd disable <Disable FreeUnit's automatic startup>`


   .. tab:: Gentoo

      To install Unit using
      `Portage <https://wiki.gentoo.org/wiki/Handbook:X86/Full/Portage>`_,
      update the repository
      and install the
      `package
      <https://packages.gentoo.org/packages/www-servers/nginx-unit>`__:

      .. code-block:: console

         # emerge --sync

      .. code-block:: console

         # emerge www-servers/nginx-unit

      To install specific language modules and features,
      apply the corresponding
      `USE flags
      <https://packages.gentoo.org/packages/www-servers/nginx-unit>`_.

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <source-startup>`
           - **/run/nginx-unit.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/nginx-unit**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **nobody**

         * - Startup and shutdown
           - .. code-block:: console

                # :nxt_hint:`rc-update add nginx-unit <Enable Unit to launch automatically at system startup>`

             .. code-block:: console

                # :nxt_hint:`rc-service nginx-unit restart <Start or restart Unit; one-time action>`

             .. code-block:: console

                # :nxt_hint:`rc-service nginx-unit stop <Stop a running Unit; one-time action>`

             .. code-block:: console

                # :nxt_hint:`rc-update del nginx-unit <Disable Unit's automatic startup>`


   .. tab:: NetBSD

      To install Unit's core package
      and the other packages you need
      from the
      `NetBSD Packages Collection
      <https://cdn.netbsd.org/pub/pkgsrc/current/pkgsrc/www/unit/index.html>`_:

      .. code-block:: console

         # pkg_add unit

      .. code-block:: console

         # pkg_add :nxt_hint:`libunit <Required to install the Node.js module>`

      .. code-block:: console

         # pkg_add unit-perl  \
                   unit-python2.7  \
                   unit-python3.8 unit-python3.9 unit-python3.10 unit-python3.11 unit-python3.12  \
                   unit-ruby31 unit-ruby32 unit-ruby33

      .. code-block:: console

         # service unit restart  # Necessary for Unit to pick up any changes in language module setup

      To build Unit manually,
      start by updating the package collection:

      .. code-block:: console

         # cd /usr/pkgsrc && cvs update -dP

      Next, browse to the package path
      to build and install the core Unit binaries:

      .. code-block:: console

         # cd /usr/pkgsrc/www/unit/

      .. code-block:: console

         # make build install

      Repeat the steps for the other packages you need:
      `libunit
      <https://cdn.netbsd.org/pub/pkgsrc/current/pkgsrc/devel/libunit/index.html>`__
      (required to install the Node.js
      :ref:`module
      <installation-nodejs-package>`
      and build
      :ref:`Go apps <configuration-go>`),
      `unit-perl
      <https://cdn.netbsd.org/pub/pkgsrc/current/pkgsrc/www/unit-perl/index.html>`__,
      `unit-php
      <https://cdn.netbsd.org/pub/pkgsrc/current/pkgsrc/www/unit-php/index.html>`__,
      `unit-python
      <https://cdn.netbsd.org/pub/pkgsrc/current/pkgsrc/www/unit-python/index.html>`__,
      or
      `unit-ruby
      <https://cdn.netbsd.org/pub/pkgsrc/current/pkgsrc/www/unit-ruby/index.html>`__.

      Note that **unit-php** packages require the PHP package
      to be built with the **php-embed** option.
      To enable the option for **lang/php82**:

      .. code-block:: console

         # echo "PKG_OPTIONS.php82=php-embed" >> /etc/mk.conf

      After that, restart Unit:

      .. code-block:: console

         # service unit restart  # Necessary for Unit to pick up any changes in language module setup

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <source-startup>`
           - **/var/run/unit/control.unit.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**

         * - Startup and shutdown
           - First, add Unit's startup script
             to the **/etc/rc.d/** directory:

             .. code-block:: console

                # cp /usr/pkg/share/examples/rc.d/unit /etc/rc.d/

             After that, you can start and stop Unit as follows:

             .. code-block:: console

                # :nxt_hint:`service unit restart <Start or restart Unit; one-time action>`

             .. code-block:: console

                # :nxt_hint:`service unit stop <Stop a running Unit; one-time action>`

             To enable or disable Unit's automatic startup,
             edit **/etc/rc.conf**:

             .. code-block:: ini

                # Enable service:
                unit=YES

                # Disable service:
                unit=NO


   .. tab:: Nix

      To install Unit's core executables and all language modules
      using the
      `Nix <https://nixos.org>`_
      package manager,
      update the channel,
      check if Unit's available,
      and install the
      `package
      <https://github.com/NixOS/nixpkgs/tree/master/pkgs/servers/http/unit>`__:

      .. code-block:: console

         $ nix-channel --update
         $ nix-env -qa 'unit'
         $ nix-env -i unit

      This installs most embedded language modules
      and such features as SSL or IPv6 support.
      For a full list of optionals,
      see the
      `package definition
      <https://github.com/NixOS/nixpkgs/blob/master/pkgs/servers/http/unit/default.nix>`_;
      for a **.nix** configuration file defining an app,
      see
      `this sample
      <https://github.com/NixOS/nixpkgs/blob/master/nixos/tests/web-servers/unit-php.nix>`_.

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <source-startup>`
           - **/run/unit/control.unit.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **unit**

         * - Startup and shutdown
           - Add **services.unit.enable = true;** to
             **/etc/nixos/configuration.nix**
             and rebuild the system configuration:

             .. code-block:: console

                # nixos-rebuild switch

             After that, use :program:`systemctl`:

             .. code-block:: console

                # :nxt_hint:`systemctl enable unit <Enable Unit to launch automatically at system startup>`

             .. code-block:: console

                # :nxt_hint:`systemctl restart unit <Start or restart Unit; one-time action>`

             .. code-block:: console

                # :nxt_hint:`systemctl stop unit <Stop a running Unit; one-time action>`

             .. code-block:: console

                # :nxt_hint:`systemctl disable unit <Disable Unit's automatic startup>`


   .. tab:: OpenBSD

        To install Unit from
        `OpenBSD packages
        <https://www.openbsd.org/faq/faq15.html>`_,
        get the core package and other packages you need:

        .. code-block:: console

           # pkg_add unit

        .. code-block:: console

           # pkg_add unit-perl

        .. code-block:: console

           # pkg_add unit-php74

        .. code-block:: console

           # pkg_add unit-php80

        .. code-block:: console

           # pkg_add unit-php81

        .. code-block:: console

           # pkg_add unit-php82

        .. code-block:: console

           # pkg_add unit-php83

        .. code-block:: console

           # pkg_add unit-python

        .. code-block:: console

           # pkg_add unit-ruby

        .. code-block:: console

           # rcctl restart unit  # Necessary for Unit to pick up any changes in language module setup

        To install Unit from
        `OpenBSD ports <https://pkgsrc.se/www/unit>`_,
        start by updating your port collection,
        for example:

        .. code-block:: console

           $ cd /usr/

        .. code-block:: console

           $ cvs -d anoncvs@anoncvs.spacehopper.org:/cvs checkout -P ports

        Next, browse to the port path to build and install Unit:

        .. code-block:: console

           $ cd /usr/ports/www/unit/

        .. code-block:: console

           $ make

        .. code-block:: console

           # make install

        This also installs the language modules for Perl, PHP, Python, and Ruby;
        other modules can be built and installed from
        :ref:`source <source>`.
        After that, restart Unit:

        .. code-block:: console

           # rcctl restart unit  # Necessary for Unit to pick up any changes in language module setup

        Runtime details:

        .. list-table::

           * - Control :ref:`socket <source-startup>`
             - **/var/run/unit/control.unit.sock**

           * - Log :ref:`file <troubleshooting-log>`
             - **/var/log/unit/unit.log**

           * - Non-privileged :ref:`user and group <security-apps>`
             - **_unit**

           * - Startup and shutdown

             - .. code-block:: console

                  # :nxt_hint:`rcctl enable unit <Enable Unit to launch automatically at system startup>`

               .. code-block:: console

                  # :nxt_hint:`rcctl restart unit <Start or restart Unit; one-time action>`

               .. code-block:: console

                  # :nxt_hint:`rcctl stop unit <Stop a running Unit; one-time action>`

               .. code-block:: console

                  # :nxt_hint:`rcctl disable unit <Disable Unit's automatic startup>`


   .. tab:: Remi's RPM

      `Remi's RPM repository
      <https://blog.remirepo.net/post/2019/01/14/PHP-with-the-NGINX-unit-application-server>`_,
      which hosts the latest versions of the PHP stack
      for Fedora and RHEL,
      also has the core Unit package and the PHP modules.

      To use Remi's versions of Unit's packages,
      configure the
      `repository <https://blog.remirepo.net/pages/Config-en>`_
      first.
      Remi's PHP language modules are also compatible
      with the core Unit package from
      :ref:`our own
      repository <installation-precomp-pkgs>`.

      Next, install Unit and the PHP modules you want:

      .. code-block:: console

         # yum install --enablerepo=remi unit  \
               php54-unit-php php55-unit-php php56-unit-php  \
               php70-unit-php php71-unit-php php72-unit-php php73-unit-php php74-unit-php  \
               php80-unit-php php81-unit-php php82-unit-php

      .. code-block:: console

         # systemctl restart unit  # Necessary for Unit to pick up any changes in language module setup

      Runtime details:

      .. list-table::

         * - Control :ref:`socket <source-startup>`
           - **/run/unit/control.sock**

         * - Log :ref:`file <troubleshooting-log>`
           - **/var/log/unit/unit.log**

         * - Non-privileged :ref:`user and group <security-apps>`
           - **nobody**

         * - Startup and shutdown
           - .. code-block:: console

                # :nxt_hint:`systemctl enable unit <Enable Unit to launch automatically at system startup>`

             .. code-block:: console

                # :nxt_hint:`systemctl restart unit <Start or restart Unit; one-time action>`

             .. code-block:: console

                # :nxt_hint:`systemctl stop unit <Stop a running Unit; one-time action>`

             .. code-block:: console

                # :nxt_hint:`systemctl disable unit <Disable Unit's automatic startup>`


.. _installation-docker:

*************
Docker Images
*************

FreeUnit images are published to
`GitHub Container Registry <https://github.com/freeunitorg/freeunit/pkgs/container/freeunit>`_
as multi-arch manifests (``amd64`` + ``arm64``).

Tag format: :samp:`{VERSION}-{VARIANT}` (pinned) or :samp:`latest-{VARIANT}` (rolling).

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Variant
     - Description

   * - ``minimal``
     - No language modules. Base for custom images.

   * - ``wasm``
     - WebAssembly Components (WASI 0.2) via Wasmtime.

   * - ``go-1.25`` ``go-1.26`` ``go-1.27``
     - Go (single-version images).

   * - ``java-17`` ``java-21`` ``java-25`` ``java-26`` ``java-27``
     - Java Servlet Container via Eclipse Temurin OpenJDK.
       Runs ``.war``/``.jsp`` applications.
       The ``java-27`` image is based on Ubuntu 26.04.

   * - ``node-22`` ``node-24`` ``node-26``
     - Node.js (single-version images).

   * - ``perl-5.38`` ``perl-5.40`` ``perl-5.42`` ``perl-5.44``
     - Perl (single-version images).

   * - ``php-8.3`` ``php-8.4`` ``php-8.5`` ``php-8.6``
     - PHP (single-version images),
       with the non-thread-safe build (NTS).

   * - ``php-8.6-zts``
     - PHP 8.6 with the thread-safe build (ZTS).

   * - ``python-3.12`` ``python-3.12-slim``
     - Python 3.12, full and slim variants.

   * - ``python-3.13`` ``python-3.13-slim``
     - Python 3.13, full and slim variants.

   * - ``python-3.14`` ``python-3.14-slim``
     - Python 3.14, full and slim variants.

   * - ``python-3.15`` ``python-3.15-slim``
     - Python 3.15, full and slim variants.

   * - ``ruby-3.3`` ``ruby-3.4`` ``ruby-4.0``
     - Ruby (single-version images).

.. note::

   Older images used variant names without the hyphen,
   such as ``php8.4`` or ``jsc21``.
   Their ``latest-`` tags still exist.
   Each release moves an old-style ``latest-`` tag, such as ``latest-php8.4``,
   to the same image as its hyphenated tag, ``latest-php-8.4``,
   while FreeUnit still builds that variant.
   Old-style pinned tags, such as ``1.35.3-php8.4``,
   exist only for releases up to 1.35.5.
   A new variant gets no old-style name.
   Use the hyphenated names.

.. nxt_details:: PHP thread safety: NTS and ZTS images
   :hash: inst-docker-php-zts

   All ``php-*`` images use the non-thread-safe PHP build (NTS),
   which fits FreeUnit's process-per-worker model.
   ``php-8.6-zts`` is the thread-safe build (ZTS);
   pick it only if an extension needs ZTS.
   It is 3 to 10% slower, depending on the PHP version.

   Extensions must match the build:
   an NTS extension won't load in ``php-8.6-zts``, and vice versa.
   An image built ``FROM`` the official ``php:8.6`` image is ZTS.

   To check an image:

   .. code-block:: console

      $ docker run --rm --entrypoint php ghcr.io/freeunitorg/freeunit:latest-php-8.6 -i | grep 'Thread Safety'

            Thread Safety => disabled

To pull and run an image:

.. subs-code-block:: console

   $ docker pull ghcr.io/freeunitorg/freeunit::nxt_ph:`TAG <e.g. latest-php-8.4 or |version|-python-3.13>`

.. subs-code-block:: console

   $ docker run -d ghcr.io/freeunitorg/freeunit::nxt_ph:`TAG <e.g. latest-php-8.4 or |version|-python-3.13>`

.. nxt_details:: Building custom language-version images
   :hash: inst-lang-docker

   Clone the FreeUnit source, then build a specific variant locally:

   .. code-block:: console

      $ git clone https://github.com/freeunitorg/freeunit
      $ cd freeunit
      $ docker build -f pkg/docker/Dockerfile.:nxt_ph:`VARIANT <e.g. python-3.13>` pkg/docker/

   See ``pkg/docker/`` for all available Dockerfiles and the
   `Makefile <https://github.com/freeunitorg/freeunit/blob/master/pkg/docker/Makefile>`__
   for the full build pipeline.
   For other customization scenarios, see the
   :doc:`Docker howto <howto/docker>`.

Runtime details:

.. list-table::

   * - Control :ref:`socket <sec-socket>`
     - **/var/run/control.unit.sock**

   * - Log :ref:`file <troubleshooting-log>`
     - Forwarded to the
       `Docker log collector
       <https://docs.docker.com/config/containers/logging/>`_

   * - Non-privileged :ref:`user and group <security-apps>`
     - **unit**

For full image details, see the
`GHCR package page <https://github.com/freeunitorg/freeunit/pkgs/container/freeunit>`_
and our :doc:`Docker howto <howto/docker>`.


.. _installation-docker-init:

=====================
Initial configuration
=====================

The official images support initial container configuration,
implemented with an **ENTRYPOINT**
`script <https://docs.docker.com/engine/reference/builder/#entrypoint>`_.
First, the script checks the Unit
:ref:`state directory <source-config-src-state>`
in the container
(**/var/lib/unit/**).
If it's empty,
the script processes certain file types
in the container's **/docker-entrypoint.d/** directory:

.. list-table::
   :header-rows: 1

   * - File Type
     - Purpose/Action

   * - **.pem**
     - :ref:`Certificate bundles <configuration-ssl>`,
       uploaded under respective names:
       **cert.pem** to **/certificates/cert**.

   * - **.json**
     - :ref:`Configuration <configuration-mgmt>`, uploaded
       to the **/config** section of Unit's configuration.
       Each file replaces the whole **/config**,
       so use one **.json** file.

   * - **.sh**
     - :nxt_hint:`Shell scripts
       <Use shebang in your scripts to specify a custom shell>`,
       run after the **.pem** and **.json** files are uploaded;
       must be executable.

The script warns about any other file types
in **/docker-entrypoint.d/**.

With several **.json** files,
only the last one stays.
The order is that of the directory, not of the names,
and can change with the file system;
since 1.37.4,
the script prints a warning that names the file that stays.
To change parts of the configuration,
for example from environment variables of the container,
use a **.sh** script.
The scripts run in the order of the directory
while a temporary Unit daemon
listens on **/var/run/control.unit.sock**:

.. code-block:: sh

   #!/bin/sh
   set -e
   if [ -n "$STATIC_ROOT" ]; then
       curl -fsS -X PUT -d "\"$STATIC_ROOT\$uri\"" \
            --unix-socket /var/run/control.unit.sock \
            http://localhost/config/routes/0/action/share
   fi

A **PUT** creates only the last name of its path,
so the parent object must exist in the **.json** file.
A script that fails stops the container.

The temporary daemon starts the applications
as the final one does,
so their startup code,
such as an ASGI **lifespan** startup,
runs twice,
unless **spare** is 0:
then no process starts before the first request.

This mechanism enables
customizing your containers at startup,
reusing configurations,
and automating workflows to reduce manual effort.
To use the feature,
add **COPY** directives for certificate bundles,
configuration fragments,
and shell scripts
to your **Dockerfile** derived from an official image:

.. subs-code-block:: docker

   FROM ghcr.io/freeunitorg/freeunit:|version|-minimal
   COPY ./*.pem  /docker-entrypoint.d/
   COPY ./*.json /docker-entrypoint.d/
   COPY ./*.sh   /docker-entrypoint.d/

.. note::

   Mind that running Unit even once populates its state directory;
   this prevents the script from executing,
   so this script-based initialization must occur
   before you run Unit in your derived container.

This feature comes in handy
if you want to tie Unit
to a certain app configuration for later use.
For ad-hoc initialization,
you can mount a directory with configuration files
to a container at startup:

.. subs-code-block:: console

   $ docker run -d --mount  \
            type=bind,src=:nxt_ph:`/path/to/config/files/ <Use a real path instead>`,dst=/docker-entrypoint.d/  \
            ghcr.io/freeunitorg/freeunit:|version|-minimal


.. _source:

***********
Source Code
***********

FreeUnit's source code lives in the community-maintained fork
at `github.com/freeunitorg/freeunit
<https://github.com/freeunitorg/freeunit>`_.

.. tabs::
   :prefix: get-source

   .. tab:: Git

      .. subs-code-block:: console

         $ git clone https://github.com/freeunitorg/freeunit            # Latest updates to the repository

      .. subs-code-block:: console

         $ # -- or --

      .. subs-code-block:: console

         $ git clone -b |version| https://github.com/freeunitorg/freeunit  # Specific version tag; see https://github.com/freeunitorg/freeunit/tags

      .. subs-code-block:: console

         $ cd freeunit


   .. tab:: Tarball

      .. subs-code-block:: console

         $ curl -LO https://github.com/freeunitorg/freeunit/archive/refs/tags/|version|.tar.gz

      .. subs-code-block:: console

         $ tar xzf |version|.tar.gz

      .. subs-code-block:: console

         $ cd freeunit-|version|

To build Unit and specific language modules from these sources,
refer to the
:doc:`source code howto <howto/source>`;
to package custom modules, see the
:ref:`module howto <modules-pkg>`.

.. _source-alpine:

============
Alpine Linux
============

On Alpine, the PHP embed library is not in the default library path.
:command:`./configure php` fails with ``no PHP embed SAPI found``. The
file :file:`libphp.so` is in :file:`/usr/lib/php85`. Pass that directory
with **--lib-path**. This recipe was tested on Alpine 3.24 x86_64 with
PHP 8.5:

.. code-block:: console

   # apk add build-base openssl-dev pcre2-dev zlib-dev linux-headers php85-dev php85-embed

.. code-block:: console

   $ ./configure --openssl

.. code-block:: console

   $ ./configure php --module=php85 --config=php-config85 --lib-path=/usr/lib/php85

.. code-block:: console

   $ make -j1

On a box with 1 GB of RAM, **make -j1** took about 2.5 minutes and used
about 400 MiB at peak. A parallel build may run out of memory.
