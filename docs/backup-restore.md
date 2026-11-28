As of v4.14, DomainMOD has a Backup & Restore utility. This feature enables you to perform complete backups and restores of your DomainMOD database. This allows you to export your entire system in a single file so that it can easily be backed up and/or restored, which is helpful if you want to perform regular backups of your data, you need to move DomainMOD to a new server, or you want to change your installation method.

This process backs up the data saved in your database. If you also want to save your database connection information, you should back up your /_includes/config.inc.php file.

A backup includes your saved registrar passwords, API keys, and Data Warehouse server tokens, so keep your backup files private.

Backups don't include the MFA key that encrypts users' MFA secrets, so store the key safely, apart from your backups, and keep every key your data has used. When a key is set, **Backup & Restore** shows its key ID. After a restore, DomainMOD says when the current key can't read some users' MFA secrets and what to do about them (see [Security and MFA](security.md#for-administrators)).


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
