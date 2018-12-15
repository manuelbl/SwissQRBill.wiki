The *SwissQRBill* library implements version 2.0 of the [Swiss Payment Standards 2018 –
Schweizer Implementation Guidelines QR-Rechnung](https://www.paymentstandards.ch/dam/downloads/ig-qr-bill-de.pdf) ([English version](https://www.paymentstandards.ch/dam/downloads/ig-qr-bill-en.pdf)). Overall, the document is easy to understand and concise. However, there are minor contradictions and questions how to interpret the specification. They are documented on this page.

Generally, the German version seems to be source version and therefore the prime reference while the English version seems to be a translation (it has even some untranslated part).


## 1.4 Referenzdokumente

The mentioned document *Gestaltungsvorgaben und -empfehlungen für die QR- Rechnung* (style guide) is not yet available.


## 3.1 Grundsätzliches

I expect issues with QR bills printed and then sent in to bank or taken to the post office. If a PDF is printed, the PDF software usually adds a margin and then has to scale the document about 95%. So the resulting payment part and receipt don't have the expected size.

If the printed document is not scaled, then most printers have difficulty printing the entire content as they are usually unable to print on the 5 to 10mm along the edge of the sheet, in particular at the bottom of the document.


## 3.3 Papierformat und -qualität

The dimension of the payment part is given as *A6* sheet and 148mm by 105mm, omitting the fractional part of the *A6* size (148.65mm by 105.11mm), and doesn't even properly round them to the next integer number. This library uses the integer values 148mm, 105mm, 210mm and 62mm.

...to be continued...
