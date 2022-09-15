This version is for batch conversion.  It takes a spreadsheet (.xls format) and processes it into individual PDF documents -- one title per document, two labels on each page.

You should use `Carton_xls_template.xls` or create your own spreadsheet with the format:

    | Title | Author | CoO (Country of Origin) | ISBN | Batch | PPON (Purchase Order) | Vendor Code | QTY | WGT |

It will convert everything to UPPERCASE, so don't worry about capitalization.  BATCH should be in the format `795R` (US only) or `795/895R` (US/CAN), because that's what the distributor we work with requires.

The labels are two per letter sized page, 4" x 6" for Carton_xls OR 1 label on 4x6 page for Carton_4x6.  They are as close to BISG compliant as I could get.  The Barcodes are in 128C format (except for the PRICE barcode) and include a 'FNC1' code.  *Not using the 'FNC1' is what causes most of the problems along the supply chain.*  Each PDF document is named by the first 6 letters of the title and then the ROW number from the spreadsheet (to avoid overwriting?).  You can add `-debug` to the command line and get more verbose messages about the conversion process.

You need to edit the code and change `my $publisher=` to your company name (look for the `TODO` blocks at line 28)

## Requires:

[PDF::Reuse](http://search.cpan.org/~cnighs/PDF-Reuse-0.39/lib/PDF/Reuse.pm)

[PDF::Reuse::Barcode](http://search.cpan.org/~cnighs/PDF-Reuse-Barcode-0.07/Barcode.pm)

[Barcode::Code128](http://search.cpan.org/~wrw/Barcode-Code128-2.21/lib/Barcode/Code128.pm)

[Spreadsheet::ParseExcel](http://search.cpan.org/~dougw/Spreadsheet-ParseExcel-0.65/lib/Spreadsheet/ParseExcel.pm)

[Switch](http://search.cpan.org/~chorny/Switch-2.17/Switch.pm)

## NOTES

Updated_Carton_xls can now include a VENDOR CODE after the PPON.  It's not valid in any way, beware using it outside of one specific partner that requires it.  You can leave it blank if you don't need it.  But you do need to update your xls template with the new field:

    | Title | Author | CoO (Country of Origin) | ISBN | Batch | PPON (Purchase Order) | Vendor Code | QTY | WGT |

## BUGS

The XLS document may contain UNICODE that will break things, even if you didn't type it in (see https://github.com/ABurbank70/BISG-Carton-Label/issues/8 ).  I've fixed the single quote issue, but haven't fixed EM (--) and QUOTE (") which are probably going to pop up soon....
