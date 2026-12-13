# E-commerce payments and shipping

Online store for a Chilean sports-supplement brand, built on WooCommerce. When its card
processor was shut down, the store could only sell by bank transfer.

**Aug – Oct 2026 · integration developer**

## What I built

- **Shipping automation plugin:** when an order moves to "processing", it creates the
  courier's service order and label, saves the tracking number on the order and emails
  it to the customer. No manual step between payment and dispatch.
- **Bank checkout certification without downtime:** the bank's payment plugin broke the
  checkout for every customer as soon as it was activated, even when disabled. I traced
  it to validations registered in the plugin's constructor and wrote a small guard plugin
  that kept it active for certification while bank-transfer sales kept working.
- **Diagnosis of rejected payments:** found a default setting in the bank plugin that
  requested partial payments the account didn't have, which made the bank reject every
  transaction.
- **Local copy of the live store in Docker** to test changes before touching production.

## Stack

PHP · WordPress · WooCommerce · REST APIs (payment gateway and courier) · Docker

*Code is private (client's property). Available to walk through in an interview.*
