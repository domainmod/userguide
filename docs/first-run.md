If you've just finished installing DomainMOD and are wondering how to start using it, this section is for you. We'll walk you through the first few steps you need to take with a new installation, and after completing the steps below you'll be ready to start adding your domains.

If you haven't installed DomainMOD yet, please see the [Getting Started](getting-started.md) section.

<a name="login"></a>Sign In
-------
The first thing you need to do is sign in to your new DomainMOD installation using the administrator username and password you chose during installation.

As of v5.0.0, once [single sign-on](single-sign-on.md) is set up, the sign-in page also shows a button with your provider's name, such as **Sign In With Okta**.

The admin account that gets created during installation has full control of your DomainMOD installation, so you should store the password in a safe place.

Once you've signed in, the Dashboard shows a [Getting Started checklist](dashboard.md#the-getting-started-checklist) that walks you through the main steps on this page. It checks off the setup steps as you complete them, and goes away once you've added your first domain, hosting service, or SSL certificate.

Check Your Settings
-------------------
Before you add anything, take a minute to check a few settings:

- **Your own settings:** in **Settings** -> **User Profile**, check your currency and time zone. The installer subscribes you to the expiration email, which reminds you about upcoming renewals, so turn it off there if you'd rather not get it. See [User Settings](user-settings.md).

- **System Settings:** in **Administration** -> **System Settings**, check the system email address, set up an SMTP server if your web server can't send email itself, and set **Expiration Days to Display**, the number of days of upcoming renewals the expiration email covers.

- **Task Scheduler:** once your [cron job](getting-started.md#cron-job) is running, look through the tasks in **Administration** -> **Task Scheduler**. **Refresh Domains** is on by default, and it checks your live domains' details, such as their expiry dates and DNS servers, and updates them when it finds changes. Turn it off there if you'd rather DomainMOD didn't contact registries and registrars on a schedule. **Refresh SSL Certificates** is on by default too, and keeps your SSL certificates' expiry dates current. **Find Missing SSL Certificates**, which adds your domains' SSL certificates that aren't in DomainMOD yet, is off until you turn it on. See the [Task Scheduler](administration.md#task-scheduler) section.

Assets
------
After you've signed in, you'll need to add a couple of pieces of information to the system before you can start adding your domains. We'll refer to these pieces of information as Assets, and they're the building blocks of DomainMOD. Assets include things like the domain registrars that you use, your domain registrar accounts, the categories you want to use for grouping similar domains, and so on.

Since every domain must have an owner and belong to a domain registrar and domain registrar account, these are the first Assets that you'll need to add to DomainMOD. The easiest way to proceed with the next steps is to think of one of your domain registrar accounts and use its details as you walk through the below sections. If you'll be adding your domains with the Domain Queue without an API, using RDAP or WHOIS, it can add your registrars and registrar accounts for you instead (see [Start Adding Domains](#start-adding-domains)).

Add An Owner
------------
Although recommended, adding an owner at this stage is optional. If you don't add one now you can use the default owner, "[no owner]" for the remaining steps on this page, and you can then go back later and edit the default owner.

The owner should be whoever owns the registrar account that you're going to add, whether it's an individual's name or a company name. 

1. Click on **Assets** on the main menu.

2. Under **Shared**, click **Account Owners**.

3. Click the **Add Owner** button.

4. Enter the Owner's Name. 

5. Click the **Add Owner** button.

Add A Domain Registrar
----------------------
1. Click on **Assets** on the main menu.

2. Under **Domains**, click **Domain Registrars**.

3. Click the **Add Registrar** button.

4. Enter the Registrar's Name. (Optional) Fill in the other fields on the page.

5. If you have access to this domain registrar's API you should select the registrar on the dropdown list in the **API Support** section.

6. Click the **Add Domain Registrar** button.

Add A Domain Registrar Account
------------------------------
1. Click on **Assets** on the main menu.

2. Under **Domains**, click **Domain Registrar Accounts**.

3. Click the **Add Registrar Account** button.

4. Choose the domain registrar and account owner that this registrar account belongs to, and enter the registrar account's username. (Optional) Fill in the other fields on the page.

    !!! danger "Warning"
        The registrar account password is stored in plain text in the database, and for security reasons we don't actually recommend saving it here, though we give you the option for your convenience.

5. If you have access to this registrar's API you can fill in your API access information in the **API Credentials** section. 

6. Click the **Add Registrar Account** button.

Domain Fees
-----------
Each domain's cost comes from its registrar's fee for its TLD. Fees are optional: a domain whose TLD has no fee at its registrar stays in the Domains list, shows **No fee** in the **Fee** column, and is left out of cost totals until you add one. The line under the list's totals says how many domains have no fee, and the fees still to add are listed in the **Missing Fees** section of **Reporting** -> **Registrar and Provider Fees** -> **Domains**. If you don't want to track costs, an administrator who isn't read-only can use **Set All Missing Fees to 0** there, under the table. It gives each domain without a fee its registrar's existing fee for the TLD when there is one, and adds a fee of 0 only where none exists.

Start Adding Domains
--------------------
Congratulations, once you've added these Assets (or chosen to let the Domain Queue add them), you're ready to [start adding your domains](adding-domains.md)!

If your registrar has an API that DomainMOD supports, the [Domain Queue](domain-queue.md) is usually the fastest way to add them, since it looks up each domain's details for you. It can also [add domains without an API](domain-queue.md#rdap), using public RDAP data (or WHOIS where there's no RDAP), and add their registrars and registrar accounts for you. The Domain Queue is processed by the Task Scheduler, so make sure your [cron job](getting-started.md#cron-job) is running first (if you installed DomainMOD using Docker, it already is). To track your hosting services as well, add their providers and accounts as described in [Creating Assets](creating-assets.md), then see [Hosting](hosting.md). For SSL certificates, the [SSL Queue](ssl-queue.md) reads each site's certificate and can add its provider and account for you.
