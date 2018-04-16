Before a QR bill payment part is generated, the bill data is validated and modified to comply with the [Swiss Implementation Guidelines QR-bill (IGQR)](https://www.paymentstandards.ch/dam/downloads/ig-qr-bill-en.pdf). The validation returns:

* A list of messages (either errors or warnings)
* The bill data (possibly modified)

The validation can also be run independently from the payment part generation. 


## Data modifications without warnings

The following data modifications are made silently, i.e. without adding a message to the validation result:

### General modifications

* All text fields are trimmed, i.e. leading and trailing whitespace is removed.
* All text fields are normalized to Unicode Normalization Form C (NFC) before being converted to Latin 1.
  That way, German umlauts and accented characters represented by two combining code points are more likely
  to become valid characters.

### Field specific modifications 

| Field | Modification | Remarks |
| :---  | :---         | :---    |
| IBAN     | All whitespace removed | For the visible text on the payment part, spaces are inserted again to create groups of characters. |
| Reference | All whitespace removed | For the visible text on the payment part, spaces are inserted again to create groups of characters. |
| Reference | For QR references, leading 0s are added to increase the length to 27 characters |  |
| Currency | Converted to uppercase | |
| Amount | Rounded to a multiple of 0.01 CHF or EUR | |




## Data modifications with warnings

The following modifications are made. For each affected field, a warning message is added to the validation result:

| Message key         | Error               | Affected fields |
| :---                | :---                | :---            |
| replaced_unsupported_characters | Invalid characters have been replaced by either a space character (for invalid white space) or by a dot (for other invalid characters). | All text fields |
| field_clipped | The field has been clipped to not exceed the maximum length | Additional information, all fields of creditors and debitors |


## Error messages

| Message key         | Error               | Affected fields |
| :---                | :---                | :---            |
| field_is_mandatory  | The value is *null* or empty but the field is mandatory | Mandatory and dependent fields according to IGQR 3.3.1 |
| amount_in_valid_range | The amount is either < 0.01 or > 999999999.99 | Amount |
| currency_is_chf_or_eur | The currency is neither CHF nor EUR | Currency |
| account_is_ch_li_iban | The IBAN does not start with CH or LI | IBAN |
| account_is_valid_iban | The IBAN is invalid: it uses invalid characters, has an invalid check digit or is not 21 characters long | IBAN |
| valid_iso11649_creditor_ref | The reference numbers starts with RF but is invalid: it uses invalid characters, has an invalid length or invalid check digit | Reference |
| valid_qr_ref_no | The QR reference number is invalid: it uses invalid characters, is too long or has an invalid check digit | Reference |
| mandatory_for_qr_iban | The IBAN contains a QR-IID (a number between 30000 and 31999 at positions 5 to 9), so the reference number is mandatory. However, an *null* or an empty string was found. | Reference |
| valid_country_code | The country code is invalid. Expected format: two letters | Country of creditor, ultimate creditor and debitor |

