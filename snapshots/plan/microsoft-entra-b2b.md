---
title: "Use Microsoft Entra B2B with Fabric planning"
---

!!! info "Snapshot"
    Source: [https://learn.microsoft.com/en-us/fabric/iq/plan/microsoft-entra-b2b](https://learn.microsoft.com/en-us/fabric/iq/plan/microsoft-entra-b2b) · Last updated on **2026-12-07**

<!-- /meta -->
You can try [signing in](#) or changing directories.

Access to this page requires authorization. You can try changing directories.

# Use Microsoft Entra B2B with Fabric planning

Summarize this article for me

Microsoft Entra Business-to-Business (B2B) enables organizations to collaborate with external users through guest identities managed in Microsoft Entra.

[![Infographic showing how Microsoft Entra B2B enables external partners to collaborate on Plan items.](media/microsoft-entra-b2b/microsoft-entra-b2b-guest-access.png)](media/microsoft-entra-b2b/microsoft-entra-b2b-guest-access.png#lightbox)

The infographic highlights these Microsoft Entra B2B capabilities:

- Allow guest users to access and collaborate on Plan items alongside internal users.
- Use B2B guest access instead of provisioning internal accounts for external partners.
- Support planning across organizational boundaries, including joint ventures, external finance teams, consulting engagements, and group consolidations.

## Prerequisite for SQL-backed plans

This prerequisite applies only when plan metadata is stored in a SQL database in Fabric. Plans that use [OneLake as the application database](onelake-enablement-tenant-setting) don't have a SQL application database in which to run this statement.

The workspace administrator in the host tenant must run the following statement in the application database, replacing **guest\_user\_email** with the guest user's email address.

```
CREATE USER [guest_user_email] FROM EXTERNAL PROVIDER;
```

After the guest user is provisioned, try creating the plan again.

## Guest access in Fabric planning

In Fabric planning, external partners are represented as guest users in the organization's Microsoft Entra tenant. Administrators can manage these identities through their existing identity and governance processes.

Access to a Plan item is governed by the permissions assigned to the guest user and the organization's applicable access settings. Grant only the permissions required for the partner's planning responsibilities.

For more information, see [What is Microsoft Entra B2B collaboration?](/en-us/entra/external-id/what-is-b2b).

## Manage external user access

Invite external partners as guest users through your organization's Microsoft Entra processes. Before providing access to a Plan item, review the permissions assigned to each guest user and confirm that they meet the partner's planning responsibilities.

For more information, see:

- [Microsoft Entra B2B collaboration](/en-us/entra/external-id/what-is-b2b)
- [Add and manage B2B collaboration users in the Microsoft Entra admin center](/en-us/entra/external-id/add-users-administrator)

---

## Feedback

Was this page helpful?

Yes

No

No

Need help with this topic?

Want to try using Ask Learn to clarify or guide you through this topic?

Ask Learn

Ask Learn

 Suggest a fix?

---

## Additional resources
