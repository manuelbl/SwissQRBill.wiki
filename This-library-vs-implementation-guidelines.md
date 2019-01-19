The *SwissQRBill* library implements version 2.0 of the [Swiss Payment Standards 2018 –
Schweizer Implementation Guidelines QR-Rechnung](https://www.paymentstandards.ch/dam/downloads/ig-qr-bill-de.pdf) ([English version](https://www.paymentstandards.ch/dam/downloads/ig-qr-bill-en.pdf)). Overall, the document is easy to understand and concise. However, there are minor contradictions and questions how to interpret the specification. This page details how this library implements parts of the specification with room for interpretation.

Generally, the German version seems to be source version and therefore the prime reference while the English version seems to be a translation (it has even some untranslated part).


## 1.4 Referenzdokumente / Reference documents

The mentioned document *Gestaltungsvorgaben und -empfehlungen für die QR- Rechnung* (style guide) is not yet available.


## 3.3 Papierformat und -qualität / Paper format and quality

The dimension of the payment part is given as *A6* sheet and 148mm by 105mm, thus omitting the fractional part of the *A6* size (148.65mm by 105.11mm) and incorrectly rounding it to the nearest integer number. This library uses the integer values 148mm, 105mm, 210mm and 62mm.


## 3.5.3 Bereich Betrag / Amount section — 3.5.4 Bereich Angaben / Information section

The specification says to use a line width of 0.75pt for the corner marks and refers to graphics file that can be downloaded. These files use a line width of 0.8pt. This library uses 0.75pt.


## 3.5.4 Bereich Angaben / Information section

This chapter says that the fields *Ustrd* (unstructured message) and *StrdBkginf* (bill information) combined must not exceed 140 characters. Chapter 4.3.3 *Datenelemente in der QR-Rechnung* however allows 140 character for each of them. This library follows chapter 4.3.3.

The chapter does not give any details how the address should be displayed. While a Swiss address street before house number and postal code before town, it's the other way round in the UK or in the USA. So should foreign addresses be displayed according to Swiss convention or according to the convention of the respective country? This library always uses the Swiss convention.

And what about the country code? None of the examples shows a country. It's only part of the data embedded in the QR code. This library shows the country code at the start of the address line with postal code and town for all countries except Switzerland and Liechtenstein.


## 3.7 Hinweise zur QR-Rechnung im PDF-Format / Notes about the QR-bill in PDF format

Issues are to be expected with QR bills printed and then sent in to bank for processing or taken to the post office. PDF software usually adds an additional margin to the document and then scales it to 95% to fit on the sheet. So the resulting payment part and receipt don't have the expected size. It will be impossible to teach people to do it correctly.

Even if the printed document is not scaled, the next problem might arise: most printers have difficulties printing close to the edge of the paper, in particular at the bottom of the document. So they will likely omit text close to the edge.

If the bill is printed on a sheet of paper without perforation, either a scissors symbol or the text "Separate before paying in" must be printed on or close to the separation lines. This library uses a scissors symbol.


## 4.2.1 Zeichensatz / Character set

The specification says to use UTF-8 as the encoding – without being any more specific. It probably refers to how the QR code should be encoded. If so, this should have been specified in chapter 5. If not, it makes no sense as the QR bill is about different output formats such as paper (no encoding), SVG (all XML encodings are valid), PDF (uses its own encoding mechanisms), PDF (no encoding) etc. 

Even if it refers to the QR code encoding, that's not how QR codes work. They can split text into several segments. Each segment is then encoded with the optimal mode in order to achieve the minimal length. The numeric mode, which can only encode digits, is the most efficient and should be applied to parts of the text. Any QR code scanner will still be able to read the QR code.

This library stays on the safe side and uses a single segment encoded in byte mode (interpreted as UTF-8) and does not optimize for minimal bit length.


## 4.2.3 Element Trennzeichen / Separator element

The text embedded in the QR code can use LF or CR + LF as separator. This library uses LF when generating the QR code text as a simple measure to reduce the bit length of the QR code and increase the size of the individual blocks. It can process both types of separator when processing the embedded text. (Using a sequence of two characters as a separator was a major mistake in MS-DOS and should never have been allowed in the QR bill standard.)


## 4.2.4 Lieferung von Datenelementen / Delivery of the data elements

This rule is interpreted such that there is always a linefeed after the *trailer* field as the subsequent *bill information* field is not of type A and therefore always present. The line feed after the *bill information* field is omitted if it is the last field, i.e. if no alternative schemes are present.

Unfortunately, the examples in Appendix A always include the alternative scheme fields even if they are empty. This library only includes them if they have a value and only as many as they have a value.


## 4.4.3 Zusätzliche Informationen / Additional information

The same as chapter 3.5.4, this chapter says that the fields *Ustrd* (unstructured message) and *StrdBkginf* (bill information) combined must not exceed 140 characters. Chapter 4.3.3 *Datenelemente in der QR-Rechnung* however allows 140 character for each of them. This library follows chapter 4.3.3.

The chapter additionally says that the first two characters of the bill information are reserved as a code for the rule how to interpret the rest of the field value. It should probably say the two characters following "//" (slash slash).


## 4.4.4 Alternative Verfahren / Alternative schemes

This chapter does not mention where the names of the alternative procedures are coming from. They aren't a fixed label and they aren't part of the QR code data. It is obviously assumed that whoever generates the QR bill and adds alternative procedures knows the name – which makes sense. However, it's the only element on the QR bill that cannot easily be reproduced by scanning the QR code and generating a new QR payment part and receipt. (The language is also missing. So a regenerated QR bill might be in a different language.)


## 5.3 Modul Mindestgrösse / Minimum module size

This chapter makes no sense. The QR code must be 46mm by 46mm in size and the error correction level and data content is given. Therefore, module size is a result of the other parameters and cannot be chosen. 

For the maximum QR code with 117 by 117 modules, the smallest module size becomes 0.39mm, slightly below the *recommended* value.


## 5.4 Abmessung des Swiss QR Code beim Ausdruck / Measurements of the Swiss QR Code for printing

This chapter mandates the use of vector graphics to scale the QR code. Does this rule out the use of pixel graphics format at all? This library supports PNG as well and describes that a sufficient high resolution should be used (about 200dpi or higher). By implementing a *Canvas* class, additional pixel formats can be supported.


## 5.4.2 Erkennungszeichen / Recognition characters

In order to place the Swiss cross in the center of the QR code, this library first removes all modules that would overlap with the Swiss cross (or rather with an area of 7mm by 7mm). All remaining modules are fully visible and not hidden under the cross or partially cut off by the white margin around the cross.


## Appendix A: Beispiele / Examples

The QR code in the examples has a strange horizontal alignment. This library left aligns it with the title and amount section. It still fulfils the requirement of 5mm white space.

In the tables of examples all fields are included even if they are empty. In the QR code of the sample examples, the empty alternative scheme fields are omitted. This library only includes the alternative scheme fields if they have a value.

The first full examples with two alternative schemes seems to have an invalid QR code. The text embedded in the QR code ends with a line feed even though the last field is not supposed to have one.
