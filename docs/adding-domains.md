DomainMOD gives you a few options for adding your domains, so you should read through the below sections to determine which will work best for you.

!!! note
    Before adding your domains to DomainMOD you must first create some Assets. If you've just finished installing you should visit the [First Run](first-run.md) section, which will walk you through creating the Assets that are required to start using DomainMOD. Alternatively, you can use the [CSV Importer](csv-importer.md) to import all of your domain data without having to create any Assets first.

CSV Importer
------------
{!_csv-importer-shared.md!}

[Add domains using the CSV Importer &raquo;](csv-importer.md)

Domain Queue
------------
{!_domain-queue-shared.md!}

[Add domains using the Domain Queue &raquo;](domain-queue.md)

Bulk Updater
------------  
The Bulk Updater also allows you to supply a list of domains to be added, however you need to manually choose the options for the domains you're adding, and all of the domains will have the same settings. The Bulk Updater generally works best if you're adding a list of newly registered domains, since they will have the same expiry date and will generally have the same settings.

[Add domains using the Bulk Updater &raquo;](bulk-updater.md) 

Manually
--------
Domains can also be added one-by-one, which allows you to choose custom settings for each domain.

**Adding A Domain Manually**

1. Click on **Domains** on the main menu.

2. Click the **Add Domain** button on the Domains page.

3. Enter the Domain that you want to add.

4. Fill in all of the relevant details for the domain, such as the expiry date, registrar account, DNS profile, and so on. 

5. Click the **Add Domain** button.

That's it, your domain has been added to DomainMOD!

!!! note
    As of v5.0.0, if this registrar has no fee yet for the domain's TLD, the domain is added without one, and the notice after you add it links to adding the fee. Until the fee is added, the domain stays in the Domains list, saved without a cost, with **No fee** in the **Fee** column, and it's left out of cost totals. You can find the fees still to add in the **Missing Fees** section of **Reporting** -> **Registrar and Provider Fees** -> **Domains** (or **SSL Certificates**, for SSL certificates).
    
    If you don't care about keeping track of fees, an administrator who isn't read-only can use **Set All Missing Fees to 0** in that **Missing Fees** section. It gives each item without a fee the fee that already exists for its registrar and TLD (or provider and type) when there is one, so an item can get a real cost, and adds a fee of 0 only where none exists.

The Domains List
----------------
Click **Domains** on the main menu to see your domains. As of v5.0.0, besides filters such as **Registrar**, **TLD**, and **Status**, you can filter it by **Auto-Renewal**, **WHOIS Privacy**, **SSL Certificate** (whether the domain has a live certificate), and **Refresh Status** (**OK**, **Failing**, or **Never Refreshed**). The list shows the **Total Yearly Cost** and **Average Monthly Cost** of the domains your filters match, and the **Icons** legend under it says what each status icon means. **Raw List** opens their names as a plain list you can copy, and **Changes** opens the domains' [Change History](change-history.md).
