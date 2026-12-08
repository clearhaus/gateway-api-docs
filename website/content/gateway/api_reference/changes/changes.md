---
title: "changes"
date: 2022-04-13T12:37:22+02:00
anchor: "changes"
weight: 350
---
## Changes

Follow coming changes on the [source code repository](https://github.com/clearhaus/gateway-api-docs).

Sorted by descending timestamp.

#### Person-to-person money transfer requirements for debits
Starting TBD, for debits for person-to-person money transfers:
- `sender[name]`, `sender[city]` and `sender[country]` are required, also for domestic debits.
- `recipient[account_number_type]` is required and must be one of the new values `pan` or `tan`, with `recipient[account_number]` containing the recipient's card number or token account number.
- `text_on_statement` is not allowed; the text on the sender's bank statement is generated from `recipient[name]`.
- A debit cannot be refunded once its money has been credited to the recipient.

See [Person-to-person money transfers](#person_to_person_transfers) and [Sender and recipient information](#sender_recipient_information) for details.

#### Addition of lookups
Starting TBD, a new `lookups` endpoint can be used by merchants set up for
person-to-person money transfers to find a recipient's card from a phone number
or email address. See [Lookups](#lookups) for details.

#### Addition of person-to-person parameters to credits
Starting TBD, every credit from a merchant set up for person-to-person money
transfers is a person-to-person money transfer. `debit[id]` links the credit to
the Clearhaus debit that funded it, and `funding_transaction_id` to a funding
transaction with another acquirer. The recipient's token can be given with
`token[tan]` instead of `card[pan]`. Sender information, including
`sender[account_number]` and `sender[source_of_funds]`, and recipient
information are required, but are taken from the debit if `debit[id]` is
present. See [Person-to-person money transfers](#person_to_person_transfers) and
[Sender and recipient information](#sender_recipient_information) for details.

#### Addition of Account Name Validation
Starting 2026-11-20, a new `validations` resource can be used to check whether a
cardholder's name matches the name held by the issuing bank for a Visa or
Mastercard card. Account Name Validation must be enabled for your account. See
[Validations](#validations) for details.

#### Expansion of `clicktopay` payment method
Starting 2026-10-12, the `clicktopay` payment method has been expanded:

- Both cards and tokens are supported.
- An authorization or debit can be created from the decrypted Click to Pay payload using `clicktopay[payload]` and `clicktopay[assurance_data]`, as an alternative to supplying raw values.
- When supplying raw values:
  - 3-D Secure data from an `ONBEHALF` authentication performed during the Click to Pay checkout can be provided in `clicktopay[onbehalf]`.
  - `clicktopay[can]` takes the card or token number. `clicktopay[tan]` is deprecated but still accepted. Exactly one of `clicktopay[can]` and `clicktopay[tan]` must be present.

See [Method: clicktopay](#method-clicktopay) for details.

#### Addition of `series[previous][visa][dankort_tid]`
Starting 2026-08-21, `series[previous][visa][dankort_tid]` can be supplied to record
the Dankort TID a Visa MIT series was migrated from, for audit purposes. See
[Scheme reference to series](#scheme-reference-to-series) for details.

#### Added new retry limit exceeded status code
Starting 2026-08-14, a new status code `42900` has been added to indicate that the retry
limit has been exceeded. See [Transaction status codes](#api-reference) for details.

#### Addition of raw 3-D Secure version 2 authentication data
Starting 2026-07-27, raw 3-D Secure version 2 authentication data can be
supplied using `[3dsecure][v2][raw]` as an alternative to `[3dsecure][v2][ares]` and `[3dsecure][v2][rreq]`.
See [Authentication: [3dsecure][v2]](#authentication-3dsecure-v2) for details.


#### Additional SCA exemtions added
Starting 2025-12-12, we will start accepting new parameters for `sca_exemption`.
The two new parameters are `low_value_payment` and `secure_corporate_payment`

#### Deprecation of currency BGN
As Bulgaria is moving from BGN to EUR we will be deprecating the BGN currency as follows:

|Transaction Type|Visa (UTC)|Mastercard (UTC)|
|---|---|---|
|Authorizations|2025-12-31T21:59:59|2025-12-31T21:59:59|
|Voids|2025-12-31T21:59:59|2025-12-31T21:59:59|
|Captures|2026-02-28T21:59:59|2026-04-30T21:59:59|
|Refunds|2026-02-28T21:59:59|2026-04-30T21:59:59|
|Credits|2025-12-31T21:59:59|2025-12-31T21:59:59|
|Debits|2025-12-31T21:59:59|2025-12-31T21:59:59|
|Debit Refunds|2025-12-31T21:59:59|2025-12-31T21:59:59|

#### Add support for Click to Pay
Starting 2025-10-01, we support Click to Pay as a token framework. Please see
[Method: clicktopay](#method-clicktopay) for details.

#### Add minimum amount for Visa captures and refunds
Starting 2025-05-19, we will enforce a minimum amount of USD 0.005 for captures
and refunds made with Visa. This is due to USD 0.005 being half a minor, and
a smaller value will be rounded to 0 by Visa.

#### Addition of Mastercard debits
Starting 2025-04-28, support for Mastercard debits has been added. Notice that
the parameters `recipient[name]`, `recipient[account_number]` and
`recipient[account_number_type]` are unconditionally required for Mastercard
debits. In addition, notice that `card[name]` will be required for Mastercard
cross-border, non-Payment of Winnings (non-PoW) credits, not only for
Mastercard PoW credits.

#### Sender date of birth for Visa intra-EEA and international Visa debits
Starting April 2025, the `sender[date_of_birth]` parameter is mandated for intra-EEA and
international Visa debits.

#### Removal of `threed_secure` property from response
Starting 2024-11-01, an authorization response will no longer contain the
`threed_secure` property. We recommend that the `sca` dictionary is used
instead. The `sca` dictionary contains the two boolean-valued properties
`provided` and `necessary`. Another useful property in the response is
`liable_for_fraud_disputes` which is either `"merchant"` or `"issuer"`.
Properties specifically related to 3-D Secure are available in the `3dsecure`
dictionary, however, please note that strong customer authentication (SCA) is
usually the most important property and can be achieved by other means than 3-D
Secure.

#### Capture refund period extended
Starting 2024-10-03 the maximum allowed period of time between the latest
approved capture and a capture refund has been extended from 180 to 365 days.

#### Allowing voids on status code 50000 authorizations
We have added support for voids on authorizations with status code 50000.

#### Added new currencies and countries
Starting 2024-09-25, the Zimbabwe Gold (ZWG) and Zambian Kwacha (ZMW) currencies
are now supported.

Country codes BQ, CW, QZ, SS, and SX are also now supported.

#### Removal of `token[m4m][eci]` parameter
Starting 2024-06-03, the `token[m4m][eci]` parameter has been removed. As the
API accepts unknown parameters in general, the parameter can still be sent. It
is, however, recommended that the parameter is omitted to avoid confusion.

#### Addition of `sca_exemption` parameter
Starting 2024-02-09, the `sca_exemption` parameter is available for
authorizations and debits.

#### Addition of `3dsecure` sub-dictionary to `googlepay` payment method
Starting 2023-12-11, 3-D Secure authentication details can be added to a Google
Pay authorization and debit.

#### Addition of marketplace interregional retailer indicator to captures and capture refunds
A `marketplace` concept has been added to captures and capture refunds. The
`marketplace[interregional_retailer]` parameter is required if the merchant is
a marketplace.

#### Addition of recipient to debits
The `recipient` concept has been added to debits. The
`recipient[account_number]` and `recipient[name]` parameters are now required
for merchant accounts with Business Application Identifier (BAI)
Account-to-Account (AA) from 2023-07-31.

#### Removal of deprecated parameters
We are removing several parameters that have been deprecated for an extended
period of time. We promise that the following parameters are functional until
2023-05-01T00:00:00Z but give no guarantees thereafter.

* Request parameter `recurring`. Please use `series[]` instead.
* Request parameters `card[pares]`, `mobilepayonline[pares]` and
  `[3dsecure][v1]` since 3DSv1 is being fully sunset 2023-04-15.
* Response parameter `threed_secure`, since 3DSv1 is being sunset fully on 2023-04-15.

#### Icelandic Krona (ISK) exponent change
ISK changes exponent from 2 to exponent 0.
Transactions in ISK will be declined between 2023-04-13T19:00:00Z (Thursday
evening) and 2023-04-17T08:00:00Z (Monday morning) (both inclusive); before this
timespan, the exponent is 2; after the timespan, the exponent is 0.

#### Debits and debit refunds resources added
Starting 2023-02-01, [debits](#debits) and [debit refunds](#debit_refunds) resources are available.

#### Croatian Kuna (HRK) changes to Euro (EUR)
Due to the [accession of Croatia to the euro area on
2023-01-01](https://www.ecb.europa.eu/press/pr/date/2022/html/ecb.pr220712~b97dd38de3.en.html),
HRK will become an invalid currency. Please notice the deadlines communicated in
the partner bulletin of Q4 2022.

#### Deprecation and phase-out of 3-D Secure version 1
Both Visa and Mastercard are phasing out 3-D Secure version 1 (3DSv1) in favour
of 3-D Secure version 2 (3DSv2). As a consequence, we are deprecating 3DSv1
which will effectively stop working with schemes mid-October; 2022-10-18 for
Mastercard and 2022-10-14 for Visa. The `[3dsecure][v1]` authentication method
and the `[pares]` parameters will be removed any time after 2022-10-18.

#### Payment method for token frameworks
The payment method `token` has been added on 2022-10-07.
Please see [Method: token](#method-token) for an introduction.

#### Change SLL currency to SLE
The currency SLL has been changed to SLE on 2022-10-07.

#### Accept travel data
[Travel data](#travel-data) can be [supplied for a capture](#captures) as of 2022-02-11.
