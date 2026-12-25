.. meta::
   :og:description: Run a variety of frameworks and applications, use Unit with
                    Docker, build custom modules, and resolve other issues.

######
How-to
######

This section describes various real-life situations and issues that you may
experience with Unit.

.. toctree::
   :hidden:
   :maxdepth: 1

   docker
   source
   ansible
   integration
   migrate-nginx-fpm
   migration-checklist
   certbot
   Language Modules <modules>
   samples
   security
   tuning
   php-opcache
   walkthrough

- :doc:`docker`: Configure a standalone Unit or a Unit-run app in a Docker
  container.

- :doc:`source`: Build Unit and its language modules from source code.

- :doc:`ansible`: Use a third-party Ansible collection to automate Unit
  deployment.

- :doc:`integration`: Front or secure Unit with NGINX.

- :doc:`migrate-nginx-fpm`: Move a PHP or Drupal site from nginx and PHP-FPM
  to FreeUnit.

- :doc:`migration-checklist`: Steps before, during and after a migration to
  FreeUnit, with a rollback.

- :doc:`certbot`: Use EFF's Certbot with Unit to simplify certificate
  manipulation.

- :doc:`modules`: Build new modules or prepare custom packages for
  Unit.

- :doc:`samples`: Reuse sample app configurations for all languages
  supported by Unit.

- :doc:`security`: Recommendations and considerations for hardening Unit.

- :doc:`tuning`: Diagnose Linux resource limits, apply reversible production
  changes, and run reproducible performance benchmarks.

- :doc:`php-opcache`: Run a fixed PHP script from OPcache without opening
  the script file on every request.

- :doc:`walkthrough`: Follow an end-to-end guide to application configuration
  in Unit.


.. _howto-frameworks:

**********
Frameworks
**********

With Unit, you can configure a diverse range of applications based on the
following frameworks:

.. toctree::
   :maxdepth: 1

   bottle
   cakephp
   catalyst
   codeigniter
   django
   djangochannels
   express
   falcon
   fastapi
   flask
   guillotina
   koa
   laravel
   lumen
   pyramid
   quart
   responder
   rails
   sanic
   springboot
   starlette
   symfony
   yii
   zope

************
Applications
************

You can also make use of detailed setup instructions for popular web apps such
as:

.. toctree::
   :maxdepth: 1

   apollo
   bugzilla
   datasette
   dokuwiki
   drupal
   grafana
   jira
   joomla
   mailman
   matomo
   mediawiki
   mercurial
   modx
   moin
   nextcloud
   opengrok
   phpbb
   phpmyadmin
   plone
   redmine
   reviewboard
   roundcube
   trac
   wordpress

If you are interested in a specific use case not yet listed here, please `post
a feature request <https://github.com/nginx/unit-docs/issues>`_ on GitHub.
