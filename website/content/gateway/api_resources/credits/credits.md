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
Information about sender and recipient is required for person-to-person money transfers. See [Sender information](#credit_sender_information) and [Recipient information](#credit_recipient_information).

##### Parameters
{{% description_list %}}
{{% description_term %}}amount{{% regex %}}[1-9][0-9]{,8}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Amount in minor units of given currency (e.g. cents if in Euro).
{{% regex_optional %}}Optional if `debit[id]` is present, in which case it must equal the debit's amount.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}currency{{% regex %}}[A-Z]{3}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}[3-letter currency code](/currencies). (Some exponents differ from ISO 4217.) 
{{% regex_optional %}}Optional if `debit[id]` is present, in which case it must equal the debit's currency.{{% /regex_optional %}}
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
{{% description_details %}}The ID of the Clearhaus debit that funded the person-to-person money transfer. The sender and recipient information, `amount`, `currency` and `card[pan]` are taken from the debit when absent and validated against it when present.

Only a single credit can be made for a debit, and only if the debit is approved and has not been refunded. The credit is for the debit's full amount.
{{% regex_optional %}}Required for person-to-person money transfers funded by a Clearhaus debit. Not allowed together with `funding_transaction_id` or for other credits.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}funding_transaction_id {{% regex %}}[0-9]{15}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}The card scheme transaction ID of the transaction that funded the person-to-person money transfer, if made with another acquirer. If it identifies a Clearhaus debit, it is handled as `debit[id]`.
{{% regex_optional %}}Required for person-to-person money transfers funded by a card transaction with another acquirer. Not allowed together with `debit[id]` or for other credits.{{% /regex_optional %}}
{{% /description_details %}}

{{% description_term %}}card[pan] {{% regex %}}[0-9]{12,19}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Primary account number of card to charge.
{{% regex_optional %}}Optional if `debit[id]` is present, in which case it must equal the debit's `recipient[account_number]`.{{% /regex_optional %}}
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

{{% /description_list %}}

{{% notice %}}
**Notice**: Except for person-to-person money transfers, `initiator` is implicitly `merchant` and `credential_on_file` is implicitly `use`.
{{% /notice %}}

{{% notice %}}
**Notice**: For merchants set up for person-to-person money transfers, every credit is a person-to-person money transfer. `text_on_statement` is not allowed. A transfer not funded by a card transaction, e.g. by cash or from a deposit account, has neither `debit[id]` nor `funding_transaction_id`.
{{% /notice %}}

{{% notice %}}
**Notice**: For person-to-person money transfers funded by a Clearhaus debit, any currency conversion must be done before the debit; the debit and the credit are in the recipient's currency. If the credit is declined, refund the debit using [Debit refunds](#debit_refunds).
{{% /notice %}}
