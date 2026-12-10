Groovy sandbox checks evaluate script operations against the configured expression rules.
The default denylist (``blacklist`` in configuration) blocks listed expressions.
Since 4.5.0, administrators can also enable an allowlist (``whitelist`` in configuration) to permit
only listed expressions. When both are enabled, the denylist takes precedence.

The denylist provides defense in depth. Several expressions may perform the same sensitive
operation, and the denylist blocks only listed expressions. Even with an allowlist, expression
checks alone cannot isolate untrusted code.
Only trusted users should be permitted to author or deploy server-side scripts. Apply least privilege
to the application process and review scripts before deployment.

When an expression is blocked by the enabled rules, an error similar to the following is raised:

.. code-block:: none
    :caption: *Error message encountered for scripts containing disallowed expressions*

    UnsupportedOperationException: Insecure call to staticMethod java.lang.Runtime getRuntime ...

|

The default configuration prioritizes compatibility with existing scripts. Administrators can
configure an allowlist for stricter expression controls after testing application compatibility.
Denylist and allowlist overrides are global and affect all scripts on the server.

.. warning:: Scripts should only operate on validated inputs. Do not expose privileged script
             operations to untrusted user input. Restrict code-authoring and deployment access,
             and test configuration changes before deploying them to production.

|
