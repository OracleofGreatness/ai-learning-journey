STOCKPILOT

Product Requirements Document (PRD)

Document version: 1.0
Project status: Concept and product planning
Initial target market: Nigeria
Primary platform: WhatsApp
Product category: AI-powered inventory, sales and small-business management assistant
Working product name: StockPilot (subject to change)

---

1. PRODUCT VISION

1.1 Vision statement

To make proper business recordkeeping, inventory management and financial reporting accessible to every small and growing business through a simple WhatsApp-based AI assistant.

StockPilot aims to eliminate the dependence on paper notebooks, memory and scattered transaction records by giving business owners an easy way to document their stock, sales, expenses, customers and business performance.

The long-term vision is to help informal and small businesses develop reliable financial and operational histories that can support business growth, expansion, financial planning, loan applications and future investment opportunities.

1.2 Mission

To simplify business management by allowing entrepreneurs to record and retrieve important business information through ordinary WhatsApp messages, voice notes, images and documents.

1.3 Core product promise

A business owner should be able to manage essential business records without needing accounting expertise or complicated software.

StockPilot should make it possible to:

- Record new stock.
- Track products sold.
- Monitor remaining inventory.
- Record expenses.
- Maintain customer purchase histories.
- Identify repeat customers.
- Monitor business revenue and profitability.
- Generate daily, monthly and yearly reports.
- Export business records into Excel, CSV and PDF.
- Manage authorised employees and salespeople.

1.4 Product principles

1. Simplicity: Business owners should not need technical knowledge to use the product.
2. Accuracy: Financial and inventory calculations must be handled by reliable software rules, not AI guesses.
3. Accountability: Every transaction and adjustment must have a traceable history.
4. Accessibility: Users should be able to interact through text, voice notes, pictures and supported documents.
5. Security: Every business must have private and protected records.
6. Affordability: Pricing should be accessible to small businesses.
7. Scalability: The platform should support businesses with one owner, multiple employees and eventually multiple branches.

---

2. PROBLEM STATEMENT

2.1 The problem

Many small and medium-sized retail businesses still manage their operations through paper notebooks, handwritten receipts, spreadsheets, WhatsApp conversations and personal memory.

Businesses that sell clothes, shoes, glasses, wristwatches, phones, electronics and other consumer products frequently encounter the following problems:

Inventory management problems

- Difficulty recording new stock received.
- Inconsistent documentation of product quantities and purchase prices.
- Manual subtraction of products sold.
- Difficulty identifying missing, damaged or unaccounted-for stock.
- Poor visibility into available inventory.

Financial recordkeeping problems

- Sales records scattered across different sources.
- Incomplete documentation of money received.
- Difficulty tracking business expenses.
- Confusion between sales revenue, cash received and actual profit.
- Difficulty reconciling POS receipts, bank transfers and cash transactions.

Customer management problems

- No central record of customers.
- Difficulty identifying repeat customers.
- Limited understanding of customer purchasing behaviour.
- Inability to measure customer acquisition and retention.

Business reporting problems

- Difficulty preparing monthly and annual reports.
- No reliable historical record of business performance.
- Difficulty presenting financial information to investors, lenders or business partners.
- Limited data for making informed expansion decisions.

Team management problems

- Business owners struggle to monitor transactions recorded by different salespeople.
- Staff members may maintain separate notebooks.
- Poor accountability when stock or money goes missing.

2.2 Proposed solution

StockPilot will provide a WhatsApp-based business management assistant that allows entrepreneurs to record and retrieve their business information through natural conversation.

The system will combine:

- WhatsApp messaging.
- AI-powered information extraction.
- Inventory management.
- Transaction processing.
- Customer relationship management.
- Expense tracking.
- Financial reporting.
- Team management.
- Exportable business records.

The objective is to transform everyday business activities into structured, searchable and reliable business records.

2.3 Expected outcomes

StockPilot should help businesses:

- Reduce manual bookkeeping.
- Improve inventory accuracy.
- Maintain transaction histories.
- Understand revenue and expenses.
- Identify repeat customers.
- Improve accountability.
- Make better business decisions.
- Prepare organised records for future growth.

---

3. TARGET USERS AND USE CASES

3.1 Primary target users

StockPilot will initially target Nigerian retail businesses that sell physical products.

Examples include:

1. Clothing and fashion retailers.
2. Shoe sellers.
3. Wristwatch sellers.
4. Eyeglasses and optical accessory retailers.
5. Mobile phone sellers.
6. Laptop and electronics retailers.
7. Cosmetics and beauty product sellers.
8. Bags and accessories retailers.
9. Household goods retailers.
10. Small supermarkets and general merchandise stores.

3.2 User categories

A. Solo business owners

Individuals who manage their own inventory, sales, customers and expenses.

Needs:

- Simple stock recording.
- Quick sales recording.
- Expense documentation.
- Daily business summaries.
- Monthly and yearly reports.

B. Small businesses with salespeople

Businesses with employees who help sell products and record transactions.

Needs:

- Multiple authorised users.
- Individual salesperson identification.
- Transaction accountability.
- Restricted employee permissions.
- Centralised inventory and financial records.

C. Growing businesses

Businesses with larger inventories, multiple sales channels or branches.

Needs:

- Advanced reporting.
- Supplier records.
- Multiple branches.
- Stock transfers.
- Sales performance analysis.
- Business expansion records.

3.3 Main use cases

User activity| Expected StockPilot response
Register a business| Creates a business profile.
Add new stock| Records products, quantities and prices.
Send a stock-list image| Extracts and presents information for confirmation.
Record a sale| Creates a transaction and updates inventory.
Forward a receipt| Extracts available transaction information and requests missing details.
Record an expense| Saves the amount, category, date and description.
Ask about inventory| Returns available product quantities.
Ask about customers| Retrieves customer and purchase information.
Request a report| Generates the requested business summary.
Invite a salesperson| Sends an authorisation invitation.
Renew subscription| Provides a payment and renewal process.

---

4. FUNCTIONAL REQUIREMENTS

Functional requirements describe what the software must actually do.

4.1 Business registration

The system must:

- Allow a new business owner to register through WhatsApp.
- Collect business name and business category.
- Collect owner identification through their WhatsApp number.
- Set the business's currency, defaulting to Nigerian naira.
- Record the business's preferred timezone.
- Create an isolated business account.
- Provide an onboarding guide.

4.2 Inventory management

The system must allow users to:

- Add new products.
- Record product names and descriptions.
- Record quantities received.
- Record cost price per unit.
- Record selling price per unit.
- Record stock addition dates.
- Organise products into categories.
- Record product variants such as size, colour and model.
- View current stock.
- View previous stock additions.
- Record damaged, missing or returned products.
- Adjust stock with a reason and audit record.
- Receive low-stock alerts.

Each stock addition must be stored as a separate stock movement.

4.3 Sales management

The system must:

- Record products sold.
- Record quantities sold.
- Record unit selling prices.
- Calculate total sales value.
- Record discounts.
- Record payment methods.
- Support full and partial payments.
- Support outstanding balances.
- Identify the salesperson responsible.
- Update inventory after a confirmed sale.
- Preserve every transaction.
- Support transaction corrections and reversals.

___________________________________

4.4 Flexible Pricing and Negotiated Sales

StockPilot must support businesses whose products do not have fixed selling prices.

Some businesses determine their final selling prices through negotiations with customers, product demand, purchase quantities, customer relationships and prevailing market conditions.

The system must accommodate both fixed-price and flexible-pricing business models.

Supported pricing models

1. Fixed pricing: A product has one defined selling price.
2. Negotiable pricing: The seller and buyer agree on the final selling price.
3. Price-range pricing: The seller defines an expected or acceptable price range.
4. Quote-based pricing: The seller determines the price for each order or customer.

Pricing requirements

The system must allow authorised users to:

- Select a pricing model for each product or product variant.
- Record an advertised or reference price.
- Define a minimum acceptable price where applicable.
- Define a maximum expected price where applicable.
- Enter the actual agreed selling price when recording a sale.
- Record discounts and negotiated price adjustments.
- Record the salesperson responsible for the negotiation.
- Identify sales completed below a configured minimum price.
- Require additional authorisation where the business has configured such restrictions.

Negotiated sales processing

When a user records a sale involving a negotiable product, StockPilot must request or extract the actual agreed selling price.

The system must calculate the transaction using that agreed price rather than automatically applying the product's reference price.

The final agreed selling price must be preserved in the sale-item record.

Pricing safeguards

- StockPilot must never assume that an advertised price is the actual transaction price.
- The system must not automatically reject a negotiated price unless the business has configured an applicable restriction.
- Any authorised sale below a configured minimum price must be traceable.
- Historical transaction prices must not change when a product's pricing settings are updated.
- Reports must use actual completed transaction prices.
- AI must not independently decide or invent the final price.

Pricing analytics

StockPilot should eventually provide:

- Average selling price per product.
- Highest and lowest recorded selling prices.
- Average discount or price reduction.
- Profitability by actual selling price.
- Comparison between reference prices and actual selling prices.
- Analysis of how negotiated prices affect business profitability.

4.5 Sales Management

Sales management must support fixed-price and negotiated-price transactions, partial payments, outstanding balances, returns and transaction corrections.

______________________________________

4.4 Receipt processing

The system should support forwarded receipts and receipt images.

It must attempt to extract:

- Customer name, where available.
- Transaction amount.
- Transaction date.
- Payment method.
- Transaction reference.
- Product names, where available.
- Product quantities, where available.

If product information is missing, the bot must ask the business owner to supply it.

The system must never assume that a payment receipt automatically identifies the products purchased.

It must also detect likely duplicate receipts and prevent duplicate transaction recording.

4.5 Customer management

The system must:

- Create customer profiles.
- Identify customers using reliable identifiers, preferably phone numbers.
- Preserve customer purchase histories.
- Record the first purchase date.
- Record the most recent purchase date.
- Count completed purchases.
- Identify new and repeat customers.
- Allow authorised users to retrieve customer histories.

Customer identification should not rely on names alone.

4.6 Expense management

The system must allow users to record:

- Expense amount.
- Expense category.
- Expense description.
- Date of expense.
- Payment method.
- Person responsible.
- Supporting receipt, where available.

Initial expense categories should include transportation, rent, electricity, delivery, salaries, advertising, packaging, repairs and miscellaneous expenses.

4.7 Reporting

The system must generate:

- Daily sales reports.
- Weekly sales reports.
- Monthly sales reports.
- Yearly sales reports.
- Inventory reports.
- Expense reports.
- Customer reports.
- Profit and loss summaries.
- Cash-flow summaries.
- Stock movement histories.

4.8 Exporting records

The system must support:

- Excel workbook exports (.xlsx).
- CSV exports (.csv).
- PDF reports (.pdf).

Users should be able to request reports by date range, product category and other available filters.

4.9 Team management

The system must allow business owners to:

- Invite employees using WhatsApp numbers.
- Assign user roles.
- Revoke access.
- View employee activity.
- Identify who recorded each transaction.

4.10 Notifications

The system should support:

- Daily business summaries.
- Low-stock notifications.
- Subscription reminders.
- Payment confirmations.
- Important inventory alerts.

The default daily report delivery time should be 10 PM in the business's configured timezone.

Scheduled WhatsApp messages must comply with WhatsApp Business Platform messaging policies, including template requirements outside the applicable customer-service window.

---

5. WHATSAPP CONVERSATION DESIGNS

The WhatsApp experience must feel like an ordinary conversation with an intelligent business assistant.

Users should not have to memorise technical commands.

5.1 Business registration

Example:

StockPilot: Welcome! I can help you manage your inventory, sales, customers and business expenses.

What is your business name?

User: Prime Collections.

StockPilot: What products do you sell?

User: Clothes, shoes and wristwatches.

StockPilot: Excellent. Your business profile has been created.

Let's add your first stock.

5.2 Adding stock

User: I received 20 wristwatches today. Each one cost me ₦8,000. I want to sell them for ₦12,000.

StockPilot: Here's what I understood:

- Product: Wristwatch.
- Quantity received: 20.
- Cost per unit: ₦8,000.
- Selling price: ₦12,000.
- Total stock cost: ₦160,000.
- Potential sales value: ₦240,000.

Should I save this stock addition?

User: Yes.

StockPilot: Stock successfully recorded. Available quantity: 20.

5.3 Recording a sale

User: I sold three wristwatches to David for ₦36,000.

StockPilot: I found the wristwatch product in your inventory.

- Quantity sold: 3.
- Total sales: ₦36,000.
- Remaining stock: 17.

Do you have David's phone number so I can maintain his customer history?

The system should record the sale after the required information is confirmed.

5.4 Forwarding a payment receipt

User: Forwards a POS receipt.

StockPilot: I extracted the following information:

- Amount: ₦24,000.
- Payment method: POS.
- Transaction date: [extracted date].
- Transaction reference: [extracted reference].

Which products were purchased?

User: Two wristwatches.

StockPilot: The total matches two wristwatches at your current selling price of ₦12,000 each.

Should I record the transaction?

User: Confirm.

StockPilot: Transaction recorded successfully.

5.5 Recording expenses

User: I spent ₦5,000 on transportation today.

StockPilot: Expense details:

- Category: Transportation.
- Amount: ₦5,000.
- Date: Today.

Should I save this expense?

5.6 Repeat customers

If an existing customer makes another purchase:

StockPilot: I found an existing customer with this phone number.

This will be recorded as a new purchase under the existing customer profile.

Customer status: Repeat customer.

5.7 Checking inventory

User: How many wristwatches do I have left?

StockPilot: You currently have 17 wristwatches available.

5.8 Requesting reports

User: Show me my sales for December.

StockPilot: Your December report is ready.

It includes sales revenue, items sold, expenses, estimated gross profit, customer activity and remaining inventory.

Would you like the Excel or PDF version?

5.9 General interaction rules

The bot should:

- Understand natural language.
- Ask one clear question when information is missing.
- Confirm uncertain transactions.
- Avoid technical accounting language when communicating with users.
- Explain errors in simple terms.
- Never silently invent missing transaction information.
- Provide a way to correct incorrect records.

---

6. DATABASE ARCHITECTURE

The database will be the permanent source of truth for StockPilot.

AI and automation tools will interact with this database, but must not independently invent or overwrite financial records.

The proposed database technology is PostgreSQL.

6.1 Core database entities

1. Businesses

Stores business profiles.

Important fields:

- business_id
- business_name
- business_category
- currency
- timezone
- subscription_status
- created_at

2. Users

Stores account owners and employees.

Important fields:

- user_id
- WhatsApp_number
- full_name
- account_status
- created_at

3. Business memberships

Connects users to businesses.

Important fields:

- membership_id
- business_id
- user_id
- role
- permissions
- status

4. Products

Stores product information.

Important fields:

- product_id
- business_id
- product_name
- SKU
- category
- description
- selling_price
- unit_of_measure
- status

5. Product variants

Stores sizes, colours, models and other variations.

Important fields:

- variant_id
- product_id
- variant_name
- variant_value

6. Stock movements

Records every inventory change.

Important fields:

- movement_id
- business_id
- product_id
- movement_type
- quantity
- unit_cost
- movement_date
- reference_id
- recorded_by

Movement types include:

- Stock received.
- Sale.
- Customer return.
- Damaged stock.
- Stock adjustment.
- Stock transfer.

7. Sales

Stores individual sales transactions.

Important fields:

- sale_id
- business_id
- customer_id
- salesperson_id
- total_amount
- discount
- payment_status
- transaction_date
- receipt_reference

8. Sale items

Stores individual products within a sale.

Important fields:

- sale_item_id
- sale_id
- product_id
- variant_id
- quantity
- unit_selling_price
- unit_cost_snapshot

9. Payments

Records money received against transactions.

Important fields:

- payment_id
- sale_id
- amount
- payment_method
- payment_reference
- payment_date
- payment_status

10. Customers

Stores customer information.

Important fields:

- customer_id
- business_id
- customer_name
- phone_number
- first_purchase_date
- last_purchase_date
- total_completed_purchases

11. Expenses

Stores business expenses.

Important fields:

- expense_id
- business_id
- category
- amount
- description
- expense_date
- recorded_by

12. Receipts and uploaded documents

Stores receipt metadata and secure file references.

Important fields:

- document_id
- business_id
- document_type
- file_reference
- extraction_status
- related_transaction_id
- uploaded_by

13. Audit logs

Stores important actions and changes.

Important fields:

- audit_id
- business_id
- user_id
- action
- entity_type
- entity_id
- previous_values
- new_values
- timestamp

14. Subscriptions

Stores subscription information.

Important fields:

- subscription_id
- business_id
- plan
- trial_start
- trial_end
- renewal_date
- payment_status
- auto_renewal_status

6.2 Database design principles

- Every business must have isolated records.
- Every transaction must belong to a business.
- Every stock movement must be traceable.
- Historical transaction prices must be preserved.
- Deleting or correcting a transaction must not destroy the audit history.
- Database transactions must prevent simultaneous sales from reducing inventory below zero.
- Important operations must be idempotent to prevent duplicate processing.
- Database backups must be maintained.

---

7. AI AND AUTOMATION WORKFLOWS

StockPilot will combine AI interpretation, automation and conventional backend software.

AI should understand unstructured information. The application should validate, calculate and save the actual business records.

7.1 Proposed technology stack

Component| Proposed technology
Messaging| WhatsApp Business Cloud API
Workflow automation| n8n
Backend| Python
Database| PostgreSQL
AI language processing| OpenAI API or another suitable model
Receipt extraction| OCR and vision model
Voice transcription| Speech-to-text service
Report generation| Python reporting libraries
Payment processing| Paystack or Flutterwave
Hosting| Secure cloud infrastructure

These are initial technology choices, not permanent commitments.

7.2 Message processing workflow

1. WhatsApp receives a user message.
2. WhatsApp sends the message to the application's webhook.
3. The system identifies the business and authorised user.
4. The system identifies whether the message contains text, voice, image or document.
5. AI interprets the content where necessary.
6. The backend validates the extracted information.
7. The bot requests confirmation when required.
8. The backend executes the authorised operation.
9. PostgreSQL records the transaction.
10. The bot sends a confirmation to the user.

7.3 Receipt processing workflow

1. User forwards a receipt.
2. System retrieves the media securely.
3. OCR and AI extract available information.
4. The system checks the receipt reference and amount.
5. User supplies missing product or customer information.
6. System matches products against existing inventory.
7. System checks stock availability.
8. The system presents the proposed transaction.
9. Authorised user confirms.
10. Backend records the sale and payment and updates stock.

7.4 Voice-note workflow

1. Receive WhatsApp voice note.
2. Retrieve audio securely.
3. Convert speech into text.
4. Interpret the business instruction.
5. Extract amounts, product names and quantities.
6. Validate against existing business records.
7. Ask for clarification if necessary.
8. Execute the confirmed operation.
