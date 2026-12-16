---
title: "Sender information"
date: 2026-12-08T00:00:00+01:00
anchor: "sender_information"
weight: 331
---
### Sender information
{{% description_list %}}
{{% description_term %}}sender[name] {{% regex %}}[\x20-\x7E]{2,30} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The sender's legal name.

Example: "Doe Jane A." (last name, first name, optional middle initial).

{{% regex_optional %}}It must not contain special characters (?, @, #, $, &, \*, etc.), be all numeric, be fictious, be a nickname or be incomplete (only first or last name).{{% /regex_optional %}}
{{% regex_optional %}}Debits: Required for intra-EEA and international debits, and for person-to-person money transfers. Also required if any of the address-related parameters are supplied.{{% /regex_optional %}}
{{% regex_optional %}}Credits: Required for [person-to-person money transfers](#person_to_person_transfers); otherwise not allowed.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}sender[address] {{% regex %}}[\x20-\x7E]{1,35} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The sender's primary residential address (street name, house number, etc.).
{{% regex_optional %}}Debits: Required for intra-EEA and international debits.{{% /regex_optional %}}
{{% regex_optional %}}Credits: Required for intra-EEA and international [person-to-person money transfers](#person_to_person_transfers); otherwise not allowed.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}sender[city] {{% regex %}}[\x20-\x7E]{1,25} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The sender's city.
{{% regex_optional %}}Debits: Required for intra-EEA and international debits, and for person-to-person money transfers.{{% /regex_optional %}}
{{% regex_optional %}}Credits: Required for [person-to-person money transfers](#person_to_person_transfers); otherwise not allowed.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}sender[state] {{% regex %}}[A-Z]{2}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}The sender's state.
{{% regex_optional %}}Required if the country is CA (Canada) or US (USA).{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}sender[country] {{% regex %}}[A-Z]{2}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}The sender's country of residence (ISO 3166-1 2-letter country code).
{{% regex_optional %}}Debits: Required for intra-EEA and international debits, and for person-to-person money transfers.{{% /regex_optional %}}
{{% regex_optional %}}Credits: Required for [person-to-person money transfers](#person_to_person_transfers); otherwise not allowed.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}sender[date_of_birth] {{% regex %}}[0-9]{4}-[0-9]{2}-[0-9]{2} (YYYY-MM-DD){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The sender's date of birth (ISO 8601).
{{% regex_optional %}}Debits: Relevant for intra-EEA and international Visa debits.{{% /regex_optional %}}
{{% regex_optional %}}Credits: Not allowed.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}sender[account_number] {{% regex %}}[\x20-\x7E]{1,34} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The sender's card number (12–19 digits), i.e. the card funding the transfer.
{{% regex_optional %}}Debits: Not allowed; the sender's card is the debit's card.{{% /regex_optional %}}
{{% regex_optional %}}Credits: Required for [person-to-person money transfers](#person_to_person_transfers); otherwise not allowed.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}sender[source_of_funds] {{% regex %}}(visa_credit|visa_debit|visa_prepaid|cash|deposit_account|credit_account){{% /regex %}}{{% /description_term %}}
{{% description_details %}}How the transfer was funded.
{{% regex_optional %}}Debits: Not allowed.{{% /regex_optional %}}
{{% regex_optional %}}Credits: Required for [person-to-person money transfers](#person_to_person_transfers); otherwise not allowed.{{% /regex_optional %}}
{{% /description_details %}}

{{% /description_list %}}
