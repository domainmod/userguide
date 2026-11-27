The Reporting page (**Reporting** on the main menu) has reports for your domains, hosting services, and SSL certificates. Most reports can be exported as a CSV file.

Costs in other currencies are converted with saved conversion rates. The daily **Update Conversion Rates** task updates them while it's turned on and the [Task Scheduler](administration.md#task-scheduler) is running. To update your own rates now, click **Update Conversion Rates** under **Maintenance** on the main menu. Read-only users don't see the **Maintenance** menu.

The Reports
-----------
- **Renewals**: the **Renewal Calendar**, which shows what renews on each day, and **Upcoming Renewals**, which shows what renewals will cost, month by month.
- **Costs**:
    - **Total Costs**: your costs grouped by things such as category, IP address, month, or owner.
    - **Registrar and Provider Fees**: the fees in use, and any that are missing.
    - **Price Comparisons**: the cheapest registrar for each TLD, with possible savings, and the cheapest provider for each SSL certificate type, from the fees you've entered.
- **Needs Attention**: **At-Risk Renewals**, which shows what's overdue or needs attention in the next 30 days, as well as hosting renewals to confirm, plus **Potential Problems** in the [Data Warehouse](data-warehouse.md).

As of v4.28.0, the Renewal Calendar, Upcoming Renewals, Total Costs, Registrar and Provider Fees, and At-Risk Renewals cards each list **Domains**, **Hosting Services**, and **SSL Certificates**, with **All** first on the Renewal Calendar and Total Costs, which can show every type together. Each of these reports has a switch at the top for moving to another type, and on the cost reports, the **Group By** menu and the date range apply as soon as you change them.

As of v4.27.0, the Reporting page includes the [hosting](hosting.md) reports. Hosting costs grouped by category, owner, provider, or service type are yearly figures, with each service's cost per billing term scaled to 12 months. Hosting costs grouped by month, Hosting Renewals, and the Renewal Calendar count each renewal's full cost when it's due instead. Cancelled services are left out.
