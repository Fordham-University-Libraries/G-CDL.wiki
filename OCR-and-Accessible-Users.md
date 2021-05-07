## What's this OCR VS NO-OCR version, what does the app do when I upload a pdf?

Since one of the main tenet of CDL is `(6) use digital rights management to prevent copying and redistribution.` we need to try prevent users from downloading/copying the item.

As of early 2021, if you upload a pdf of scanned page images **with OCR data** and share it to a user, even with “Prevent commenters and viewers from downloading, printing, or copying files” option turned on. The user WILL be able to hit ctrl+s on a browser and save the viewer as .html file, which WILL include the OCR text.

The obvious solution is to just don't OCR it, but what about 'accessible user' e.g. visually impaired? Since the pdf is basically images of pages from a book, s/he won't be able to use a screen reader to read it and etc.

Therefore, the solution is to:
1. serve the NO-OCR version to regular users
2. serve the WITH-OCR version to accessible users

## What's the different between 'accessible user' and 'regular user'?

Accessible users will get a pdf WITH-OCR data when they borrow an item. S/he will also be able to download it (The Marrakesh Treaty).

You can manage Accessible users at {{app}}/admin/accessible

## What's the scanning/uploading procedure for staff?

1. staff scan a book, run OCR on it (e.g. with output option = "searchable image" in Acrobat), save it as a PDF
![Example of Acrobat OCR options dialog](https://web.archive.org/web/20210217220731/https://www.adobe.com/content/dam/cc1/us/en/accessibility/products/acrobat/pdf-repair-perform-ocr/1428328077528.png.img.png)
2. staff upload the PDF WITH-OCR data using the CDL app, the app will automatically create another version with OCR data stripped out

## What's actually happening when I upload the PDF
1. it'll save the pdf to a ./private_temp directory
2. it'll use [cpdf](https://github.com/coherentgraphics/cpdf-binaries) command the create another copy of the pdf with OCR data removed `cpdf -remove-all-text in.pdf -o out.pdf`.*
3. it'll upload both files to Google Drive
4. it'll delete the temp files

*This `-remove-all-text` flag will simply remove ALL/ANY text from a PDF file (IF YOU KNOW A BETTER WAY TO REMOVE OCR DATA, please [create an issue](https://github.com/Fordham-University-Libraries/G-CDL/issues/new/choose)) therefore, if you upload a pdf with text e.g. [this](https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf) all the text will be removed. -- **YOU CAN override it by toggling the 'Create a No-OCR version?' option on the upload screen**

Again, the app is designed for you to upload a pdfs of a scanned book page images.

