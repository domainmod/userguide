Each user has their own settings. Click **Settings** on the main menu to find them.

User Profile
------------
Your name, email address, language, currency, and time zone, and whether you get the expiration emails for domains, hosting services, and SSL certificates.

As of v4.26.0, Arabic, Persian, and Urdu are shown with a full right-to-left layout.

As of v5.0.0, changing your currency looks up its conversion rates before anything is saved, with a time limit. If they can't all be looked up, or not in time, your other settings are saved, and your currency stays as it was, so try the change again in **Settings** -> **User Profile**. If you signed in with [single sign-on](single-sign-on.md) and also have a password, changing your email address asks for your **Current Password**, since password resets are sent to it.

Display Settings
----------------
How many items each list shows per page, which columns and custom fields the Domains, Hosting, and SSL Certificates pages show, whether inactive assets are shown, and whether the Dashboard shows the [Getting Started checklist](dashboard.md#the-getting-started-checklist). As of v5.0.0, the **Fee** column is on by default for new users on all three lists. It shows **No fee** for an item without a fee, and **No rate** for one whose fee's currency has no conversion rate, and the line under each list's totals counts them whether the column is on or off.

**Color Mode** sets how DomainMOD looks: **Light**, **Dark**, or **Auto**, which follows your system setting. You can also change it from the top bar. As of v4.26.0, new users start in Auto.

User Defaults
-------------
The assets that are chosen for you when you add a domain, hosting service, or SSL certificate, such as the registrar account, hosting account, or category.

Security
--------
Your password and multi-factor authentication. See [Security and MFA](security.md).

Installing DomainMOD as an App
------------------------------
As of v4.26.0, when you reach DomainMOD over HTTPS, you can install it as an app from your web browser (for example, with **Install** in the address bar or the browser's menu). It then opens in its own window, and shows an offline page when it can't reach your server.
