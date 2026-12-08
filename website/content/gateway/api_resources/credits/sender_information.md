---
title: "credit_sender_information"
date: 2026-12-08T00:00:00+01:00
anchor: "credit_sender_information"
weight: 281
---
##### Sender information
For person-to-person money transfers. See the partner guideline for more details.

Intra-EEA, mentioned below, includes the United Kingdom and Gibraltar.

If `debit[id]` is present, the sender information is taken from the debit when absent and validated against it when present.

{{% description_list %}}

{{% description_term %}}sender[name] {{% regex %}}[\x20-\x7E]{2,30} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The sender's legal name.

Example: "Doe Jane A." (last name, first name, optional middle initial).

{{% regex_optional %}}It must not contain special characters (?, @, #, $, &, \*, etc.), be all numeric, be fictious, be a nickname or be incomplete (only first or last name).{{% /regex_optional %}}
{{% regex_optional %}}Required for person-to-person money transfers.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}sender[address] {{% regex %}}[\x20-\x7E]{1,35} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The sender's primary residential address (street name, house number, etc.).
{{% regex_optional %}}Required for intra-EEA and international person-to-person money transfers.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}sender[city] {{% regex %}}[\x20-\x7E]{1,25} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The sender's city.
{{% regex_optional %}}Required for person-to-person money transfers.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}sender[state] {{% regex %}}[A-Z]{2}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}The sender's state.
{{% regex_optional %}}Required if the country is CA (Canada) or US (USA).{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}sender[country] {{% regex %}}[A-Z]{2}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}The sender's country of residence (ISO 3166-1 2-letter country code).
{{% regex_optional %}}Required for person-to-person money transfers.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}sender[account_number] {{% regex %}}[\x20-\x7E]{1,34} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The sender's account number, i.e. an identification of the account funding the transfer. If funded by a card, this is the sender's card number (12–19 digits).
{{% regex_optional %}}Required for person-to-person money transfers.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}sender[source_of_funds] {{% regex %}}(visa_credit|visa_debit|visa_prepaid|cash|deposit_account|credit_account){{% /regex %}}{{% /description_term %}}
{{% description_details %}}How the transfer was funded.
{{% regex_optional %}}Required for person-to-person money transfers.{{% /regex_optional %}}
{{% /description_details %}}

{{% /description_list %}}
