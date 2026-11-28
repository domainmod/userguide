As of v4.14, DomainMOD has a Backup & Restore utility. This feature enables you to perform complete backups and restores of your DomainMOD database. This allows you to export your entire system in a single file so that it can easily be backed up and/or restored, which is helpful if you want to perform regular backups of your data, you need to move DomainMOD to a new server, or you want to change your installation method.

This process backs up the data saved in your database. It doesn't include settings stored outside the database, such as your database connection information and any MFA keys in use, which are in your /_includes/config.inc.php file (for Docker installs, in your .env file, Compose file, or container settings). Back them up too and keep them somewhere private, but not in the same place as your database backups.

A backup includes your saved registrar passwords, API keys, and Data Warehouse server tokens as they're stored, so keep your backup files private. With an MFA key set, they're encrypted (see [Encrypting Saved Credentials](security.md#encrypting-saved-credentials)), apart from values that haven't been encrypted yet, such as ones saved before the key was set, ones a restore brought back unencrypted, and ones that **Stop Encrypting** stored without encryption or that were saved after it. While encryption is on, the daily **System Cleanup** task encrypts them, or you can run **Encrypt Saved Credentials** right away. **Backup & Restore** says when some are stored without encryption, and **Administration** -> **MFA Key** counts the encrypted ones.

Backups don't include the MFA key that encrypts users' MFA secrets and saved credentials, so keep the key with your backups' records, but not in the same place as the backups. When a key is set, **Backup & Restore** shows its key ID and how many values each key opens. As of v4.28.0, each backup also lists the key IDs its values need, and a restore says which of them this installation doesn't have. Keep every key a backup you keep needs, labelled with its ID. For a backup from before v4.28.0, or one whose restore reports values with an unverified key ID or MFA secrets with an unknown key, keep every key the installation (or any installation its data was restored from) used before the backup was taken.

A restore never changes which key the installation uses. After a restore, DomainMOD says how many users' MFA secrets and saved credentials can't be read with its key, and what to do about them (see [Security and MFA](security.md#for-administrators)).

As of v4.28.0, a **Before You Back Up** checklist at the top of **Backup & Restore** shows what to have in hand before you rely on a backup, worked out from your data each time the page loads. It shows whether an MFA key is set to protect MFA secrets and saved credentials, and its key ID when it is. It also shows how many active users with MFA haven't confirmed saving their recovery codes or have none left, naming the account with the username admin if it's one of them, since no one else can reset its MFA. Last come a reminder to keep backups private and the version a restore needs. Items that are done have a green check, and items to deal with have a warning.


!!! note "Note"
    Backups are created in PHP's temporary folder, which must be outside your web root, and are deleted as soon as they've been sent to your browser. Restores are refused if PHP's upload folder (upload_tmp_dir) is inside your web root. If you're unsure how to check this, your web hosting provider should be able to assist you.



Backup
------
To back up your DomainMOD database:

1. Login to DomainMOD as an administrator

2. Navigate to **Administration** -> **Backup & Restore**

3. In the **Back Up** section, click the **Back Up Entire Database** button

4. At this point you will be prompted to download the file domainmod-backup.sql, which contains a copy of your entire database

Restore
------

!!! danger "Warning"
    Before restoring your DomainMOD database, ensure that you're restoring a database that is of the same version as the software that you're restoring it to. For example, if you were using DomainMOD v4.14 when you backed up your database, you must restore that database to an installation of DomainMOD v4.14.  

On v4.28.0 and later, before you restore a backup that needs a key this installation doesn't have (see above for which keys a backup needs), set that key as the previous key, keeping the current key as it is (or as the current key if this installation has none), then restart as [Changing the Key](security.md#changing-the-key) describes, so the running installation uses it. The values that key encrypted can then be read as soon as the restore finishes, so those users can sign in with their authenticator app. If a backup needs more than one missing key, see [Security and MFA](security.md#for-administrators). If a previous key is already set, check on **Administration** -> **MFA Key** whether it still opens any saved values, and whether the backup lists its key ID, before you replace it. A backup from before v4.28.0, or one that counts values with an unknown key, can also need keys it doesn't list (see above).

!!! note "Restoring on v4.27.0"
    v4.27.0 has no previous key. After the restore finishes and before anyone signs in again, set the backup's key as the current key and restart as [Changing the Key](security.md#changing-the-key) describes. Only one key can be set, so users whose MFA secrets need another key will need a recovery code or an administrator's reset. Another administrator can't reset the account with the username admin, so if it needs another key, set that key instead, or keep ready a recovery code it still had unused when the backup was made.

To restore your DomainMOD database:

1. Login to DomainMOD as an administrator

2. Navigate to **Administration** -> **Backup & Restore**

3. In the **Restore** section, click the **Choose File** button and then select the domainmod-backup.sql file that you want to restore

4. Click the **Restore Entire Database** button

5. Once the restore is complete, you will automatically be logged out of DomainMOD. You should now be able to log in using the accounts that you just restored.

As of v4.27.0, restores need DomainMOD's temp folder to be writable by the web server. When you restore a backup, the [Change History](change-history.md#restores) becomes the backup's own.

**If a Restore Doesn't Finish**  
If a restore stops part-way (for example, if the server times out), DomainMOD stays closed until it's finished. An administrator can open **Administration** -> **Backup & Restore** and click **Finish Restore**, or run `php restore.php --recover` in DomainMOD's folder on the server, as the web server's user (use this if you can't sign in). The cron job can also finish it when it runs cron.php from the command line or with a [Task Scheduler Key](getting-started.md#task-scheduler-key), and then logs any warning in the server's error log. Finishing a restore doesn't redo the import, so if DomainMOD or the error log says the database may be partly restored, restore a complete backup before going on.

**Restoring a Large Backup**  
If a backup is too large to upload, you can restore it on the server instead. Keep the backup file in a private folder outside your web root. Stop the cron job, then run this in DomainMOD's folder as the web server's user. `--temp-dir` is a private folder outside your web root that the web server's user can write to, where a copy of the backup is kept during the restore. Start the cron job again once the restore has finished.

    php restore.php /path/to/private/folder/domainmod-backup.sql --temp-dir=/path/to/private/folder

Migrating
------
{!_migrating.md!}
