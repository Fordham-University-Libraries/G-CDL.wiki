## What's this OCR VS NO-OCR version, what does the app do when I upload a pdf?

Since one of the main tenet of CDL is `(6) use digital rights management to prevent copying and redistribution.` we need to try prevent users from downloading/copying the item.

As for early 2021, if you upload a pdf of scanned page images **with OCR data** and share it to a user, even with “Prevent commenters and viewers from downloading, printing, or copying files” option tuned on. The user WILL be able to hit ctrl+s on a browser and save the viewer as .html file, which WILL include the OCR text.

The obvious solution is to just don't OCR it, but what about 'accessible user' e.g. visually impaired? Since the pdf is basically images of pages from a book, s/he won't be able to use a screen reader to read it and etc.

Therefore, the solution is to:
1. serve the NO-OCR version to regular users
2. serve the WITH-OCR version to accessible users

## What's the different between 'accessible user' and 'regular user'?

Accessible users will get a pdf WITH-OCR data when they borrow an item. S/he will also be able to download it (The Marrakesh Treaty).

You can manage Accessible users at {{app}}/admin/accessible

## What's the scanning/uploading procedure for staff?

