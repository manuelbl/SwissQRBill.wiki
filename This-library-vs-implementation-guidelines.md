The *SwissQRBill* library implements version 2.0 of the [Swiss Payment Standards 2018 –
Schweizer Implementation Guidelines QR-Rechnung](https://www.paymentstandards.ch/dam/downloads/ig-qr-bill-de.pdf) ([English version](https://www.paymentstandards.ch/dam/downloads/ig-qr-bill-en.pdf)). Overall, the document is easy to understand and concise. However, there are minor contradictions and questions how to interpret the specification. This page details how this library implements parts of the specification with room for interpretation.

Generally, the German version seems to be source version and therefore the prime reference while the English version seems to be a translation (it has even some untranslated part).


## 1.4 Referenzdokumente

The mentioned document *Gestaltungsvorgaben und -empfehlungen für die QR- Rechnung* (style guide) is not yet available.


## 3.3 Papierformat und -qualität

The dimension of the payment part is given as *A6* sheet and 148mm by 105mm, thus omitting the fractional part of the *A6* size (148.65mm by 105.11mm) and incorrectly rounding it to the nearest integer number. This library uses the integer values 148mm, 105mm, 210mm and 62mm.


## 3.5.3 Bereich Betrag / 3.5.4 Bereich Angaben

The specification says to use a line width of 0.75pt for the corner marks and refers to graphics file that can be downloaded. These files use a line width of 0.8pt. This library uses 0.75pt.


## 3.5.4 Bereich Angaben

This chapter says that the fields *Ustrd* (unstructured message) and *StrdBkginf* (bill information) combined must not exceed 140 characters. Chapter 4.3.3 *Datenelemente in der QR-Rechnung* however allows 140 character for each of them. This library follows chapter 4.3.3.


## 3.7 Hinweise zur QR-Rechnung im PDF-Format

I expect issues with QR bills printed and then sent in to bank for processing or taken to the post office. PDF software usually adds an additional margin to the document and then scales it to 95% to fit on the sheet. So the resulting payment part and receipt don't have the expected size. It will be impossible to teach people to do it correctly.

Even if the printed document is not scaled, the next problem might arise: most printers have difficulties printing close to the edge of the paper, in particular at the bottom of the document. So they will likely omit text close to the edge.

If the bill is printed on a sheet of paper without perforation, either a scissors symbol or the text "Separate before paying in" must be printed on or close to the separation lines. This library uses a scissors symbol.


## 4.2.1 Zeichensatz

The specification says to use UTF-8 as the encoding – without being any more specific. It probably refers to how the QR code should be encoded. However, that's not how QR codes work. They can and should split text into several segments. Each segment is then encoded with the optimal mode in order to achieve the minimal length. The numeric mode, which can only encode digits, is the most efficient and should be applied to parts of the text. Any QR code scanner will still be able to read the QR code.

The specification should have said not to use *Extended Channel Interpretation mode segments*, which are outside the official QR code standard.

This library stays on the safe side and uses a single segment encoded in byte mode (interpreted as UTF-8) and does not optimize for minimal bit length.


## 4.2.3 Element Trennzeichen

The text embedded in the QR code can use LF or CR + LF as separator. This library uses LF when generating the QR code text as a simple measure to reduce the bit length of the QR code and increase the size of the individual blocks. It can process both types of separator when processing the embedded text. (Using a sequence of two characters as a separator was a major mistake in MS-DOS and should never have been allowed in the QR bill standard.)


## 4.2.4 Lieferung von Datenelementen

This rule is interpreted such that there is always a linefeed after the *trailer* field as the subsequent *bill information* field is not of type A and therefore always present. The line feed after the *bill information* field is omitted if it is the last field, i.e. if no alternative schemes are present.

Unfortunately, the examples in Appendix A always include the alternative scheme fields even if they are empty. This library only includes them if they have a value and only as many as they have a value.

...to be continued...
