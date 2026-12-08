---
title: "Transfer_between_persons"
date: 2026-12-08T00:00:00+01:00
anchor: "transfer_between_persons"
weight: 149
---

## Transfer money between persons
A [person-to-person money transfer](#person_to_person_transfers) moves money from a sender's card to a recipient's card in two steps: a debit on the sender's card and a credit on the recipient's card.

If the sender knows the recipient by a phone number or email address, first find the recipient's card with a [lookup](#lookups):
```shell
curl -X POST https://gateway.test.clearhaus.com/lookups \
     -u <your-api-key>: \
     -d "alias[type]=phone_number" \
     -d "alias[value]=4512345678"  \
     -H "Signature: <signing-api-key> RS256-hex <signature>"
```
Example response (snippet):
```json
{
    "id": "2f8b6d4e-0a1c-4e3b-9d5f-7c6a8b0e1d2f",
    "status": {
        "code": 20000
    },
    "processed_at": "2026-12-08T12:58:40+00:00",
    "recipient": {
        "name": "Richard R."
    },
    "cards": [
        {
            "scheme": "visa",
            "account_number": "4111111111111112",
            "account_number_type": "pan",
            "currency": "EUR"
        }
    ]
}
```
After the sender has confirmed the recipient, the following will debit EUR 100.00 from the sender's card for a transfer to the recipient's card:
```shell
curl -X POST https://gateway.test.clearhaus.com/debits \
     -u <your-api-key>: \
     -d "amount=10000"  \
     -d "currency=EUR"  \
     -d "ip=1.1.1.1"    \
     -d "card[pan]=4111111111111111" \
     -d "card[expire_month]=06"      \
     -d "card[expire_year]=2030"     \
     -d "card[csc]=987"              \
     -d "sender[name]=Doe Jane A."   \
     -d "sender[address]=Main Street 1" \
     -d "sender[city]=Copenhagen"    \
     -d "sender[country]=DK"         \
     -d "recipient[name]=Roe Richard" \
     -d "recipient[account_number]=4111111111111112" \
     -d "recipient[account_number_type]=pan" \
     -H "Signature: <signing-api-key> RS256-hex <signature>"
```
Example response (snippet):
```json
{
    "id": "5a1c3e7f-2b8d-4c6a-9e0f-7d3b2a1c4e5f",
    "status": {
        "code": 20000
    },
    "processed_at": "2026-12-08T12:58:56+00:00",
    "amount": 10000,
    "currency": "EUR"
}
```

The following will credit the debit's amount to the recipient's card. The amount, currency, recipient's card and sender and recipient information are taken from the debit:
```shell
curl -X POST https://gateway.test.clearhaus.com/credits \
     -u <your-api-key>: \
     -d "debit[id]=5a1c3e7f-2b8d-4c6a-9e0f-7d3b2a1c4e5f" \
     -H "Signature: <signing-api-key> RS256-hex <signature>"
```
Example response (snippet):
```json
{
    "id": "9c2e4a6b-1d3f-4b5c-8a7e-6f0d2c1b3a4e",
    "status": {
        "code": 20000
    },
    "processed_at": "2026-12-08T12:59:03+00:00",
    "amount": 10000,
    "currency": "EUR"
}
```

If the credit is declined, refund the debit using [Debit refunds](#debit_refunds).

If the sender's card was debited with another acquirer, supply its card scheme transaction ID and all the information that would otherwise be taken from the debit:
```shell
curl -X POST https://gateway.test.clearhaus.com/credits \
     -u <your-api-key>: \
     -d "funding_transaction_id=123456789012345" \
     -d "amount=10000"  \
     -d "currency=EUR"  \
     -d "card[pan]=4111111111111112" \
     -d "sender[name]=Doe Jane A."   \
     -d "sender[address]=Main Street 1" \
     -d "sender[city]=Copenhagen"    \
     -d "sender[country]=DK"         \
     -d "sender[account_number]=4111111111111111" \
     -d "sender[source_of_funds]=visa_debit" \
     -d "recipient[name]=Roe Richard" \
     -H "Signature: <signing-api-key> RS256-hex <signature>"
```
