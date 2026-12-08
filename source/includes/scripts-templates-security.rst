
.. important::

   **Scripts and Templates Security**

   CrafterCMS restricts access to services exposed to templates and scripts. Additional services can
   be made available as described in :ref:`configure-custom-services`.

   Groovy scripts run with configurable sandbox checks. The default blacklist rejects known
   disallowed expressions, but does not guarantee that every potentially dangerous operation is
   blocked. The blacklist is not a security boundary for executing untrusted code. Users authorized
   to develop and deploy server-side scripts must be treated as trusted code authors.

   For more restrictive expression controls, administrators can configure an allowlist. Review the
   implications for existing scripts and the deployment-wide scope before enabling it. Neither
   configuration substitutes for restricting who may deploy code or limiting the permissions of
   the application process.

   See :ref:`groovy-sandbox-configuration` for configuration details.
