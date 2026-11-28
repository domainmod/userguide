The Reporting page (**Reporting** on the main menu) has reports for your domains, hosting services, and SSL certificates. Most reports can be exported as a CSV file.

Costs in other currencies are converted with saved conversion rates. The daily **Update Conversion Rates** task updates them while it's turned on and the [Task Scheduler](administration.md#task-scheduler) is running. To update your own rates now, click **Update Conversion Rates** under **Maintenance** on the main menu. Read-only users don't see the **Maintenance** menu.

The Reports
-----------
- **Needs Attention**: **At-Risk Renewals**, which shows what's overdue or needs attention in the next 30 days, as well as hosting renewals to confirm, plus **Potential Problems** in the [Data Warehouse](data-warehouse.md).
- **Renewals**: the **Renewal Calendar**, which shows what renews on each day, and **Upcoming Renewals**, which shows what renewals will cost, month by month.
- **Costs**:
    - **Total Costs**: your costs grouped by things such as category, IP address, month, or owner.
    - **Registrar and Provider Fees**: the fees in use, and any that are missing. An **In Use** / **All Fees** switch shows every fee you've entered instead.
    - **Price Comparisons**: the cheapest registrar for each TLD and the cheapest provider for each SSL certificate type, with potential savings, from the fees you've entered. Only registrars with at least one of your live domains and SSL providers with at least one of your live SSL certificates are compared.

As of v4.28.0, the Renewal Calendar, Upcoming Renewals, Total Costs, Registrar and Provider Fees, and At-Risk Renewals cards each list **Domains**, **Hosting Services**, and **SSL Certificates**, with **All** first on the Renewal Calendar and Total Costs, which can show every type together. Each of these reports has a switch at the top for moving to another type (on the fees reports, it keeps the **In Use** or **All Fees** view), and on the cost reports, the **Group By** menu and the date range apply as soon as you change them.

As of v4.28.0, the cards also show figures, so you can see whether a report needs opening: how many items each At-Risk report lists, how many missing fees each Registrar and Provider Fees report lists, what renews in the next 30 days and what it will cost, each cost report's yearly total, and each price comparison's potential yearly saving. A figure matches the report it opens, and **None** means its count or total is zero. When nothing is at risk, **Needs Attention** says so.

As of v4.28.0, SSL Price Comparison also has a **Potential Savings** table, as TLD Price Comparison does, listing each SSL certificate that would cost less a year at the cheapest other provider you have a fee for with its certificate type, and how much it would save. It compares renewal fees plus any other fees, and leaves out the initial fee for a new certificate at another provider.

Each At-Risk report also says how its tiles overlap, since one item can have more than one reason, and an **Expiring in 3 Days** tile and badge mark what's due within 3 days. The At-Risk Renewals card shows that count too, such as "3 at risk, 1 within 3 days". The Domains and Hosting Services reports also count the items that renew as normal in the same 30 days, with a link to Upcoming Renewals.

As of v4.28.0, the cost reports also show each group's share of the total, in a **% of Total** column and in the chart, except when they're grouped by month, or when Domain Costs is grouped by hosting service, since a domain can count under more than one service. The shares count only costs with a fee and a conversion rate, and since each one is rounded to one decimal place, they can add up to slightly more or less than 100%. If the total isn't above zero, or any group's cost is negative (such as a credit), the **% of Total** column shows `-`. In the All Costs chart, a group's tooltip can also show each type's share of that group, and, except when grouped by month, a **Share of Total** line with the group's share of the whole report. The TLD and SSL Price Comparisons' **Potential Savings** tables show each saving's **% Saved**.

As of v4.28.0, the cost reports say how many of the items they would include are left out because they have no fee, or because their fee's currency has no conversion rate, with a link to the missing fees. Users who can change data also get a link to **Update Conversion Rates** when the fee's currency still exists, and if it no longer exists, the report says to edit the fee. Except when a cost report is grouped by month, the counts in its table open lists that also show those items.

As of v4.27.0, the Reporting page includes the [hosting](hosting.md) reports. Hosting costs grouped by category, owner, provider, or service type are yearly figures, with each service's cost per billing term scaled to 12 months. Hosting costs grouped by month, Hosting Renewals, and the Renewal Calendar count each renewal's full cost when it's due instead. Cancelled services are left out.
