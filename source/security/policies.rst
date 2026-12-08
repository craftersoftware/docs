:is-up-to-date: True
:since-version: 4.0.0
:last-updated: 4.7.2

.. index:: CrafterCMS Security Policies, Security, Security Policies

=================
Security Policies
=================
In this section, we describe the security processes followed for the submission of security issues related
to CrafterCMS projects.

---------------------------------
Important Security Considerations
---------------------------------
CrafterCMS is a platform for developing content-rich applications, including writing and deploying
server-side code. Users with sufficiently privileged roles in Crafter Studio, or with write access to
a site's Git repository and its deployment workflow, may be able to introduce executable server-side code.
Organizations should grant these capabilities only to trusted developers and administrators and review
code before promoting it to production.

CrafterCMS provides configurable Groovy sandbox controls (based on Jenkins' Groovy Sandbox:
https://github.com/jenkinsci/groovy-sandbox) to restrict selected script operations. The default
denylist (``blacklist`` in configuration) blocks listed expressions. Other expressions may still
perform sensitive operations. Since 4.5.0, administrators can enable an allowlist (``whitelist``
in configuration) to permit only listed expressions. Both modes provide defense in depth.
Use role-based access control, code review, least-privilege service permissions, and isolation
between trust domains to control who can run code and which resources it can reach.

Enterprises should use separate environments, typically ``Dev`` -> ``QA`` -> ``Prod``, to
develop and validate code before deployment. CrafterCMS supports this workflow through its underlying
Git repositories. See the Groovy Sandbox Configuration documentation for available controls and
their deployment-wide scope.

---------------
Security Issues
---------------

^^^^^^^^^^^^^^^^^^^^^^^^^^
Submitting Security Issues
^^^^^^^^^^^^^^^^^^^^^^^^^^
We request that customers, implementation partners, bounty-hunters, and users report security issues privately by emailing security@craftersoftware.com or via the support portal (for customers and partners).

^^^^^^^^^^^^^^^^^^^^^^^
Security Issue Workflow
^^^^^^^^^^^^^^^^^^^^^^^
Upon submission of a security issue

* You'll receive an acknowledgement indicating receipt of submission
* You'll receive a timeframe for the triage of the issue to determine if there is a vulnerability
* You'll be invited to an advisory issue tracker to track the progress through the embargo period
* CrafterCMS has a dedicated CNA, and an appropriate CVE will be issued there

.. figure:: /_static/images/system-admin/crafter-cms-security-issue-flow.webp
    :alt: CrafterCMS Security Issue Flow
    :align: center
