Groovy sandbox checks evaluate script operations against the configured expression rules.
Depending on the installation, a blacklist (blocked expressions), an allowlist (permitted expressions),
or both may be enabled. If both are enabled, an expression must be allowed by the allowlist and must
not match the blacklist.

The default blacklist blocks known disallowed expressions, but cannot be assumed to enumerate every
way to perform a sensitive operation. It is a defense-in-depth measure, not a complete security
sandbox for untrusted scripts. An allowlist provides a more restrictive expression policy, but does
not by itself guarantee isolation from every code-execution capability available to trusted developers.
Only trusted users should be permitted to author or deploy server-side scripts. Apply least privilege
to the application process and review scripts before deployment.

When an expression is blocked by the enabled rules, an error similar to the following is raised:

.. code-block:: none
    :caption: *Error message encountered for scripts containing disallowed expressions*

    UnsupportedOperationException: Insecure call to staticMethod java.lang.Runtime getRuntime ...

|

The default configuration prioritizes compatibility with existing scripts. Administrators can
configure an allowlist for stricter expression controls after testing application compatibility.
Blacklist and allowlist overrides are global and affect all scripts on the server.

.. warning:: Scripts should only operate on validated inputs. Do not expose privileged script
             operations to untrusted user input. Restrict code-authoring and deployment access,
             and test configuration changes before deploying them to production.

|
