This version is for batch conversion.  It takes a spreadsheet (.xls format) and processes it into individual PDF documents -- one title per document, two labels on each page.

You should use `Carton_xls_template.xls` or create your own spreadsheet with the format:

    | Title | Author | CoO (Country of Origin) | ISBN | Batch | PPON (Purchase Order) | QTY | WGT |

It will convert everything to UPPERCASE, so don't worry about capitalization.  BATCH should be in the format `795R` (US only) or `795/895R` (US/CAN), because that's what the distributor we work with requires.

The labels are two per page, 4" x 6", as close to BISG compliant as I could get.  The Barcodes are in 128C format (except for the PRICE barcode) and include a 'FNC1' code.  *Not using the 'FNC1' is what causes most of the problems along the supply chain.*  Each PDF document is named by the first 6 letters of the title and then the ROW number from the spreadsheet (to avoid overwriting?).  You can add `-debug` to the command line and get more verbose messages about the conversion process.

