Installation
------------
<h4>Which PHP database extensions does DomainMOD need?</h4>

DomainMOD needs both the PDO extension with its MariaDB/MySQL driver (`pdo_mysql`), which it uses for everyday work, and the MySQLi extension (`mysqli`), which it uses to restore a database backup. The old MySQL extension isn't supported. If the installer or the System Information page says either one is disabled, install and enable that module on your server.


<BR>Configuration
-----------------
<h4>Can I import my domains into DomainMOD using a CSV file?</h4>

Yes. As of v4.19, you can use the [CSV Importer](csv-importer.md) to import all of your domain data using a CSV template. You can also use the [Domain Queue](domain-queue.md) to import your domains automatically, either using your registrar's API (if it's [supported by DomainMOD](domain-queue.md#supported-registrars)) or by [adding them without an API](domain-queue.md#rdap).

<h4>Does DomainMOD support multiple languages?</h4>

Yes! As of v4.16.0 DomainMOD supports Arabic, Bengali, Chinese (Simplified), Chinese (Traditional), Dutch, English (CA), English (US), French, German, Hindi, Indonesian, Italian, Japanese, Korean, Marathi, Persian, Polish, Portuguese, Portuguese (BR), Russian, Spanish, Tamil, Telugu, Turkish, Urdu, and Vietnamese. If you speak one of these languages, you will probably be horrified at the quality of the current translations. This is because an automated translation service was used for this, but I hope the quality of the translations will improve greatly over time.

If you would like to help improve the translations, feel free to head over to our [translations page on GitHub](https://github.com/domainmod/translations).

<h4>Which domain registrar APIs does DomainMOD currently support?</h4>

DomainMOD currently supports Above.com, Cloudflare, DNSimple, DreamHost, Dynadot, eNom, Fabulous, Freenom (Reseller Accounts Only), Gandi, GoDaddy, Hostinger, Internet.bs, Name.com, NameBright, Namecheap, NameSilo, OpenSRS, OVH, Porkbun, ResellerClub, and SiteHost.

If your registrar isn't supported, you can still import your domains with the Domain Queue by [adding them without an API](domain-queue.md#rdap), which looks up their details using RDAP or WHOIS.


<BR>Usage
---------
<h4>How many domains can I manage with DomainMOD?</h4>

There's no set limit on the number of domains you can manage. It depends on your server hardware. As of v4.26.0, the Domains and SSL Certificates lists (and, as of v4.27.0, the Hosting list) load from the server one page at a time (up to 500 rows a page), and sort and search on the server too, so they stay quick even with tens of thousands of domains.


<h4>Can I use DomainMOD to sell domains?</h4>

The primary use for DomainMOD is to manage a large portfolio of domains, and it currently doesn't have any sales features, such as being able to host sales letter landing pages. This is something we're looking at implementing in a future version of DomainMOD.

If all you want to do is track the amount you sold a domain for, you can create a Custom Field, which will allow you to record the sales amount for your domains.


<h4>I don't need to keep track of the fees associated with my domains. Can I disable this feature?</h4>

As of v5.0.0, fees are optional. A domain or SSL certificate without a fee stays in its list with **No fee** in the **Fee** column, and it's left out of cost totals. You can turn the **Fee** column off in **Settings** -> **Display Settings**, and an administrator who isn't read-only can fill in the missing fees with **Set All Missing Fees to 0**, in the **Missing Fees** section of each **Registrar and Provider Fees** report, which covers that report's type (domains, SSL certificates, or hosting services). It gives each item without a fee the fee that already exists for its registrar and TLD (its provider and type for an SSL certificate, and its provider, service type, and billing term for a hosting service) when there is one, and adds a fee of 0 only where none exists. A hosting service whose billing term needs fixing is left as it is.


<h4>I noticed you can set the registration, transfer, and renewal prices for domains via their domain registrars, but can you set a purchase price for a specific domain? For example, if I purchase a domain from a 3rd party marketplace can I record this information in DomainMOD?</h4>

Although this is not a standard field, you can use [Custom Fields](administration.md#custom-fields) to keep track of the purchase price of your domains.


<h4>Is it possible to display the custom fields I've created on the main domain page as a column?</h4>

Yes. As of v4.13, you can choose which custom fields to show as columns in **Settings** -> **Display Settings**, and the same goes for the SSL Certificates page (and, as of v4.27.0, the Hosting page).


<a name="refresh"></a><h4>Are the domain expiration dates updated automatically?</h4> 

Yes. As of v5.0.0, the **Refresh Domains** task is on by default, so DomainMOD checks your live domains in the background once your [cron job](getting-started.md#cron-job) is running (an installation upgraded from an earlier version keeps the setting it had). You can also refresh a single domain whenever you like by clicking the **Refresh** button on its edit page. See [Refreshing Domains](refreshing-domains.md) for details. SSL certificates are kept up to date the same way, by the **Refresh SSL Certificates** task, which is on by default as of v5.0.0 (see [Refreshing an SSL Certificate](ssl-queue.md#refreshing-an-ssl-certificate)).

Expiration dates can also be updated one-by-one by editing the domain, or by using the [Bulk Updater](bulk-updater.md).


<a name="idn"></a><h4>Does DomainMOD support internationalized domain names (IDNs)?</h4>

Yes. As of v4.25.0, you can enter an internationalized domain name such as münchen.de in either its Unicode form or its punycode form (xn--mnchen-3ya.de), and DomainMOD stores it in its lowercase Unicode form, so searches match it whichever form you use. The one exception is a name with a character that the database can't store, such as an emoji, which is kept in punycode. This works everywhere you add domains, including the CSV Importer, the Bulk Updater, and the Domain Queue, and DomainMOD converts the domain back to punycode when it talks to registrar APIs and other servers.

When you upgrade to v4.25.0, any domains you've already stored in punycode are converted to Unicode (apart from the exception above). If this leaves two domains with the same name (for example, münchen.de and xn--mnchen-3ya.de), both are kept so that you can decide which one to keep.


<a name="registryapis"></a><h4>Do you plan to add API support for domain registries?</h4>

For API imports we've been trying to focus on actual registrars, since unlike registries they cover more than just one (or a few) domain extensions, and actual registrars are what most domainers use, which is who DomainMOD is primarily for. There are always exceptions to this of course, but in general this is the case.

Also, if we were to start adding API import support for registries this would open up a pretty big can of worms, since there are literally hundreds of registries that could be added. If we add one registrar we add support for all of the extensions that registrar has, whereas if we add support for a registry we only add support for a single extension (or in some cases a few extensions).

So although registry support may happen at *some* point, it's not currently very high on the priority list.


<h4>Is it possible to encrypt the data stored in DomainMOD?</h4>

Not all of it. As of v4.27.0, DomainMOD can encrypt each user's MFA secret if you set a secret key, and as of v5.0.0, the same key also encrypts every saved credential, such as registrar API keys and passwords (see [Encrypting Saved Credentials](security.md#encrypting-saved-credentials)). If your database is on another server, the connection to it can be encrypted too (see [Encrypted Database Connections](database-encryption.md)). The rest of the data in the database isn't encrypted, so keep the database and its backups safe.

For more information regarding the security of DomainMOD, please see [Security](getting-started.md#security) in the Getting Started section.
