---
title: "token"
date: 2022-04-13T12:37:22+02:00
anchor: "method-token"
weight: 240
---
### Method: token

[token[m4m]](#deprecated) and [token[vts]](#deprecated) is deprecated, but still works.

Requirement of some parameters depends on the initiator of the transaction; a parameter might be required for cardholder-initiated transactions (CITs) and otherwise optional. See the details for each parameter.

{{% notice %}}
**Notice**: Signing is required to use the `token` payment method.
{{% /notice %}}

Token payment method for both Visa Token Service (VTS) and Mastercard Digital Enablement Service (MDES)

The required values are found in: 
- the VTS provision token response.
- the MDES `transact` response
- the SCOF Secure Card on File  `checkout` response.

{{% description_list %}}
{{% description_term %}}token[tan] {{% regex %}}[0-9]{12,19}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Token Account Number (TAN) of the token to charge.

| Response | Found in  |
| ------   | --------- |
| VTS      | `tokenInfo.encTokenInfo`    |
| MDES     | `encryptedPayload.encryptedData.accountNumber`    |
| SCOF     | `encryptedPayload.token.paymentToken`     |
{{% /description_details %}}

{{% description_term %}}token[expire_month] {{% regex %}}[0-9]{2}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Expiry month of token to charge.

| Response | Found in  |
| ------   | --------- |
| VTS      | `tokenInfo.expirationDate.month`    |
| MDES     | `encryptedPayload.encryptedData.applicationExpiryDate `   |
| SCOF     | `encryptedPayload.token.tokenExpirationMonth`     |
{{% /description_details %}}


{{% description_term %}}token[expire_year] {{% regex %}}20[0-9]{2}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Expiry year of token to charge.

| Response | Found in  |
| ------   | --------- |
| VTS      | `tokenInfo.expirationDate.year`    |
| MDES     | `encryptedPayload.encryptedData.applicationExpiryDate `   |
| SCOF     | `encryptedPayload.token.tokenExpirationYear`     |
{{% /description_details %}}

{{% description_term %}}token[eci] {{% regex %}}0[2567]{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Electronic Commerce Indicator.

Visa tokens accept `05` and `07`. Mastercard tokens accept `02`, `06` and `07`.

| Response | Found in  | Required for CITs |
| ------   | --------- | ---- |
| VTS      | `cryptogramInfo.eci`    | Yes, otherwise optional (defaults to `07`) |
| MDES     | The ECI returned with the cryptogram | Optional |
| SCOF     | The ECI returned in the `checkout` response | Optional |

For Mastercard, the ECI is used to determine `sca` and `liable_for_fraud_disputes`
(see below), but it is not sent to the issuer.
{{% /description_details %}}


{{% description_term %}}token[tav] {{% regex %}}[:base64:]{28}{{% /regex %}}{{% /description_term %}}
{{% description_details %}}Token Authentication Value (TAV) also known as token cryptogram.

Visa specific name: Token Authentication Verification Value (TAVV).

Mastercard specific name: Digital Secure Remote Payments (DSRP) cryptogram.
For Mastercard only DSRP cryptograms are supported. The value must start with `[A-PU]` to be a DSRP cryptogram.



| Response | Found in  | Required for CITs |
| ------   | --------- | ---- |
| VTS      | `cryptogramInfo.cryptogram`    | Yes; otherwise optional. |
| MDES     | `encryptedPayload.encryptedData.de48se43Data` | Yes. For MITs it shall only be included on the first, tokenized transaction or if there is a change to the token|
| SCOF     | `encryptedPayload.dynamicData.dynamicDataValue` | Yes. For MITs it shall only be included on the first, tokenized transaction or if there is a change to the token|
{{% /description_details %}}

{{% description_term %}}token[rcai] {{% regex %}}[:base64:]{1..150}{{% /regex %}}{{% /description_term %}} 
{{% description_details %}}Remote Commerce Acceptor Identifier.

| Response | Found in | Required? |
| ------   | --------- | - |
| VTS      | N/A | N/A | 
| MDES     | N/A | N/A | 
| SCOF     | `customOutputData.remoteCommerceAcceptorIdentifier`| optional |

Merchant identifier such as business website URL or reverse domain name (e.g. com.example.www). The identifier must be encoded as Base64.
{{% /description_details %}}

{{% description_term %}}token[3dsecure][v2] {{% regex %}}dictionary{{% /regex %}}{{% /description_term %}}
{{% description_details %}}See [Authentication: [3dsecure][v2]](#authentication-3dsecure-v2).
{{% regex_optional %}}Optional{{% /regex_optional %}}
{{% /description_details %}}
{{% /description_list %}}

{{% notice %}}
**Notice**: A cardholder-initiated authorization made with `token` is strongly
authenticated (SCA in PSD2) if `token[eci]` is `05` for Visa, or `02` or `06` for
Mastercard. This is reflected in `sca` `provided` in the response.

- If `token[3dsecure][v2]` is supplied, the 3-D Secure result decides `sca` instead
  of `token[eci]`.
- A merchant-initiated or subsequent-in-series authorization is never strongly
  authenticated by `token[eci]`, as it carries the ECI of the authorization that set
  it up.
- `liable_for_fraud_disputes` is `issuer` for ECI `02` and `05`, and `merchant`
  otherwise.
{{% /notice %}}


