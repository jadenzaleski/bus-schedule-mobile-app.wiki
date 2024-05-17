### Preface

For our bus schedule application, one of the biggest back-end challenges will be pulling the correct bus schedule information from designated online resources and storing it in our application's databases, so that we can ultimately display it on our interface whenever a user is attempting to perform various functions concerning bus routes. This page will hold all of our research pertaining to finding a feasible way for that data extraction process.

---

### Option 1: Excel PDF-to-.CSV Conversion

Link: [Excel & PDF Data Extraction](https://www.klippa.com/en/blog/information/extract-data-from-pdf-to-excel/) - scroll down to the "Direct Import in Excel" section.

Excel has a general feature that allows a user to **manually** select a PDF file from their local directories, and choose to export any **tables** from that selected PDF. Users can export tables by page, by table, or they can select the entire document. 

Excel is not intuitive and does not have the ability to automatically merge tables that have been split across multiple pages in a PDF. This format correction will have to occur on our end. Also, after some digging it appears that there is no library that connecting Java to Excel functions with regards to what we are trying to do, so we are at this point unsure if this option is even codable based on our technologies we plan to use (SQL, Java, etc.)

---

### Option 2: Apache PDFBox Tool

Link: [Apache PDFBox Tool Downloads](https://pdfbox.apache.org/)

This appears to be one of the few options on the internet in which fulfills the following conditions:
- It is Java-based.
- It has the ability to extract data from PDFs - preliminarily, this seems to align with what we need
- It has documentation (including content for APIs) available to users
- It is free

I'm unsure if the syntax at this point is complicated, but I'm planning to do more research on it here in the future.

---

### Option 3: CORe Website Comma-Separated Text Files

Link: [CORe Regional Operative Bus Information Website](https://mobilita.regione.calabria.it/Informazioni/Informazioni) - scroll to the bottom of the page and click the "Download GTFS" link to gain access to a zip file containing a vast amount of files with bus information.

Jaden has identified CORe as a potential reliable source of information. CORe appears to be directly connected to the bus company our client uses, as well as the University of Calabria (which is where the study abrod program is hosted academically).


