As of v4.27.0, DomainMOD keeps a change log (or audit trail) of the changes made to your domains, [hosting services](hosting.md), SSL certificates, and [watched domains](watch-list.md): what changed, the old and new values, when the change happened, who made it, and what made it. Changes are recorded from the add and edit pages, Refresh and the scheduled [Refresh Domains](administration.md#task-scheduler) and (as of v5.0.0) [Refresh SSL Certificates](ssl-queue.md#refreshing-an-ssl-certificate) tasks, the Bulk Updater, the CSV Importer, the Domain Queue and SSL Queue, Mark Renewed on a hosting service, asset and fee changes, deleted custom fields, maintenance, and database upgrades.

As of v5.0.0, it works as a full audit trail, and also records subdomains, your assets (registrars and their accounts, hosting providers and their accounts, SSL providers and their accounts, owners, categories, DNS profiles, IP addresses, fees, SSL types, and hosting service types), your [segments](segments.md), and, for administrators, custom field definitions, System Settings and System Defaults, users, each user's settings, the Task Scheduler's tasks, and administration actions (see [What's Recorded](#whats-recorded)).

The history starts when DomainMOD is installed, or when an administrator runs **Upgrade Database** for v4.27.0, so changes made before then aren't listed.

What's Recorded
---------------
As of v5.0.0:

- **Assets**: adding, changing, and deleting a registrar, registrar account, hosting provider, hosting account, SSL provider, SSL provider account, owner, category, DNS profile, IP address, domain fee, hosting fee, SSL fee, SSL type, or hosting service type, including the assets the Domain Queue, SSL Queue, CSV Importer, and Refresh add for you. When a change to an asset also changes your domains, hosting services, or SSL certificates (such as a fee change that moves their costs), both are listed under the same action.
- **Segments**: adding, changing, and deleting a segment. A change to a segment's domains is one row that says how many domains were removed and added, and names up to 50 of each.
- **For administrators only**: custom field definitions, System Settings and System Defaults (including the debugging switch), users and their roles, each user's profile, defaults, and display settings, password changes and MFA changes (MFA turned on or off, an authenticator replaced, recovery codes regenerated, and remembered devices forgotten), the Task Scheduler's tasks (including **Enable All** and **Disable All**), each database upgrade's version, and **Clear Debug Log**, **Clear Queues**, **Clear Queue Processing**, a completed backup, and [Clear Change History](#clearing-the-change-history).
- **Scheduled tasks**: the changes a task makes to anything above, such as the domains Refresh Domains updates, the certificates the SSL Queue adds, and the unused fees the daily System Cleanup deletes.

Some things aren't recorded: a task's own bookkeeping (when it last ran, how long it took, and when it runs next), the [Data Warehouse](data-warehouse.md), currency conversion rate updates, the entries in the Domain Queue and SSL Queue (each queue keeps its own history, and what it adds is recorded when it's added), the **Color Mode** menu in the header and **Hide this checklist** on the Dashboard (Display Settings, which saves the same preferences, is recorded), and sign-ins and sign-outs.

### Passwords and Other Secrets

Passwords, API keys, API secrets, API app names, reseller IDs, an OVH account's consumer key, the SMTP password, and the notes on registrar, hosting, and SSL provider accounts are never recorded. When one changes, the history only says it changed, with "(changed)" in place of its values, and a snapshot of an added or deleted account leaves them out. Other notes and URLs are recorded as they're written, so keep credentials in an account's own password and API fields, never in notes or URLs. Usernames and email addresses are recorded, as the lists already show them.

### Administrators Only

Changes to custom field definitions, settings, users, user settings, and tasks, and the administration actions, are shown only to administrators, in the list, its export, and its counts. Whether someone is an administrator is checked on every page, so an administrator whose access is removed stops seeing those changes on their next page.

Viewing Changes
---------------
Click **Change History** on the main menu. Every user can see it, including read-only users. The newest changes come first, with these columns: **When**, **Item**, **Type**, **What Changed**, **From**, **To**, **Source**, **By**, and **Note**. Changes that DomainMOD made itself, such as a scheduled refresh, show DomainMOD in the **By** column.

When one action changed several things, such as a Bulk Updater action, its **Source** shows a link such as "25 changes to 25 items", which lists every change it made.

As of v5.0.0, the **Changes** button on the Domains, Subdomains, Hosting, SSL Certificates, and Watch List pages opens the Change History filtered to that type of item.

Filters
-------
The list shows the last 30 days to start with. You can narrow it down with these filters, then click **Apply filters**:

- **Type**: one type, from the menu's groups: **Items** (Domain, Subdomain, Hosting Service, SSL Certificate, or Watched Domain), **Assets**, **Segments**, and, for administrators, **Custom Fields** and **Settings and Users** (System Settings, a user, a user's settings, a task, or Administration)
- **Item Name**: part of a domain, hosting service, certificate, or asset name
- **Source**: where the change came from, such as Add or Edit Page, Bulk Updater, Refresh, Scheduled Refresh, Asset Change, or Segment (and for administrators, Administration and Account)
- **By**: a user, or DomainMOD
- **Change Type**: Added, Changed, or Deleted
- **What Changed**: a field, such as Expiry Date or DNS Profile, or one of your custom fields (once a type is chosen, its own fields)
- **Date**: Today, Last 7 Days, Last 30 Days, Last 90 Days, All Time, or a Custom Range

Each filter in use is shown above the list, where you can remove it, and **Clear filters** removes them all.

Exporting
---------
Click **Export** to download the changes the list is showing, with your filters applied, as a CSV file. The export also includes each item's ID, the stored values, and, for an added or deleted item, a snapshot of its values, so a deleted item's details can be recovered (a very large item's snapshot may be shortened or leave some fields out).

On the Edit Pages
-----------------
The domain, subdomain, hosting service, SSL certificate, and watched domain edit pages each have a **Change History** section with that item's recent changes, and a link to see all of them on the Change History page. As of v5.0.0, so do the edit pages for your assets and segments, and, for administrators, the custom field and user edit pages. On a live domain's page (one that isn't Expired or Sold), the section also shows the domain's automatic check status, such as when it was last checked and when its next check is due. As of v5.0.0, an SSL certificate's page shows its automatic check status there too (see [Refreshing an SSL Certificate](ssl-queue.md#refreshing-an-ssl-certificate)).

How Long Changes Are Kept
-------------------------
Administrators can set how long changes are kept in **Administration** -> **System Settings**, under **Change History**: 1, 2, 3, 5, or 10 years, or forever. The default is 3 years. Older changes are removed by the daily System Cleanup task. The change history is included in backups, so a shorter time keeps them smaller, and **Administration** -> **Backup & Restore** shows how much of the database it takes up.

Clearing the Change History
---------------------------
As of v5.0.0, an administrator can clear the Change History by hand in **Administration** -> **Cleanup** -> **Clear Change History**: **Everything**, or **Everything before** a date. Clearing permanently deletes the changes for every user, and the only way to get them back is to [restore a backup](backup-restore.md#restore), so make a backup first. The page shows about how many changes **Everything** would remove, and you type the word shown to confirm.

Each clear is recorded first, and its records are never removed, by a later clear or by the retention setting, so administrators can always see who cleared the history and when, about how many changes it set out to remove, and, once it finishes, how many it removed. Once a clear finishes, everyone sees a note above the list saying the Change History was cleared on that date (or that older changes were). A very large history may not finish clearing in one go: the page then says how many changes were removed. Running it again starts a new clear with the choices you make then: to carry on with a dated clear, choose **Everything before** and the same date again, and **Everything** clears every change recorded by the time it starts.

Restores
--------
When you [restore a backup](backup-restore.md#restore), the Change History becomes the backup's own, and the Change History page shows a note such as "This database was restored from a backup on 2027-01-15", since changes made between the backup and the restore aren't shown. The changes recorded before the restore are removed if the backup has no change history (such as one from before v4.27.0), was incomplete, or came from a newer version of DomainMOD. They're also removed if the restore didn't finish or its result couldn't be verified. The page says why, and the Refresh Domains and Find Missing SSL Certificates tasks are turned off, so an administrator should enable them again in the Task Scheduler if they were in use, once a complete backup has been restored if the database may be partly restored. Certificates that Find Missing SSL Certificates had added to the SSL Queue, and that were still waiting or had failed, are removed from the queue too. This doesn't turn off Refresh SSL Certificates, but its schedule starts again, and every certificate it reads is due at its next run, so check its setting in the Task Scheduler too.
