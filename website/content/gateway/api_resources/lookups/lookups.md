---
title: "Lookups"
date: 2026-12-08T00:00:00+01:00
anchor: "lookups"
weight: 283
---
## Lookups
To find the card of a [person-to-person money transfer](#person_to_person_transfers) recipient from an alias, such as a phone number or an email address, you make a new lookup.
```shell
POST https://gateway.clearhaus.com/lookups
```
A lookup does not move any funds and is not tied to any other transaction. Use the returned card in the debit's [recipient information](#recipient_information), or in the credit.

The parameters determine what is looked up; currently only aliases can be looked up, and only in the Visa Alias Directory.

{{% notice %}}
**Notice**: Lookups are only available to merchants set up for person-to-person money transfers. For other merchants, the lookup is rejected with status code `40000`.
{{% /notice %}}

##### Parameters
{{% description_list %}}
{{% description_term %}}alias[type] {{% regex %}}(phone_number|email){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The type of alias.
{{% /description_details %}}

{{% description_term %}}alias[value] {{% regex %}}[\x20-\x7E]{1,128} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The alias. A phone number is given with country code and without a leading `+` or `00`, e.g. `4512345678`.
{{% /description_details %}}
{{% /description_list %}}

##### Response parameters
{{% description_list %}}
{{% description_term %}}id {{% regex %}}[:UUIDv4:]{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Clearhaus lookup ID. Lookups are not stored and cannot be fetched, so no `_links` are returned; refer to the ID when contacting Clearhaus about a lookup.
{{% /description_details %}}

{{% description_term %}}status {{% regex %}}object{{% /regex %}}{{% /description_term %}}
{{% description_details %}}See [Status messages](#status-message). If the alias is not found, the status code is `40160`.
{{% /description_details %}}

{{% description_term %}}processed_at {{% regex %}}20[0-9]{2}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])T([01][0-9]|2[0-3]):[0-5][0-9]:[0-5][0-9]\+00:00 (YYYY-MM-DDThh:mm:ss+00:00){{% /regex %}}{{% /description_term %}}
{{% description_details %}}Timestamp of when the lookup was processed.
{{% /description_details %}}

{{% description_term %}}recipient[name] {{% regex %}}[\x20-\x7E]{1,30} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters){{% /regex %}}{{% /description_term %}}
{{% description_details %}}A shortened form of the recipient's name, e.g. `Jane D.`, for the sender to confirm the recipient. The full name is never returned.

{{% regex_optional %}}Only included when `status` code is `20000`.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}cards {{% regex %}}array{{% /regex %}}{{% /description_term %}}
{{% description_details %}}The recipient's cards registered for the alias. If there is more than one, the sender chooses which card receives the money.

{{% regex_optional %}}Only included when `status` code is `20000`.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}cards[][scheme] {{% regex %}}(visa){{% /regex %}}{{% /description_term %}}
{{% description_details %}}The card scheme whose alias directory returned the card. More schemes may be added.
{{% /description_details %}}

{{% description_term %}}cards[][account_number] {{% regex %}}[0-9]{12,19}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}The card's primary account number (PAN) or token account number (TAN), as given by `cards[][account_number_type]`.
{{% /description_details %}}

{{% description_term %}}cards[][account_number_type] {{% regex %}}(pan|tan){{% /regex %}}{{% /description_term %}}
{{% description_details %}}Whether `cards[][account_number]` is a PAN or a TAN. Use it as `recipient[account_number_type]` on the debit.

Be prepared for both: Visa plans to return TANs instead of PANs from the first half of 2027.
{{% /description_details %}}

{{% description_term %}}cards[][currency] {{% regex %}}[A-Z]{3}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}[3-letter currency code](/currencies) of the card or token. Person-to-person money transfers are made in the recipient's currency, so use it as `currency` on the debit.

{{% regex_optional %}}Omitted when the alias directory does not return it.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}cards[][expire_month] {{% regex %}}[0-9]{2}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Expiry month of the card or token.

{{% regex_optional %}}Omitted when the alias directory does not return it.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}cards[][expire_year] {{% regex %}}20[0-9]{2}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Expiry year of the card or token.

{{% regex_optional %}}Omitted when the alias directory does not return it.{{% /regex_optional %}}
{{% /description_details %}}
{{% /description_list %}}

{{% notice %}}
**Notice**: Like validations, a processed lookup is returned with HTTP status `200 OK` rather than `201 Created`. A lookup rejected before it is processed (e.g. because of an invalid parameter or a missing signature) is returned with `400 Bad Request`.
{{% /notice %}}

See [Transfer money between persons](#transfer_between_persons) for an example.
