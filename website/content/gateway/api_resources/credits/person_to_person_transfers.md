---
title: "Person-to-person money transfers"
date: 2026-12-08T00:00:00+01:00
anchor: "person_to_person_transfers"
weight: 281
---
### Person-to-person money transfers
A person-to-person money transfer moves money from a sender to a recipient's card. For merchants set up for person-to-person money transfers, every debit and credit is part of such a transfer.

A transfer funded by the sender's card is made in two steps:
1. A [debit](#debits) on the sender's card, with [sender and recipient information](#sender_recipient_information). `recipient[account_number]` is the recipient's card number (PAN) or token account number (TAN), and `recipient[account_number_type]` is `pan` or `tan`. If the sender knows the recipient by an alias, such as a phone number, find the recipient's card with a [lookup](#lookups) first.
2. A [credit](#credits) on the recipient's card, with `debit[id]` set to the ID of the debit.

Any currency conversion must be done before the debit; the debit and the credit are in the recipient's currency. See [Transfer money between persons](#transfer_between_persons) for an example.

##### Funding of the credit
The credit must identify the transaction that funded the transfer, with exactly one of `debit[id]` and `funding_transaction_id`. Parameters taken from the debit are validated against it if supplied.

| | `debit[id]` | `funding_transaction_id` |
| --- | --- | --- |
| Funded by | A Clearhaus debit | A card transaction with another acquirer |
| `amount`, `currency` | Optional; taken from the debit | Required |
| Recipient's card: `card[pan]` or `token[tan]` | Optional; taken from the debit | Required |
| [Sender and recipient information](#sender_recipient_information) | Optional; taken from the debit | Required as described |

##### Notes
- `text_on_statement` is not allowed. The sender's bank statement shows `<abbreviation>*<recipient name>`, e.g. `ABCD*Doe Jane A.`
- The expiry date of the recipient's card or token is optional on credits.
- Only a single credit can be made for a debit, only for the debit's full amount, and only if the debit is approved and has not been refunded.
- If the credit is declined, refund the debit using [Debit refunds](#debit_refunds). A debit cannot be refunded once its money has been credited to the recipient.
