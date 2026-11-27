How to use the tool: 

Best used with IDLE.
Prepare the PDF for indexing by splitting the PDF into three sections: the introductory matter (Roman-numbered pages), the main text (Arabic-numbered pages) and the bibliography. You can use freeware such as PDFsam for this. Name the PDF containing the main text to be indexed “buch.pdf” and the document containing the list of terms “begriffe.doc”. This avoids the need to modify the Python script.
Run the tool.

As indicated in the description, the BookIndexingTool creates a book index by automatically extracting page numbers from a book (PDF) for a predefined list of keywords and names (DOC) and assigning them to the corresponding entries. in the resulting index.txt. The tool recognises both singular and plural forms of terms, where the plural form is indicated by an “-s” suffix. It excludes headings and identifies footnotes based on font size. It also correctly handles footnotes that continue across page breaks.
