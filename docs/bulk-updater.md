The Bulk Updater allows you to add or modify multiple domains at the same time, whether it's a couple dozen or a couple thousand, all with a few clicks. Using the Bulk Updater is simple. It's just like adding or modifying a single domain, but instead of supplying one domain you supply a list of domains, and the Bulk Updater does the rest. As of v4.28.0, it can update SSL certificates too (see [SSL Certificates](#ssl-certificates)).

Usage
-----
For this example we're going to use the Bulk Updater to add domains. However, it can also be used to renew domains, change the status of the domains, change the category, DNS profile, and hosting services of the domains, and so on.

**Adding Domains Using The Bulk Updater**

1. Click on **Bulk Updater** on the main menu.

2. On the dropdown menu on the Bulk Updater page, choose **Add Domains**.

3. In the **Domains to add** text area, paste in a list of domains that you want to add, one domain per line.

4. Fill in all of the relevant details for the domain, such as the expiry date, registrar account, DNS profile, and so on. 

5. Click the **Add Domains** button.

That's all there is to it, you've just added some domains in bulk!

Finding Domains
---------------
As of v4.27.0, every action except **Add Domains** has a **Find a domain to add to the list** box above the list of domains. For **Update Custom Domain Field**, the box is on the second step, with the list. Type part of a domain name, then pick it from the results, which show each domain's status, to add it to the list as a new line. You can still type or paste domains straight into the list.

Changing Hosting Services
-------------------------
As of v4.28.0, a domain can be linked to up to 10 [hosting services](hosting.md), and three actions change them:

- **Add a Hosting Service** links every domain on the list to the service you choose, and keeps their other services. Use it to keep the services the domains already have.
- **Remove a Hosting Service** removes the service you choose from every domain on the list, and keeps their other services. Cancelled services can be removed too.
- **Change Hosting Services** gives every domain on the list exactly the services you choose, replacing the ones they had. Leave the menu empty to remove them all.

Cancelled services can't be added. **Change Hosting Services** lists them, but nothing is changed if you choose one that a domain on the list doesn't already have. Nothing is changed if adding a service would leave a domain with more than 10. **Add Domains** also has an optional **Hosting Services** menu.

Deleting Domains
----------------
As of v4.28.0, **Delete Domains** asks you to confirm first. After you click **Delete Domains**, nothing is deleted yet: a confirmation lists the domains and says how many will be deleted, and, when there are any, how many subdomains will be deleted with them and how many linked SSL certificates will be kept without a domain. Click the red **Delete** button (such as **Delete 3 Domains**) to delete them, or **Cancel** to go back with your list. If those counts change before you confirm, such as when a subdomain is added, nothing is deleted and a fresh confirmation shows, for you to check again. If a domain on the list has been deleted meanwhile, the form shows again, saying which one.

SSL Certificates
----------------
As of v4.28.0, the **Domains** / **SSL Certificates** switch at the top of the Bulk Updater page opens the SSL Certificates Bulk Updater, which changes many SSL certificates at the same time.

1. Click on **Bulk Updater** on the main menu, then **SSL Certificates**.

2. Choose the action, then click **Next Step**. For **Update Custom SSL Field**, choose the field too, and click **Next Step** again.

3. Paste the list of SSL certificates to update, one per line, and fill in the action's details, such as the new category or expiry date. Most actions also let you add a note, which goes at the top of each certificate's notes.

4. Click **Preview**. Nothing is changed yet. The preview lists every certificate that matched, with the line that matched it, and the lines that matched nothing.

5. Check the preview, then click **Apply**, or **Go Back** to change the list or the details. When deleting, the preview is your confirmation: click the red **Delete** button (such as **Delete 3 SSL Certificates**), or **Cancel**. When nothing on the list matched (or, for **Refresh from Each Site**, nothing can be checked), only **Go Back** (**Cancel** when deleting) is offered.

**How lines match:** a line matches every certificate whose **Host / Label** is the line, and every certificate linked to a domain whose name is the line. Matching ignores case, and a hostname matches whether it's typed in Unicode or punycode. A line has to match exactly: a domain never matches its subdomains, so `example.com` matches `www.example.com` only when that certificate is linked to the domain example.com.

**Limits:** a list can have up to 1,000 different lines and 100 KB of text, with each line up to 255 characters, and a list can match up to 1,000 certificates. A longer list, or one that matches more certificates, is refused, so split it, or use names that match fewer certificates, and update each part on its own.

**The preview:** a preview can be applied once, within 30 minutes. Apply changes only the certificates the preview listed, so a certificate that starts to match afterward isn't touched. If any of them, or what you chose (such as the category or account), has changed since the preview in a way that matters to the action, nothing is changed and a fresh preview shows, for you to check and apply again (or, if the form no longer passes its checks, such as a list that now goes over a limit, the form shows why). If what you chose has been deleted, you're asked to choose again.

**Actions:**

- **Add a Note:** adds the note at the top of each certificate's notes.
- **Renew SSL Certificates:** sets the new expiry date, marks the certificates Active, and adds a dated renewal line to their notes.
- **Mark as Active**, **Mark as Pending (Registration)**, **Mark as Pending (Renewal)**, **Mark as Pending (Other)**, and **Mark as Expired:** change the status.
- **Change Category**, **Change IP Address**, and **Change Expiry Date**.
- **Change SSL Provider Account:** changes the account, and with it the SSL provider and owner, and works out each certificate's fee again from the new provider and its type.
- **Change Certificate Type:** changes the type, and works out each certificate's fee again from its provider and the new type. When an account or type change leaves any certificates without a fee, DomainMOD says how many, since a certificate without a fee is saved without a cost and left out of cost totals until its fee is added. A certificate that keeps its provider and type keeps its fee.
- **Update Custom SSL Field:** choose the field, then enter its new value.
- **Refresh from Each Site:** makes the eligible certificates due for the **Refresh SSL Certificates** task, which reads them at its next runs (see [Refreshing an SSL Certificate](ssl-queue.md#refreshing-an-ssl-certificate)).
- **Delete SSL Certificates:** deletes the certificates, with their custom field data. It can't be undone.

Every change except **Refresh from Each Site** is recorded in the [Change History](change-history.md) as a Bulk Updater change.

As of v4.28.0, a category, IP address, or SSL provider account that an SSL certificate uses can't be deleted, so certificates don't end up pointing at one that's gone.
