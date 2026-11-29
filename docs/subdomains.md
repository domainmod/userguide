As of v5.0.0, DomainMOD keeps track of the subdomains of your domains, such as blog.example.com under example.com. Each subdomain has its own status (**Live** or **Inactive**), IP address, [hosting services](hosting.md), SSL certificates, and notes, and it uses its domain's category and owner. A hostname is never both a domain and a subdomain, so a name that's stored as one can't be added as the other.

Adding a Subdomain
------------------
1. Click **Subdomains** on the main menu.

2. Click the **Add a Subdomain** button.

3. Enter the full hostname in **Subdomain**, such as blog.example.com. Its domain has to be in DomainMOD already.

4. Choose its **IP Address** and any **Hosting Services** it uses, choose its **Status**, and add any **Notes**.

5. Click the **Continue** button. If the hostname is under more than one of your domains, choose the **Domain** it belongs to, then click the **Add Subdomain** button.

You can also add one from the domain's edit page. Its **Subdomains** section lists the domain's subdomains (the first 100 by name, and when there are more, a link opens them all in the Subdomains list), and its **Add a Subdomain** button opens a form where you can enter just the part before the domain, such as blog, then click **Add Subdomain**. If you add a domain whose name looks like a subdomain of a domain you already have, such as blog.example.com when example.com is in DomainMOD, Add Domain says so and offers **Add It as a Subdomain** instead.

The Subdomains List
-------------------
Click **Subdomains** on the main menu to see your subdomains. It lists the live ones to start with, and you can filter the list, copy the names with **Raw List**, and download it as a CSV file with **Export**. **Changes** opens the subdomains' [Change History](change-history.md).

Editing a Subdomain
-------------------
Click a subdomain's name to change its domain, name, IP address, hosting services, status, or notes, then click **Save**. If you rename it so it's no longer under its **Domain**, and the new name is under another domain you have, it moves to that domain (if that domain is in DomainMOD more than once, you choose which one). To delete a subdomain, click **Delete** beside **Delete this subdomain** in the **Danger Zone** at the bottom of the page, then click **Yes, Delete**. Deleting a domain deletes its subdomains too.

SSL Certificates
----------------
An SSL certificate can be linked to a subdomain on its add and edit pages. The [SSL Queue](ssl-queue.md) links a new certificate it adds for a subdomain to that subdomain, and the **Find Missing SSL Certificates** task checks live subdomains of live domains too, when they have no live SSL certificate linked to them. The SSL Certificates list shows each certificate's subdomain, and its **Keyword Search** filter matches it.

Changes to subdomains are recorded in the [Change History](change-history.md), and backups include them.
