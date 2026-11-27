As of v4.27.0, DomainMOD supports multi-factor authentication (MFA): after your password, you enter a six-digit code from an authenticator app on your phone, so someone who learns your password still can't sign in.

The Security Page
-----------------
Navigate to **Settings** -> **Security**. You can also open it from the menu under your name in the top bar, which shows whether MFA is on for your account. The Security page replaces the old Change Password page. It's where you:

- change your password (your current password is now required)
- turn MFA on or off
- see how many recovery codes you have left, and regenerate them
- forget the devices you chose to remember

Turning On MFA
--------------
1. On the Security page, click **Turn On MFA**. If you're asked for your password, enter it and click **Continue**.

2. Scan the QR code with your authenticator app, or type the key into it, then enter the six-digit code it shows and click **Turn On MFA**.

3. Save the ten recovery codes that are shown, using **Copy** or **Download**, somewhere safe such as a password manager. They aren't shown again.

4. Click **I've Saved These Codes**.

From then on, DomainMOD asks for a code each time you sign in. When you reach DomainMOD over HTTPS, you can tick **Remember This Device for 30 Days** to skip the code on that device for 30 days. If you don't have your phone, click **Use a Recovery Code**. Each recovery code works once, and after signing in with one you can set up a new authenticator on the Security page.

!!! note
    The codes depend on the time, so your server's clock needs to be correct. If a code is refused during setup because the clock is a few minutes off, DomainMOD may say so.

Forgotten Passwords
-------------------
On the sign-in page, click **Forgot your password?**, enter your username or email address, and click **Reset Password**. As of v4.24.0, DomainMOD emails you a link that works once and expires after an hour. Open it and click **Reset Password**, and a new password is emailed to you.

For Administrators
------------------
**Requiring MFA:** In **Administration** -> **System Settings**, under **Set Up MFA**, turn on **Require MFA for All Users**, then click **Update MFA Setting**. You need MFA on for your own account first. Users who don't have it on are signed out, and until they set it up, they can only change their password and set up MFA.

**Resetting a user's MFA:** If a user loses their authenticator app and their recovery codes, open **Administration** -> **Users**, edit the user, tick **Reset this user's MFA**, and click **Reset MFA**. Their other sessions are signed out, and they set it up again at their next sign-in (or under **Settings** if MFA isn't required). Another administrator can't reset the account with the username admin, so keep its recovery codes especially safe. The Users list shows who has MFA on, and users are emailed when their MFA is turned on, turned off, or reset.

**Encrypting MFA secrets:** By default, each user's MFA secret is stored in the database without encryption, so a database backup includes it. To encrypt them, set `$secret_key` in `/_includes/config.inc.php` to a long random value (`openssl rand -hex 32` or `php -r 'echo bin2hex(random_bytes(32)), "\n";'` makes one), ideally when you install, before anyone turns on MFA, as described in `config.SAMPLE.inc.php` (Docker installs use the `DOMAINMOD_SECRET_KEY` variable). Secrets saved before the key was set are encrypted the next time each user signs in with a code from their authenticator app. The key isn't in DomainMOD's backups, so keep it safe and use the same value when you move or restore your installation. If it's lost or changed, users with MFA on need a recovery code or an administrator's reset to sign in. **Set Up MFA** shows whether a key is set.

What DomainMOD Sends
--------------------
Your portfolio stays in your own self-hosted database. DomainMOD only contacts an outside service when a feature needs it, and this list covers each one.

- **Your registrars' APIs:** when DomainMOD supports a registrar's API and the registrar account has its API details filled in, the Domain Queue, the **Refresh** button, and the **Refresh Domains** task send that account's credentials to the registrar's API, to list the account's domains or to look up each domain by name.
- **RDAP and WHOIS:** for domains without an API, the same features send each domain name to its registry's RDAP server (and to the registrar's RDAP server when the registry's record links to it), or to its WHOIS server when the TLD has no RDAP server. A refresh does the same when the registrar's API doesn't return a domain's details, and the **Check Watch List** task and each watched domain's **Check Now** button use RDAP and WHOIS for every lookup they make, since the Watch List only uses public data. When the **Refresh** button or the **Refresh Domains** task uses a registrar's API, it also sends the domain name to its registry's RDAP server (and to the registrar's RDAP server when the registry's record has no statuses and links to it), to read the domain's statuses, such as its transfer lock. To find those servers, DomainMOD downloads IANA's list of RDAP servers about once a week, and asks IANA's root zone database for a TLD's WHOIS server, sending only the TLD.
- **Live DNS:** at the end of a refresh, DomainMOD looks up each domain's name servers, addresses, and mail servers, and when the Domain Queue adds a domain, it looks up the domain's IP address and that address's reverse DNS name, all through your server's own DNS resolver.
- **SSL certificates:** the SSL Queue, the Domain Queue's SSL certificate import, each certificate's **Refresh** button, and the **Refresh SSL Certificates** and **Find Missing SSL Certificates** tasks look up each site's address through your server's own DNS resolver, connect to it on port 443, giving its hostname in the TLS handshake as a browser does, and read the certificate it serves. Nothing else is sent.
- **Currency rates:** the **Update Conversion Rates** task, and any page that needs a rate it doesn't have yet, fetch exchange rates from the Free Currency Rates API through cdn.jsdelivr.net, sending only the currency code.
- **New versions:** the **Check For New Version** task, each sign-in while that task is on, and the **Check Now** button on **Administration** -> **Upgrade** read DomainMOD's version.txt file from GitHub (raw.githubusercontent.com). Nothing else is sent. As of v4.28.0, turning the task off stops the sign-in check too. With the task off, DomainMOD checks GitHub for a new version only when you press **Check Now** or run the task yourself with **Run Now** in **Administration** -> **Task Scheduler**.
- **Installation and upgrade notices:** after an installation or upgrade, the next sign-in tells domainmod.org, sending only the event, the version (the old and new ones for an upgrade), and the installation type (such as Docker). DomainMOD deletes its own record of each notice just before sending it, and doesn't send it again if domainmod.org can't be reached. The v4.28.0 upgrade also deletes the records earlier versions kept after sending, and removes the IP address, user agent, and language from any still waiting to be sent. For each notice, domainmod.org keeps the event, the versions, the installation type, and when it recorded the notice, but no IP address. To limit floods of fake notices, it also adds a scrambled network tag, made with a key that changes daily, and normally deletes the tag within about three hours (later only if the hourly cleanup fails). Separately, it counts notices per country, worked out from the connection, with nothing else stored alongside the count.
- **Email:** expiration emails (which list your upcoming renewals), password resets, and MFA notices go through the SMTP server set in **Administration** -> **System Settings**, or through your server's own mail system when none is set.
- **Data Warehouse:** each build connects to the WHM servers you've added, using the credentials you saved for them, and reads their accounts, DNS zones, and records.
- **Remote IP Address:** on **Administration** -> **System Information**, clicking **Look up** asks ipify (api.ipify.org) for your server's public IP address. It's never looked up otherwise.

As of v4.28.0, **Refresh Domains** and **Refresh SSL Certificates** are on by default in new installations, and the upgrade to v4.28.0 turns on **Refresh SSL Certificates** as well. **Find Missing SSL Certificates** stays off until you turn it on. You can turn off any task in **Administration** -> **Task Scheduler**.
