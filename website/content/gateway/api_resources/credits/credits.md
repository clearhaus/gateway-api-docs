---
title: "Credits"
date: 2022-04-13T12:37:22+02:00
anchor: "credits"
weight: 280
---
## Credits
To payout (e.g. winnings and not refunds) money to a cardholder’s bank account you make a new credit resource.
```shell
POST https://gateway.clearhaus.com/credits
```
For merchants set up for person-to-person money transfers, every credit completes a person-to-person money transfer. See [Person-to-person money transfers](#person_to_person_transfers).

##### Parameters
Exactly one of `card` or `token` must be used, except for person-to-person money transfers with `debit[id]`, where the recipient's card or token is taken from the debit. `token` is only for person-to-person money transfers.

{{% description_list %}}
{{% description_term %}}amount{{% regex %}}[1-9][0-9]{,8}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Amount in minor units of given currency (e.g. cents if in Euro).
{{% regex_optional %}}Optional for person-to-person money transfers with `debit[id]`, where it is taken from the debit.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}currency{{% regex %}}[A-Z]{3}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}[3-letter currency code](/currencies). (Some exponents differ from ISO 4217.) 
{{% regex_optional %}}Optional for person-to-person money transfers with `debit[id]`, where it is taken from the debit.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}text_on_statement{{% regex %}}[\x20-\x7E]{2,22} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters) {{% /regex %}}{{% /description_term %}}
{{% description_details %}}Text that will be placed on cardholder’s bank statement.

{{% regex_optional %}}May not be all digits, all same character, or all sequential characters (e.g. “abc”).{{% /regex_optional %}}
{{% regex_optional %}}Optional, defaults to account's descriptor. Not allowed for person-to-person money transfers.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}reference{{% regex %}}[\x20-\x7E]{1,30} [ASCII printable characters](https://en.wikipedia.org/wiki/ASCII#ASCII_printable_characters) {{% /regex %}}{{% /description_term %}}
{{% description_details %}} A reference to an external object, such as an order number.

{{% regex_optional %}}Optional{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}debit[id] {{% regex %}}UUID{{% /regex %}}{{% /description_term %}}
{{% description_details %}}The ID of the Clearhaus debit that funded a person-to-person money transfer.
{{% regex_optional %}}Required for person-to-person money transfers unless `funding_transaction_id` is present; otherwise not allowed. Mutually exclusive with `funding_transaction_id`.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}funding_transaction_id {{% regex %}}[0-9]{15}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}The card scheme transaction ID of the card transaction with another acquirer that funded a person-to-person money transfer. If it identifies a Clearhaus debit, it is handled as `debit[id]`.
{{% regex_optional %}}Required for person-to-person money transfers unless `debit[id]` is present; otherwise not allowed. Mutually exclusive with `debit[id]`.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}card[pan] {{% regex %}}[0-9]{12,19}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Primary account number of card to charge.
{{% regex_optional %}}Optional for person-to-person money transfers with `debit[id]`, where it is taken from the debit.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}card[expire_month] {{% regex %}}[0-9]{2}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Expiry month of card to charge.
{{% regex_optional %}}Optional for person-to-person money transfers.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}card[expire_year] {{% regex %}}20[0-9]{2}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Expiry year of card to charge.
{{% regex_optional %}}Optional for person-to-person money transfers.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}card[csc] {{% regex %}} [0-9]{3}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Card Security Code.
{{% regex_optional %}}Optional.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}card[name] {{% regex %}}[A-Za-z0-9 ]{1,30}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Name on card.
{{% regex_optional %}}Required for Mastercard Payment of Winnings (PoW) and for Mastercard cross-border non-PoW.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}token[tan] {{% regex %}}[0-9]{12,19}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Token account number (TAN) of the recipient's token, e.g. from a [lookup](#lookups).
{{% regex_optional %}}Only for person-to-person money transfers.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}token[expire_month] {{% regex %}}[0-9]{2}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Expiry month of the token.
{{% regex_optional %}}Optional.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}token[expire_year] {{% regex %}}20[0-9]{2}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Expiry year of the token.
{{% regex_optional %}}Optional.{{% /regex_optional %}}
{{% /description_details %}}

{{% /description_list %}}

{{% notice %}}
**Notice**: Except for person-to-person money transfers, `initiator` is implicitly `merchant` and `credential_on_file` is implicitly `use`.
{{% /notice %}}
