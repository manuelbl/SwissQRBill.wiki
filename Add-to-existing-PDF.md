In the process of generating the invoices for your clients, it might be useful to first generate the detailed invoice and to add the QR bill (payment part and receipt) in a separate step. The library supports this flow: it can add the QR bill to an existing PDF.

The QR bill is added at the bottom of a page, either:

* on the last page
* on a new page at the end of the document
* on a specific page


# Java

A full example can be found at https://github.com/manuelbl/SwissQRBill/tree/master/examples/append_to_pdf.

At the core, it's:

```java
Bill bill = ...; // bill data
Path invoiceWithoutQRBill = ...; // path to existing PDF
Path invoiceWithQRBill = ...; // path to new PDF
try (PDFCanvas canvas = new PDFCanvas(invoiceWithoutQRBill, PDFCanvas.LAST_PAGE)) {
    QRBill.draw(bill, canvas);
    canvas.saveAs(invoiceWithQRBill);
}
```


# .NET

To avoid further dependencies, this library implements its own simple PDF generator for generating QR bills as PDF files. However, it does not support adding to an existing PDF file.

So the use case is achieved by using a separate PDF library. There are full examples, each including a canvas implementation, for:

* [iText](https://github.com/manuelbl/SwissQRBill.NET/tree/master/Examples/iText): [iText Community](https://itextpdf.com/products/itext-community) is licensed under the AGPL. If you cannot comply with it, you need a commercial license.
* [PDFsharp](https://github.com/manuelbl/SwissQRBill.NET/tree/master/Examples/PDFsharp)
* [Awazira.Pdf](https://github.com/manuelbl/SwissQRBill.NET/tree/master/Examples/AwaziraPdf): requires .NET 10 and is not open source. See the example for license information.

The iText example consists of the [example code](https://github.com/manuelbl/SwissQRBill.NET/blob/master/Examples/iText/iText/Program.cs) as well as a [canvas implementation for iText](https://github.com/manuelbl/SwissQRBill.NET/blob/master/Examples/iText/iText/IText7Canvas.cs).

The core of the example is:

```csharp
Bill bill = ...; // bill data
string invoiceWithoutQRBill = ...; // path to existing PDF
string invoiceWithQRBill = ...; // path to new PDF
using (IText7Canvas canvas = new IText7Canvas(invoiceWithoutQRBill, invoiceWithQRBill, IText7Canvas.LastPage))
{
    QRBill.Draw(bill, canvas);
}
```
