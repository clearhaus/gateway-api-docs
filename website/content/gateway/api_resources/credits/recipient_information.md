---
title: "credit_recipient_information"
date: 2026-12-08T00:00:00+01:00
anchor: "credit_recipient_information"
weight: 282
---
##### Recipient information
For person-to-person money transfers. See the partner guideline for more details.

If `debit[id]` is present, the recipient information is taken from the debit when absent and validated against it when present. The recipient's card is given by `card[pan]`; `recipient[account_number]` is not allowed.

{{% description_list %}}

{{% description_term %}}recipient[name] {{% regex %}}[\x20-\x7E]{2,30} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The recipient's legal name.

Example: "Doe Jane A." (last name, first name, optional middle initial).

{{% regex_optional %}}It must not contain special characters (?, @, #, $, &, \*, etc.), be all numeric, be fictious, be a nickname or be incomplete (only first or last name).{{% /regex_optional %}}
{{% regex_optional %}}Required for intra-EEA and international person-to-person money transfers.{{% /regex_optional %}}
{{% /description_details %}}

{{% /description_list %}}
