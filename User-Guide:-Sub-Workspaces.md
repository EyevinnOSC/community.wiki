# Sub Workspaces

Sub Workspaces is an enterprise feature that lets you create and manage isolated workspaces under your main account. Each sub workspace has its own token balance, plan, and service instances, which makes it suitable for managing separate environments, clients, or teams from a single ENTERPRISE account.

## Prerequisites

- An OSC account on the **ENTERPRISE** plan with invoice billing
- Access to the [OSC web console](https://app.osaas.io)

## Accessing Sub Workspaces

The **Sub Workspaces** entry appears in the dashboard sidebar when your account meets the plan requirements. Click it to open the Sub Workspaces page at `/dashboard/managed-tenants`.

If the sidebar entry is not visible, your account is not on an ENTERPRISE plan with invoice billing.

## Managing Workspaces

### Viewing Workspaces

The **Workspaces** tab lists all sub workspaces under your account. Each row shows the Workspace ID and allows you to switch into the workspace or delete it.

### Creating a Sub Workspace

1. Go to [Sub Workspaces](https://app.osaas.io/dashboard/managed-tenants).
2. Click **Create sub workspace**.
3. Enter a **Workspace ID**. IDs must be lowercase letters and numbers only, with a maximum of 10 characters.
4. Optionally enter a **Name** for the workspace (a human-readable label).
5. Optionally enter an **Owner Email**:
   - Leave empty to become the workspace owner yourself.
   - Enter an email address to invite that person as the workspace owner. An invitation is sent to the address and your account is assigned the **Enterprise Admin** role for that workspace instead of owner.
6. Select a **Plan** (defaults to FREE).
7. Click **Create** to confirm.

The new workspace appears in the list once it is ready.

### Workspace Roles

| Role | Description |
|---|---|
| **owner** | Full control of the workspace. Created automatically when no owner email is specified. |
| **admin** | Can manage services and users within the workspace. |
| **member** | Standard access to workspace resources. |
| **Enterprise Admin** | Assigned to the ENTERPRISE account holder when a sub workspace is created with an owner email. Has oversight of the workspace without being its primary owner. This role is read-only — it cannot be changed via the role selector. |

### Switching to a Workspace

Click the switch icon on a workspace row to activate that workspace. The dashboard switches context to the selected sub workspace and navigates to `/dashboard`. From there you can manage its services, apps, and settings as you normally would.

To return to your main account, switch back from the workspace using the same mechanism.

### Sending a Checkout Link to a Workspace

If a sub workspace needs to move onto a paid plan, you can generate a Stripe checkout link for it without ever seeing or handling that workspace's own billing details.

1. On the **Workspaces** tab, click the link icon on the workspace's row.
2. Select the **Plan** you want to offer (FREE and ENTERPRISE are not available here — FREE needs no checkout, and ENTERPRISE cannot be assigned to a sub workspace).
3. Optionally note the workspace owner's email for your own reference. This field is not sent anywhere; the checkout email is always derived from the workspace ID.
4. Click **Create checkout link**, then copy the generated URL and send it to the workspace owner yourself. OSC does not email it on your behalf.

The link expires 24 hours after it is created. Once the owner completes checkout, receipts, dunning notices, and the Stripe billing portal go directly to that workspace, not to you. Creating a link fails if the target workspace already has a plan or payment method on file, or if your own account no longer has an active ENTERPRISE subscription.

### Deleting a Workspace

Click the delete icon on a workspace row to remove it. Deletion is blocked if the workspace has running service instances. Stop all running instances first, then retry.

A confirmation modal appears before the delete proceeds. You must type the Workspace ID exactly to confirm.

## Viewing Usage

The **Usage** tab shows token balance, plan, and a progress bar for each sub workspace. Use this tab to monitor consumption across all workspaces from one place.

## Notifications

When a Personal Access Token (PAT) in a sub workspace is approaching its expiry date, OSC sends reminder emails to **all admins** of that workspace — owner, admin, and enterprise_admin roles — not only to the PAT holder. This ensures that workspace administrators are aware of upcoming credential rotations even if the token was created by a member with limited visibility.

## Important Notes

Sub workspaces are provisioned on a FREE plan by default. Each workspace has an independent token balance and plan, separate from the main ENTERPRISE account. Services running in a sub workspace consume tokens from that workspace's own balance.

You cannot nest ENTERPRISE workspaces. Sub workspaces are created with a FREE or lower-tier plan.

## Related Resources

- [Moving an App Between Workspaces](User-Guide:-Moving-an-App-Between-Workspaces) — How to migrate apps and data from one workspace to another
- [Deploy or Publish Your Application](User-Guide:-Deploy-or-Publish-Your-Application) — Getting started with My Apps
- [Database Backups](User-Guide:-Database-Backups) — Back up and restore database instances before moving workspaces
