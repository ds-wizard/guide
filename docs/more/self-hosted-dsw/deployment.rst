..  _deployment:

Deployment
**********


Own DSW Instance
================

.. WARNING::

    For production use, we should consult deployment and other operations with the sysadmin or contact the `DSW Team <mailto:info@ds-wizard.org>`_ for professional services.

    The following instructions are intended **only for local deployment** and trying it out. It does not include any safety measures that are required for production deployment and are handled differently based on specific requirements and deployment sites (e.g., using HTTPS, enabled websockets, backups, metrics-gathering, and many others).


.. _installation-docker:

Deployment with Docker
----------------------

For a new local installation, install `Docker Compose <https://docs.docker.com/compose/>`__ and start Docker. For an existing installation, follow the :ref:`upgrade-guidelines` instead.

#. Clone the `DSW Deployment Example <https://github.com/ds-wizard/dsw-deployment-example>`__ and open its directory.
#. Run ``cp example.env .env``. Review ``.env`` and ``config/application.yml`` against the :doc:`configuration reference <./configuration/configuration>`. Use images and configuration files for the same DSW release.
#. Start the services with ``docker compose up -d``.
#. Once the services are running, run ``./create-bucket.sh`` once to prepare storage. On Windows, run ``bash create-bucket.sh`` in Git Bash or WSL with Docker Desktop running.
#. Open http://localhost:8080 and sign in with one of the sample accounts below. Try uploading a file and downloading a generated document.

The example uses a private ``engine-wizard`` bucket for documents and a public ``plugins`` bucket for plugins. Keep the document bucket private. Both the browser and the DSW services need to reach the storage endpoint.

Use ``docker compose logs`` to check the logs and ``docker compose down`` to stop the services.

.. WARNING::

    Use the latest patch for your release. Check for hotfixes in the documentation or the DSW community on Discord.


Deployment without Docker
-------------------------

It is highly recommended using Docker. However, we can compile and run everything directly on our machine. Nevertheless, an additional expertise in programming and building/running Elm, Haskell, Python, and others is required.

The related code and instructions are available:

* https://github.com/ds-wizard/wizard-server
* https://github.com/ds-wizard/engine-frontend
* https://github.com/ds-wizard/engine-tools

Default Users
-------------

The example deployment can seed demonstration accounts. When those seed data are enabled, the three sample accounts use password ``password``:

* albert.einstein@example.com (Administrator)
* nikola.tesla@example.com (Data Steward)
* isaac.newton@example.com (Researcher)

We can use those accounts for testing or initially make our own admin account and then delete them.

.. WARNING::

    Having a public instance with default accounts is a **security risk**. We should delete or change default accounts (mainly Albert Einstein) if our DSW instance is public as soon as possible.


DSW Registry
------------

Configure a Registry connection using an API key from an individual `DSW Registry account <https://registry.ds-wizard.org/>`_. See :doc:`/application/administration/settings/content/dsw-registry` for the settings.


Initial Knowledge Model, Document Templates, and Locales
--------------------------------------------------------

A fresh installation needs knowledge models and document templates before users can create plans. Create them in the editors or import them from the `DSW Registry <https://registry.ds-wizard.org/>`__. Existing content can also be imported from files.

In the Registry, look for the core knowledge model for general data stewardship, document templates such as Horizon Europe, and translations. Choose compatible knowledge model and template versions, then configure the required application, email and content translations.

Database Backups
----------------

Schedule regular backups of PostgreSQL, S3 storage and configuration, for example with a cron job. PostgreSQL can be backed up using `pg_dump <https://www.postgresql.org/docs/current/app-pgdump.html>`__. Keep the encryption and signing keys with protected configuration backups, and test restoring the complete instance.

Deployment Requirements
-----------------------

Size the deployment for its expected content and workload. Configure `container resource limits <https://docs.docker.com/reference/compose-file/deploy/#resources>`_ and test them with representative data before production use.


Large knowledge models, uploaded files, templates and concurrent rendering jobs can affect CPU, memory and storage use. Include PostgreSQL and object storage when planning capacity, in addition to the application services.

Check the document worker with the actual formats and assets used by the instance. Conversion tools and large documents can have different resource requirements from a small HTML preview.
