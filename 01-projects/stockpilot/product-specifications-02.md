7.5 Daily report automation
At the configured reporting time:
Retrieve the day's business transactions.
Calculate sales revenue.
Calculate cost of goods sold.
Calculate expenses.
Calculate gross and net operating results using clearly defined assumptions.
Summarise customer activity.
Summarise inventory changes.
Generate the report.
Send it to the owner and authorised recipients.

7.6 Important automation principle
n8n should orchestrate workflows, not serve as the permanent source of financial truth.
All critical financial calculations and inventory updates must be performed and validated by the backend and database.

---
8. FINANCIAL CALCULATION RULES
Financial accuracy is one of StockPilot's most important requirements.
The system must distinguish sales revenue, payments received, expenses, inventory costs and profit.

8.1 Inventory balance
Closing stock quantity:
Opening stock + Stock received + Customer returns - Units sold - Damaged stock - Other authorised reductions.

8.2 Sales revenue
Gross sales value:
Quantity sold × Unit selling price.
Net sales revenue:
Gross sales value - Discounts - Sales returns and allowances.

8.3 Cost of goods sold
Cost of goods sold represents the cost assigned to products actually sold.
Initial costing policy: use a documented weighted-average costing method for interchangeable units of the same product or variant.
Weighted-average unit cost:
Total available inventory cost ÷ Total available inventory quantity.
Cost of goods sold:
Quantity sold × Applicable unit cost.
The system must preserve historical cost information and never retroactively change completed transaction costs without an authorised adjustment.

8.4 Gross profit
Gross profit:
Net sales revenue - Cost of goods sold.
8.5 Operating expenses
Examples:
Rent.
Transportation.
Electricity.
Advertising.
Salaries.
Delivery.
Packaging.
Repairs.

8.6 Net operating result
Net operating result:
Gross profit - Operating expenses.
This is a management calculation and may require additional accounting adjustments before it can be treated as formal net profit.

8.7 Cash-flow calculations
Money received and money spent must be tracked separately from sales and profit.
Closing cash balance:
Opening cash balance + Cash inflows - Cash outflows.
The system must not assume that every sale has been paid for.

8.8 Outstanding balances
Outstanding balance:
Total amount due - Payments received - Applicable credits.
The system must support partial payments and outstanding customer balances.

8.9 Returns and refunds
A return must create an appropriate transaction reversal or adjustment.
Returned products should only increase available inventory after their condition and restocking status have been confirmed.

8.10 Financial reporting rules
Every financial report must specify its reporting period.
Revenue must not be confused with cash received.
Gross profit must not be confused with net profit.
Stock valuation must use a consistent costing method.
Unpaid sales must be identified.
Expenses must not be counted twice.
Reversed transactions must be excluded or correctly represented in reports.
Financial values should use appropriate currency precision and avoid floating-point calculation errors.

---
9. SECURITY AND PERMISSIONS
StockPilot will process commercially sensitive information and customer data.
Security must be included in the initial architecture.

9.1 User roles
Business owner
Full business access.
Invite and remove employees.
Manage permissions.
View all reports.
Approve sensitive adjustments.
Manage subscriptions.
Manager
Record stock.
Record sales.
Record expenses.
View permitted reports.
Manage authorised salespeople.
Salesperson
Record sales.
Check permitted inventory information.
View their own sales activity.
Cannot change business ownership or subscription settings.
Cannot access restricted financial reports.

9.2 Security requirements
The system must:
Verify every user's WhatsApp identity.
Confirm business membership before allowing access.
Prevent access to another business's records.
Use secure authentication for sensitive actions.
Encrypt data in transit and at rest.
Securely store API keys and credentials.
Restrict access to uploaded receipts.
Maintain audit logs.
Provide secure backups.
Support employee access revocation.
Protect against duplicate webhook events.
Apply rate limits and abuse protection.

9.3 Data privacy
The product should comply with applicable Nigerian data protection requirements, including the Nigeria Data Protection Act.
It should:
Explain what data is collected.
Collect only necessary information.
Obtain appropriate consent.
Restrict access to customer information.
Establish data retention and deletion procedures.
Protect uploaded receipts and documents.
Provide a privacy policy and terms of service.

9.4 Record integrity
Completed transactions should not simply be erased.
Corrections should be represented through traceable reversals or adjustments, preserving the original record and identifying who made the correction.

---
10. MVP SCOPE
The MVP is the Minimum Viable Product: the smallest reliable version of StockPilot that can solve a real business problem and be tested by real users.
The objective is not to build every proposed feature immediately.

10.1 MVP features
Business registration
Register a business.
Capture business name and category.
Create owner account.
Inventory
Add products.
Record quantities.
Record cost and selling prices.
View available stock.
Record stock additions.
Sales
Record product sales through text.
Calculate sales totals.
Update inventory.
Preserve transaction history.
Customers
Register customers.
Identify repeat customers.
Maintain purchase histories.
Expenses
Record expenses.
Categorise expenses.
Retrieve expense history.
Reporting
Daily sales summary.
Monthly sales summary.
Inventory summary.
Expense summary.
Basic profit calculation.
Exporting
Excel export.
PDF export.
WhatsApp interaction
Text-based commands.
Natural-language understanding.
Confirmation before sensitive operations.

10.2 Features to introduce after the initial MVP
Receipt image recognition.
Voice-note processing.
Stock-list image recognition.
Staff invitations and permissions.
Scheduled daily reports.
Low-stock notifications.
Subscription and payment management.

10.3 MVP success criteria
The initial pilot should demonstrate that:
A business can register without technical assistance.
A user can add products and stock.
A user can record a sale through WhatsApp.
Inventory updates correctly.
The system preserves transaction history.
Repeat customers are recognised reliably.
Expenses can be recorded and retrieved.
Reports match the underlying transaction records.
Data belonging to different businesses remains isolated.
Users can understand the interaction without accounting expertise.
The MVP must pass transaction accuracy and security tests before public launch.

---
11. FUTURE FEATURES
After the MVP has been tested and validated, StockPilot can expand into a more comprehensive business management platform.

11.1 Advanced inventory
Multiple branches.
Stock transfers.
Supplier management.
Purchase orders.
Barcode scanning.
Product batch tracking.
Advanced product variants.
Expiry-date tracking where relevant.

11.2 Advanced sales
Salesperson performance.
Customer credit management.
Returns and exchanges.
Discounts and promotional campaigns.
Multiple sales channels.
POS and bank reconciliation integrations.

11.3 Advanced customer management
Customer segmentation.
Customer lifetime value estimates.
Purchase frequency.
Customer retention analysis.
Automated follow-up reminders.
Customer loyalty programmes.

11.4 Advanced business intelligence
Revenue trends.
Product performance.
Inventory turnover.
Profitability by product.
Expense trends.
Customer acquisition and retention.
Sales forecasting.
Cash-flow forecasting.

11.5 Business expansion and investment readiness
StockPilot should eventually help businesses generate structured historical records that can support:
Loan applications.
Business partnership discussions.
Investor presentations.
Expansion planning.
Financial performance reviews.
Management reporting.
These reports should be clearly identified as management records, not independently audited financial statements.

11.6 Geographic expansion
After establishing the Nigerian market, the product may expand into other African markets.
This will require:
Multiple currencies.
Local payment integrations.
Country-specific tax settings.
Regional messaging support.
Local regulatory compliance.

---
12. MONETISATION MODEL
StockPilot will operate on a subscription-based business model.
The objective is to keep the entry price accessible while ensuring the business can sustainably cover operating costs.

12.1 Free trial
New businesses should receive an introductory free trial of 30–60 days.
The trial should provide enough access for business owners to understand the product's value.
Trial users should receive reminders before the trial ends.

12.2 Proposed pricing
These are initial pricing hypotheses to test with users.
Starter Plan — ₦500/month
Basic inventory management.
Sales recording.
Customer history.
Expense recording.
Basic daily and monthly reports.
Reasonable usage limits.
Growth Plan — ₦1,000–₦1,500/month
More AI-assisted receipt processing.
Voice-note processing.
Excel and PDF exports.
Additional reports.
More generous usage limits.
Business Plan — To be determined
Multiple employees.
Advanced permissions.
Multiple branches.
Advanced reporting.
Higher usage limits.
Priority support.
Actual pricing must be validated against infrastructure, AI, WhatsApp and support costs.

12.3 Payment methods
The system should support:
Manual subscription payments.
Automatic renewal with explicit consent.
Payment confirmation.
Renewal receipts.
Subscription status tracking.
Payment failure notifications.
Potential payment providers include Paystack and Flutterwave.

12.4 Renewal reminders
Suggested reminder schedule:
Seven days before expiry.
Three days before expiry.
On the expiry date.
Additional reminders during any defined grace period.

12.5 Subscription controls
Users should be able to:
View subscription status.
View expiry date.
Renew manually.
Enable or disable automatic renewal.
Cancel recurring payments.
View payment history.
The system should provide a reasonable grace period before restricting paid features.

12.6 Revenue model principles
Keep entry-level pricing affordable.
Apply transparent usage limits.
Avoid unexpected deductions.
Provide clear subscription terms.
Do not charge users for failed processing.
Ensure the business remains financially sustainable.

---
13. PRODUCT SUCCESS METRICS
StockPilot should measure more than the number of registered users.
Important performance indicators include:
Adoption
Number of registered businesses.
Number of active businesses.
Percentage of users completing onboarding.
Percentage of trial users converting to paid plans.
Usage
Transactions recorded per business.
Products registered.
Daily active businesses.
Number of employees using the system.
Accuracy
Inventory reconciliation accuracy.
Receipt extraction accuracy.
Duplicate transaction rate.
Failed transaction rate.
Financial report consistency.
Retention
Monthly active business retention.
Subscription renewal rate.
Customer churn.
Frequency of repeat usage.
Business value
Time saved on recordkeeping.
Reduction in inventory discrepancies.
Percentage of transactions properly documented.
Percentage of businesses generating monthly reports.

---
14. INITIAL DEVELOPMENT PRIORITIES
The project should be developed in the following order:
Finalise product requirements.
Design the database.
Design the WhatsApp interaction flows.
Establish backend architecture.
Connect the WhatsApp Business Platform.
Build business registration.
Build inventory management.
Build sales processing.
Build customer management.
Build expense recording.
Build reporting and exports.

Add AI-powered receipt and voice processing.
Add team management.
Add subscriptions.
Conduct security, usability and financial accuracy testing.
Launch a controlled pilot.
Each stage must produce a working and testable result before we move to the next major stage.

---
15. FINAL PRODUCT DEFINITION
StockPilot is an AI-powered WhatsApp business management assistant designed to help small and growing retail businesses maintain accurate records of inventory, sales, expenses, customers and financial performance.

By combining conversational AI, workflow automation and a reliable business database, StockPilot aims to make organised business management accessible without requiring users to adopt complicated software.

Its long-term purpose is not merely to count products or record sales.
It is to help businesses build reliable operational and financial histories that can support better decisions, sustainable growth and future expansion.
Product philosophy: Every business transaction should leave a useful record. Every business owner should have access to their business history.

---
Document status: Initial product specification.
Next milestone: Database schema and system architecture design.
Important: Requirements and pricing remain subject to validation through interviews and pilot testing with actual business owners.