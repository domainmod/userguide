The Dashboard is the first page you see after signing in. It gives you an overview of your domains, hosting services, and SSL certificates, and what needs your attention.

The Dashboard Page
------------------
- **Totals**: how many domains, subdomains, hosting services, SSL certificates, and sold domains you have.
- **Needs Attention**: what needs looking at, such as at-risk domains and SSL certificates, hosting renewals waiting to be confirmed, and any domains, SSL certificates, or hosting services that have no fee, since they're left out of every cost total until they have one. The at-risk lines say what they're made of, such as how many are overdue or due within 3 days.
- **Coming Up**: the renewals due in the next 7 and 30 days, and within the **Expiration Days to Display** setting in **Administration** -> **System Settings** (60 by default), including overdue ones.
- **Pending**: how many domains, hosting services, and SSL certificates have each Pending status.
- **Renewal Costs, Next 12 Months**: a chart of what your renewals will cost each month. Click **Show the figures** to see them as a table.

Each number links to the list or report behind it. Administrators also see a warning here when the [Task Scheduler](administration.md#task-scheduler) has stopped running, and administrators who aren't read-only see one when some users' MFA secrets are encrypted but no [MFA key](security.md#for-administrators) is set.

Suggestions
-----------
As of v4.28.0, administrators who aren't read-only see the Dashboard's tips gathered in the **Suggestions** card, under any warnings, with a line for each tip. Click a tip to go where you act on it, click **More** under it to read the whole tip, or click **Hide** to hide it for good, for every administrator. Each tip also goes away once it's dealt with, and the card shows only while it has a tip. The tips are:

- **Turn on Refresh Domains**: if **Refresh Domains** was off when your installation was upgraded to v4.28.0. It links to the Task Scheduler, and goes away for good once the task is on.
- **Turn on Find Missing SSL Certificates**: on an installation upgraded to v4.28.0, while the new [Find Missing SSL Certificates](ssl-queue.md#finding-missing-ssl-certificates) task is off. It links to the Task Scheduler, and goes away for good once the task is on.
- **Set an MFA key**: while no [MFA key](security.md#for-administrators) is set and no MFA secret is encrypted. It links to **Administration** -> **MFA Key**.
- **Add the API Secret to Dynadot accounts**: while a Dynadot registrar account has an API Key but no API Secret, since that account still uses Dynadot's legacy API, which Dynadot plans to retire, likely in mid to late 2027. It links to **Registrar Accounts**, and goes away once every Dynadot account with an API Key has its API Secret. The Domain Queue's [API Notes](domain-queue.md#apinotes) say where to find it.

The Getting Started Checklist
-----------------------------
On a new installation, the Dashboard shows a Getting Started checklist, which walks you through adding your registrar, your registrar account, your fees, and your domains. Administrators also get a step for setting up the [cron job](getting-started.md#cron-job). Each step ticks itself off as you go, and the checklist goes away once you've added your first domain, hosting service, or SSL certificate.

If you'd rather not see it, click **Hide this checklist**. You can turn it back on in **Settings** -> **Display Settings**.
