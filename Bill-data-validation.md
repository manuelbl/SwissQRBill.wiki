Before a QR bill payment part is generated, the bill data is validated and modified to comply with the [Swiss Implementation Guidelines QR-bill (IGQR)](https://www.paymentstandards.ch/dam/downloads/ig-qr-bill-en.pdf). The validation can also be run independently.

** Work in progress – incomplete description **

## General data modifications

* All text fields are trimmed, i.e. leading and trailing whitespace is removed.
* All text fields are normalized to Unicode Normalization Form C (NFC) before being converted to Latin 1.
  That way, umlauts and accented characters represented by two combining code points are more likely
  to become valid characters.
* In all text fields, invalid characters are replaced by either a space character (for invalid white space)
  or by a dot (for other invalid characters). If a replacement is needed, a warning is added (see below).


## Field specific data modifications

| Field | Modification |
| :---  | :---         |
| IBAN     | All whitespace removed |
| Currency | Converted to uppercase |


## Validations

| Field     | Validation     | Field Key | Result Key          | Result Type |
| :---      | :---           | :---      | :---                | :---        |
| IBAN      | Is mandatory   | account   | field_is_mandatory  | Error       |
| IBAN      | Starts with "CH" or "LI" | account | account_is_ch_li_iban | Error |
| IBAN      | Is valid IBAN number (characters, check digit) | account | account_is_valid_iban | Error |
| IBAN      | Is 21 characters long | account | account_is_valid_iban | Error |
| Currency | Is mandatory | currency | field_is_mandatory | Error |
| Creditor name | Is mandatory | creditor.name | field_is_mandatory | Error |
| All text fields | Replacement of invalid characters |      | replaced_unsupported_characters | Warning |

