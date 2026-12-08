
.. important::

   **Scripts and Templates Security**

   CrafterCMS restricts access to services exposed to templates and scripts. Additional services can
   be made available as described in :ref:`configure-custom-services`.

   Groovy scripts run with configurable sandbox checks. The default denylist (``blacklist`` in
   configuration) rejects listed expressions. Other expressions may still perform sensitive
   operations. Grant script development and deployment access only to trusted code authors.

   Since 4.5.0, administrators can enable an allowlist (``whitelist`` in configuration) to permit
   only listed expressions. Before enabling it, test existing scripts against the allowlist and
   review which deployments the setting affects. Neither
   configuration substitutes for restricting who may deploy code or limiting the permissions of
   the application process.

   See :ref:`groovy-sandbox-configuration` for configuration details.
