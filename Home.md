# <a name="Overview"></a>Overview

This project contains a collection of PDF publishing tools and helpers :

*   Book Publisher
*   PDF Book Builder
*   Open Office Doc Converter
*   Open Office Report Builder

See [GettingStarted](https://code.google.com/p/pdf-pub-tools/wiki/GettingStarted), [Usage](https://code.google.com/p/pdf-pub-tools/wiki/Usage) and [References](https://code.google.com/p/pdf-pub-tools/wiki/References).

## <a name="PDF_Publishing_Tools"></a>PDF Publishing Tools

### <a name="Book_Publisher"></a>Book Publisher

The primary publishing tool is the Book Publisher, which creates a PDF book from a collection of Open Office documents (odt,odp) and/or PDF docs (pdf) and assembles them into a 2-up book with page numbers and a Table of Contents (TOC).

### <a name="PDF_Book_Builder"></a>PDF Book Builder

This tool assembles a collection of PDF documents into a 2-up book.

### <a name="Open_Office_Doc_Converter"></a>Open Office Doc Converter

This helper is a simple facade for [JODConverter](http://code.google.com/p/jodconverter/).

### <a name="Open_Office_Report_Builder"></a>Open Office Report Builder

This helper is a simple facade for [JODReports](http://jodreports.sourceforge.net/).

# <a name="Dependencies"></a>Dependencies

To build the tools, you will require JDK 1.5+.

To run the tools, you will required JRE 1.5+. This project depends upon several key third-party libraries, including:

*   [JODConverter](http://code.google.com/p/jodconverter/)

*   [JODReports](http://jodreports.sourceforge.net/)

*   [iText](http://itextpdf.com/)

The Book Publisher is dependent at runtime upon Open Office running in "headless" mode (i.e. without a GUI). For more details on running in "headless" mode , see these links:

*   [Open Office](http://www.openoffice.org/)

*   [Using Open Office headless](http://www.oooforum.org/forum/viewtopic.phtml?t=11890)

The JODConverter library provides an interface to Open Office for converting between document formats (i.e. ODT or ODP to PDF).

# <a name="License"></a>License

This project is licensed according to the [GNU General Public License](http://www.gnu.org/copyleft/gpl.html) at [http://www.gnu.org/copyleft/gpl.html](http://www.gnu.org/copyleft/gpl.html).

# Background

The pdf-pub-tools project was migrated from Google Code 

[https://code.google.com/p/pdf-pub-tools/]

to GitHub

[https://github.com/timtelcik](https://github.com/timtelcik)

due to the pending shutdown of Google Code as per this [announcement](http://google-opensource.blogspot.com.au/2015/03/farewell-to-google-code.html%7C).
