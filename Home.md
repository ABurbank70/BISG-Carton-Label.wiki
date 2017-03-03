    Name
      cartonlabel (standalone)

    Synopsys
      Generate a BISAC (or BISG) carton label

    Required Modules
    *   perl-tk Tk -- available from CPAN, but it's much easier to install
        using a package manager like "sudo apt-get install perl-tk". If
        using Activestate Perl (on Windows) note that Tkx is installed, but
        this program requires pure Tk. It may not be available in your
        version of Activestate. OSX requires some extra tinkering to get a
        working X window to draw in - but it should prompt the user to
        install those parts as needed.

    *   PDF::Reuse This adds the data to the PDF form. It uses three main
        font sizes, 14, 12, and 10, as noted in most guidelines.

    *   PDF::Reuse::Barcode This is what creates the barcodes to insert into
        the PDF. It can do several kinds, but the label only needs CODE128
        provided by Barcode::Code128. It won't export the 'FNC1' properly,
        however, so 'chr(0x07)' is used instead. The author of
        PDF::Reuse::Barcode seemed shocked that anyone would need that...

    Notes
    The ISBN is converted into a GTIN by adding a 1, chopping off the last
    digit, and making a new checksum. The price should be entered in as a
    batch (that may be specific to our partner), so $8.95 should be entered
    as 895R. If it has a CAN price, it would be 895/995R. However, only the
    US price is encoded in the barcode. Add '-debug' to the command line to
    see some (kind-of) useful information about what's going on behind the
    scenes.

    TODO
    Validate input on entry to catch errors. Add adjustments for generic
    usage.

    Author
      Anthony Burbank, 2016

![Screenshot](https://github.com/ABurbank70/BISG-Carton-Label/blob/master/demoPDF2_small.png)
