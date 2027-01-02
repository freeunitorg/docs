################
TLS with Certbot
################

To set up :ref:`SSL/TLS access in Unit <configuration-ssl>`, you need
certificate bundles.  Although you can use self-signed certificates, it's
advisable to obtain certificates for your website from a certificate authority
(CA).  For this purpose, you may employ EFF's `Certbot
<https://certbot.eff.org>`__ that issues free certificates signed by `Let's
Encrypt <https://letsencrypt.org>`_, a non-profit CA.

.. note::
   The commands in this document starting with a hash (#) must be run as root or
   with superuser privileges.

***********************
Generating Certificates
***********************

#. Install :ref:`Unit <installation-precomp-pkgs>` on your website's server.

#. Install `Certbot <https://certbot.eff.org/instructions>`__ on the same
   server, choosing :guilabel:`None of the above` in the :guilabel:`Software`
   dropdown list and the server's OS in the :guilabel:`System` dropdown list
   at EFF's website.

   On Alpine Linux, install Certbot from the Alpine packages:

   .. code-block:: console

      # apk add certbot

#. Run the :program:`certbot` utility and follow its instructions to create the
   certificate bundle.  You'll be prompted to enter the domain name of the
   website and `validate domain ownership
   <https://letsencrypt.org/docs/challenge-types/>`_; the latter can be done
   differently.  Perhaps, the easiest approach is to use the `webroot
   <https://eff-certbot.readthedocs.io/en/stable/using.html#webroot>`__ method
   by having Certbot store a certain file locally and then access it by your
   domain name.  First, configure Unit with a route at port 80, and keep it for
   the renewals:

   .. code-block:: json

      {
          "listeners": {
              ":nxt_hint:`*:80 <Certbot attempts to reach the domain name at port 80>`": {
                  "pass": "routes/acme"
              }
          },

          "routes": {
              "acme": [
                  {
                      "match": {
                          "uri": ":nxt_hint:`/.well-known/acme-challenge/* <The URI that Certbot probes to download the file>`"
                      },

                      "action": {
                          "share": ":nxt_ph:`/var/www/www.example.com$uri <Arbitrary directory, preferably the one used for storing static files>`"
                      }
                  }
              ]
          }
      }

   Make sure the **share** directory is accessible for Unit's :ref:`router
   process <security-apps>` user account, usually **unit:unit**.

   Next, run :program:`certbot`, supplying the **share** directory as the
   webroot path:

   .. code-block:: console

      # certbot certonly --webroot -w :nxt_ph:`/var/www/www.example.com/ <Path where the file should be stored>` -d :nxt_ph:`www.example.com <Your domain name>`

   If you can't employ the previous method for some reason, try using DNS
   records to validate your domain:

   .. code-block:: console

      # certbot certonly --manual --preferred-challenges dns -d :nxt_ph:`www.example.com <Your domain name>`

   Certbot will provide instructions on updating the DNS entries to prove
   domain ownership.  Such a certificate doesn't renew automatically; for
   automatic renewal over DNS, see :ref:`howto-certbot-wildcard`.

   Any such :program:`certbot` command stores the resulting **.pem** files
   as follows:

   .. code-block:: none

      :nxt_hint:`/etc/letsencrypt/ <Location can be configured, see Certbot help>`
      └── live/
          └── :nxt_hint:`www.example.com <Your website name>`
              ├── :nxt_hint:`cert.pem <Leaf website certificate>`
              ├── :nxt_hint:`chain.pem <Intermediate CA certificates>`
              ├── :nxt_hint:`fullchain.pem <Concatenation of the two PEMs above>`
              └── :nxt_hint:`privkey.pem <Your private key, must be kept secret>`

   .. note::

      Certbot offers other validation methods (`authenticators
      <https://eff-certbot.readthedocs.io/en/stable/using.html#getting-certificates-and-choosing-plugins>`_)
      as well, but they're omitted here for brevity.

#. Create a certificate bundle fit for Unit and upload it to the
   **certificates** section of Unit's :ref:`control API
   <configuration-api>`:

   .. code-block:: console

      # cat /etc/letsencrypt/live/www.example.com/fullchain.pem  \
            /etc/letsencrypt/live/www.example.com/privkey.pem > :nxt_ph:`bundle1.pem <Arbitrary certificate bundle's filename>`

   .. code-block:: console

      # curl -X PUT --data-binary @:nxt_ph:`bundle1.pem <Certificate bundle's filename>`  \
             --unix-socket :nxt_ph:`/path/to/control.unit.sock <Path to Unit's control socket in your installation>`  \
             http://localhost/certificates/:nxt_ph:`certbot1 <Certificate bundle name in Unit's configuration>`

             {
                 "success": "Certificate chain uploaded."
             }

#. Create or update a :ref:`listener <configuration-listeners>` to use the
   uploaded bundle in Unit:

   .. code-block:: console

      # curl -X PUT --data-binary  \
            '{"pass": "applications/ssl_app", "tls": {"certificate": ":nxt_ph:`certbot1 <Certificate bundle name in Unit's configuration>`"}}'  \
            --unix-socket :nxt_ph:`/path/to/control.unit.sock <Path to Unit's control socket in your installation>`  \
            'http://localhost/config/listeners/:nxt_hint:`*:443 <Listener's name in Unit's configuration>`'

#. Try accessing your website via HTTPS:

   .. code-block:: console

      $ curl https://www.example.com -v

            ...
            * TLSv1.3 (OUT), TLS handshake, Client hello (1):
            * TLSv1.3 (IN), TLS handshake, Server hello (2):
            * TLSv1.3 (IN), TLS Unknown, Certificate Status (22):
            * TLSv1.3 (IN), TLS handshake, Unknown (8):
            * TLSv1.3 (IN), TLS Unknown, Certificate Status (22):
            * TLSv1.3 (IN), TLS handshake, Certificate (11):
            * TLSv1.3 (IN), TLS Unknown, Certificate Status (22):
            * TLSv1.3 (IN), TLS handshake, CERT verify (15):
            * TLSv1.3 (IN), TLS Unknown, Certificate Status (22):
            * TLSv1.3 (IN), TLS handshake, Finished (20):
            * TLSv1.3 (OUT), TLS change cipher, Client hello (1):
            * TLSv1.3 (OUT), TLS Unknown, Certificate Status (22):
            * TLSv1.3 (OUT), TLS handshake, Finished (20):
            * SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384
            * ALPN, server did not agree to a protocol
            * Server certificate:
            *  subject: CN=www.example.com
            *  start date: Sep 21 22:10:42 2020 GMT
            *  expire date: Dec 20 22:10:42 2020 GMT
            ...


*********************
Renewing Certificates
*********************

Certbot enables renewing the certificates `manually
<https://eff-certbot.readthedocs.io/en/stable/using.html#renewing-certificates>`_
or `automatically
<https://eff-certbot.readthedocs.io/en/stable/using.html#automated-renewals>`_.
Certbot has no installer plugin for Unit, but a deploy hook can upload each
renewed bundle to Unit. For the hook and the cron setup, see :ref:`Automatic
renewal with an ACME client <configuration-ssl-acme>`. That hook needs Unit
1.37.0 or later. It uploads the renewed bundle under the name of the
certificate lineage, for example **www.example.com**, unless
**UNIT_CERT_NAME** is set. The listener must use the same name. If the
listener uses another name, such as **certbot1** in the steps above,
either upload the bundle and point the listener at the lineage name once,
or run the hook from a wrapper that sets **UNIT_CERT_NAME=certbot1**.
Otherwise renewal uploads a bundle that no listener uses, and the old
certificate expires.

Certbot runs the hook only once for each new certificate, even if the upload
fails. To upload the bundle after every run of the timer, add the
**certbot.service** drop-in file from the same section.

Let's Encrypt certificates are valid for 90 days, from February 10, 2027, for
`64 days <https://letsencrypt.org/2026/10/07/64-day-certs.html>`__, and from
February 16, 2028, for 45 days. Don't rely on fixed renewal dates in your
scripts.

For manual renewal and rollover, which works on all versions:

#. Repeat the preceding steps to renew the certificates and upload the new
   bundle under a different name. Use the **webroot** method with the
   ACME challenge route from above. Do not use **--standalone**: it binds
   port 80, and Unit already listens there.

   .. code-block:: console

      # certbot certonly --webroot -w :nxt_ph:`/var/www/www.example.com/ <Path where the file should be stored>` -d :nxt_ph:`www.example.com <Your domain name>`

            What would you like to do?
            - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
            1: Keep the existing certificate for now
            2: Renew & replace the cert (may be subject to CA rate limits)

   .. code-block:: console

      # cat /etc/letsencrypt/live/www.example.com/fullchain.pem  \
            /etc/letsencrypt/live/www.example.com/privkey.pem > :nxt_ph:`bundle2.pem <Arbitrary certificate bundle's filename>`

   .. code-block:: console

      # curl -X PUT --data-binary @:nxt_ph:`bundle2.pem <Certificate bundle's filename>`  \
             --unix-socket :nxt_ph:`/path/to/control.unit.sock <Path to Unit's control socket in your installation>`  \
             http://localhost/certificates/:nxt_ph:`certbot2 <Certificate bundle name in Unit's configuration>`

             {
                 "success": "Certificate chain uploaded."
             }

   Now you have two certificate bundles uploaded; Unit knows them as
   **certbot1** and **certbot2**.  Optionally, query the
   **certificates** section to review common details such as expiry dates,
   subjects, or issuers:

   .. code-block:: console

      # curl --unix-socket :nxt_ph:`/path/to/control.unit.sock <Path to Unit's control socket in your installation>`  \
             http://localhost/certificates

#. Update the :ref:`listener <configuration-listeners>`, switching it to the
   renewed certificate bundle:

   .. code-block:: console

      # curl -X PUT --data-binary ':nxt_ph:`certbot2 <New certificate bundle name in Unit's configuration>`'  \
            --unix-socket :nxt_ph:`/path/to/control.unit.sock <Path to Unit's control socket in your installation>`  \
            'http://localhost/config/listeners/:nxt_hint:`*:443 <Listener's name in Unit's configuration>`/tls/certificate'

   .. note::

      There's no need to shut Unit down; your server can stay online during the
      rollover.

#. Delete the expired bundle:

   .. code-block:: console

      # curl -X DELETE --unix-socket :nxt_ph:`/path/to/control.unit.sock <Path to Unit's control socket in your installation>`  \
            'http://localhost/certificates/:nxt_ph:`certbot1 <Old certificate bundle name in Unit's configuration>`'

            {
                "success": "Certificate deleted."
            }

#. You can also make use of Unit's :ref:`SNI <configuration-listeners>` support
   by configuring several certificate bundles for a listener.

   Suppose you've successfully used Certbot to obtain Let's Encrypt
   certificates for two domains, **www.example.com** and
   **cdn.example.com**.  First, upload them to Unit using the same steps as
   earlier:

   .. code-block:: console

      # cat /etc/letsencrypt/live/cdn.example.com/fullchain.pem  \
            /etc/letsencrypt/live/cdn.example.com/privkey.pem > :nxt_hint:`cdn.example.com.pem <Arbitrary certificate bundle's filename>`

   .. code-block:: console

      # cat /etc/letsencrypt/live/www.example.com/fullchain.pem  \
            /etc/letsencrypt/live/www.example.com/privkey.pem > :nxt_hint:`www.example.com.pem <Arbitrary certificate bundle's filename>`

   .. code-block:: console

      # curl -X PUT --data-binary @:nxt_hint:`cdn.example.com.pem <Certificate bundle's filename>`  \
             --unix-socket :nxt_ph:`/path/to/control.unit.sock <Path to Unit's control socket in your installation>`  \
             http://localhost/certificates/:nxt_hint:`cdn.example.com <Certificate bundle name in Unit's configuration>`

             {
                 "success": "Certificate chain uploaded."
             }

   .. code-block:: console

      # curl -X PUT --data-binary @:nxt_hint:`www.example.com.pem <Certificate bundle's filename>`  \
             --unix-socket :nxt_ph:`/path/to/control.unit.sock <Path to Unit's control socket in your installation>`  \
             http://localhost/certificates/:nxt_hint:`www.example.com <Certificate bundle name in Unit's configuration>`

             {
                 "success": "Certificate chain uploaded."
             }

   Next, configure the listener, supplying both bundles as an array value for
   the **tls/certificate** option:

   .. code-block:: console

      # curl -X PUT --data-binary '{"certificate": :nxt_hint:`["cdn.example.com", "www.example.com"] <Certificate bundle names in Unit's configuration>`}'  \
            --unix-socket :nxt_ph:`/path/to/control.unit.sock <Path to Unit's control socket in your installation>`  \
            'http://localhost/config/listeners/:nxt_hint:`*:443 <Listener's name in Unit's configuration>`/tls'

   Unit does the rest of the job, automatically figuring out which bundle to
   produce for each incoming connection to both domain names.

.. note::

   Currently, Certbot doesn't have `installer plugins
   <https://eff-certbot.readthedocs.io/en/stable/using.html#getting-certificates-and-choosing-plugins>`_
   that enable automatic certificate rollover in Unit.  However, you can set up
   Certbot's `hooks
   <https://eff-certbot.readthedocs.io/en/stable/using.html#renewing-certificates>`_
   using the commands listed here to the same effect. The hook in
   :ref:`configuration-ssl-acme` is the supported way to do this.

.. _howto-certbot-wildcard:

*********************
Wildcard Certificates
*********************

A certificate for **\*.example.com** is valid for names one level below
**example.com**, such as **www.example.com**, but not for
**a.b.example.com** or **example.com** itself. Request **example.com** as a
second name in the same certificate.

Let's Encrypt checks a wildcard only over DNS, with a TXT record at
**_acme-challenge.example.com**. Unit needs no challenge route and no open
port 80 for this.

Manual mode
***********

You add the TXT records yourself, so the server stores no DNS credentials:

.. code-block:: console

   # certbot certonly --manual --preferred-challenges dns  \
         -d :nxt_ph:`example.com <Your domain name>` -d :nxt_ph:`'*.example.com' <The wildcard, in quotes>`

Certbot asks for two TXT records with the same name and different values. Keep
both, and before you press Enter for the last time, check that the DNS returns
them:

.. code-block:: console

   $ dig +short TXT _acme-challenge.example.com

When Certbot is done, delete the records and upload the bundle as shown above.

.. warning::

   Such a certificate doesn't renew by itself. Each renewal needs new records
   and the same command again. For a permanent site, use one of the next two
   ways.

Automatic renewal
*****************

A Certbot `DNS plugin
<https://eff-certbot.readthedocs.io/en/stable/using.html#dns-plugins>`__ makes
and removes the records through the API of your DNS provider. For example, with
**certbot-dns-cloudflare**:

.. code-block:: console

   # certbot certonly --dns-cloudflare  \
         --dns-cloudflare-credentials :nxt_ph:`/root/.secrets/cloudflare.ini <File with the API token>`  \
         -d :nxt_ph:`example.com <Your domain name>` -d :nxt_ph:`'*.example.com' <The wildcard, in quotes>`

:program:`certbot renew` then needs no manual steps. To upload each renewed
bundle to Unit, use the :ref:`deploy hook <configuration-ssl-acme>`.

Whoever has the API token can change your DNS. Set the mode of its file to
``0600``, and give the token as few rights as the provider allows: only the
**_acme-challenge** record if possible, or else the zone. A Cloudflare token
needs the **Zone:DNS:Edit** permission for the zone.

Separate zone for the checks
****************************

Let's Encrypt follows a CNAME record, so you can point the name it checks to a
separate zone that holds nothing else:

.. code-block:: none

   _acme-challenge.example.com.  CNAME  :nxt_hint:`example-com.acme.example.net. <A name in the separate zone>`

You make this record once. The ACME client gets a token for the separate zone
only. A leaked token can't change the records of your site, but it still lets
its owner obtain certificates for your domain. The zone can be at another
provider, or on your own `acme-dns <https://github.com/joohoi/acme-dns>`__
server.

The DNS plugins of Certbot don't follow the CNAME record. Use :ref:`lego
<configuration-ssl-acme>`, which does, a Certbot plugin for acme-dns, or your
own script with **--manual-auth-hook** and **--manual-cleanup-hook**.

Using the certificate in Unit
*****************************

Upload a wildcard bundle like any other. Certbot names the lineage after the
first domain, without the asterisk: **example.com** in the commands above. If a
listener has several bundles and none matches the requested name, such as
**a.b.example.com**, Unit uses the first one in the list.

.. _howto-certbot-ip:

*************************
IP Address Certificates
*************************

Let's Encrypt issues certificates for IP addresses only with the
``shortlived`` profile. These certificates are valid for about 6 days
(160 hours). Certbot 5.3.0 added the **--ip-address** option for the
standalone and manual plugins, and Certbot 5.4.0 added it to the webroot
plugin. Certbot 4.0.0 added **--preferred-profile**. The webroot command
below needs Certbot 5.4.0 or later. We checked the options against
Certbot 5.6.0.
Use the webroot method with the ACME challenge route described above:

.. code-block:: console

   # certbot certonly --webroot -w :nxt_ph:`/var/www/www.example.com/ <Path where the file should be stored>` --ip-address :nxt_ph:`203.0.113.10 <Your public IP address>` --cert-name :nxt_ph:`myip <Name of the certificate lineage>` --preferred-profile shortlived

The files are in :file:`/etc/letsencrypt/live/myip/`. Upload them to Unit
as shown earlier.

Because the certificates are short-lived, renew them often. Run
:program:`certbot renew` at least once a day. This example cron line runs it
every 6 hours:

.. code-block:: none

   17 */6 * * * certbot renew -q

Use the :ref:`deploy hook <configuration-ssl-acme>` so that every renewal
reaches Unit. Without the hook, the certificate in Unit expires in days.

***************************
Notes on Automatic Renewal
***************************

- In a non-interactive run, :program:`certbot renew` sleeps a random time
  of up to 8 minutes before it starts. Add **--no-random-sleep-on-renew**
  to disable the sleep.
