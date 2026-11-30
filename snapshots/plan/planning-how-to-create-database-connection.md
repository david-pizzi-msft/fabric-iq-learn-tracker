---
title: "Create a database connection for collaboration in a plan (soon to be deprecated)"
---

!!! info "Snapshot"
    Source: [https://learn.microsoft.com/en-us/fabric/iq/plan/planning-how-to-create-database-connection](https://learn.microsoft.com/en-us/fabric/iq/plan/planning-how-to-create-database-connection) · Last updated on **2026-11-30**

<!-- /meta -->
You can try [signing in](#) or changing directories.

Access to this page requires authorization. You can try changing directories.

# Create a database connection for collaboration in a plan (soon to be deprecated)

Summarize this article for me

This article explains how to create a database connection to enable multiuser collaboration on plan items.

This connection is optional and allows other users to comment and collaborate on a plan that you create.

Note

The database connection for collaboration isn't required for new plan items created after you enable OneLake storage, or for existing items after you migrate them to OneLake.

During preview, existing items that haven't been migrated still use the database connection for collaboration. At general availability (GA), this connection will be deprecated and all plan item metadata will be automatically stored in OneLake. To learn more, see [OneLake enablement](onelake-enablement-tenant-setting).

## Prerequisites

- You have a plan item created.
- You have access to planning sheets.
- You have permission in the plan item to create and manage connections.

## Create a database connection for collaboration

1. Inside a plan item, select **Set up connection**.

   [![Screenshot of database connection setup option for collaboration.](media/planning-how-to-create-database-connection/connection-setup.png)](media/planning-how-to-create-database-connection/connection-setup.png#lightbox)
2. On **Select Fabric SQL Connection**, select **Create Connection**. Alternatively, you can select an existing connection and skip the creation steps.

   [![Screenshot of creation of database connection option for collaboration.](media/planning-how-to-create-database-connection/create-connection.jpg)](media/planning-how-to-create-database-connection/create-connection.jpg#lightbox)
3. From the **Connections credentials** dropdown menu, select **Create new connection**, and then select **Create**.

   [![Screenshot of adding a new database connection option for collaboration.](media/planning-how-to-create-database-connection/new-connection.png)](media/planning-how-to-create-database-connection/new-connection.png#lightbox)
4. Enter a connection name.
5. For **Authentication kind**, select **Organizational account**.

   [![Screenshot of adding credentials for the new database connection collaboration.](media/planning-how-to-create-database-connection/connection-credentials.png)](media/planning-how-to-create-database-connection/connection-credentials.png#lightbox)
6. Select **Create**.

Now you have a database connection to store collaboration data.

## Share the database connection

You can share the created connection and manage the user permissions.

1. Next to the name of the connection in your Microsoft Fabric workspace, select **...**, and then select **Manage users**.

   ![Screenshot of managing the users for a SQL database resource.](media/planning-how-to-create-database-connection/manage-users-1.png)
2. Edit the permissions and share as needed.

   [![Screenshot of editing permissions in the Manage users pane.](media/planning-how-to-create-database-connection/manage-users-2.png)](media/planning-how-to-create-database-connection/manage-users-2.png#lightbox)

## Related content

- [Create a planning sheet](planning-how-to-get-started)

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
