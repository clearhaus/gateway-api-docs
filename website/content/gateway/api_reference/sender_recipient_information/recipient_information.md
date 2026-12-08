---
title: "Recipient information"
date: 2026-12-08T00:00:00+01:00
anchor: "recipient_information"
weight: 332
---
### Recipient information
{{% description_list %}}
{{% description_term %}}recipient[name] {{% regex %}}[\x20-\x7E]{2,30} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The recipient's legal name.

Example: "Doe Jane A." (last name, first name, optional middle initial).

{{% regex_optional %}}It must not contain special characters (?, @, #, $, &, \*, etc.), be all numeric, be fictious, be a nickname or be incomplete (only first or last name).{{% /regex_optional %}}
{{% regex_optional %}}Debits: Required.{{% /regex_optional %}}
{{% regex_optional %}}Credits: Required for intra-EEA and international [person-to-person money transfers](#person_to_person_transfers); otherwise not allowed.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}recipient[account_number] {{% regex %}}[\x20-\x7E]{1,34} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The recipient's account number, i.e. an identification of the account being funded by the debit. For person-to-person money transfers, this is the recipient's card number (PAN) or token account number (TAN), e.g. from a [lookup](#lookups).
{{% regex_optional %}}Debits: Required.{{% /regex_optional %}}
{{% regex_optional %}}Credits: Not allowed; the recipient's card is given by `card` or `token`.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}recipient[account_number_type] {{% regex %}}(other|rtn_and_ban|iban|pan|tan|email|phone_number|ban_and_bic|wallet_id|social_network_id){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The recipient's account number type.
{{% regex_optional %}}Debits: Required for Mastercard and for person-to-person money transfers, where it must be `pan` or `tan`; otherwise optional.{{% /regex_optional %}}
{{% regex_optional %}}Credits: Not allowed.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}recipient[reference] {{% regex %}}[\x20-\x7E]{1,16} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters){{% /regex %}}{{% /description_term %}}
{{% description_details %}}Recipient reference number. You must be able to uniquely identify the recipient using this number.
{{% regex_optional %}}Debits: Required for Visa if the merchant account's Business Application Identifier (BAI) is Funds Disbursement (FD).{{% /regex_optional %}}
{{% regex_optional %}}Credits: Not allowed.{{% /regex_optional %}}
{{% /description_details %}}

{{% /description_list %}}
