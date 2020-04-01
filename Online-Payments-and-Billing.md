# Payments
For now we are going with SimplePay's online payment solutions without card registration with one-step payments (ie: authorization and capturing are tied together, we don't have to ask for both of them).

Email is a required field for each SimplePay transaction. We are not planning to take emails from our users, therefore we use a placeholder email address for all the transactions: `payments@rollet.hu` <<< This needs to be changed to a real email address.

# Billing
Billing means both receipts and VAT invoices. We use szamlazz.hu for billing.