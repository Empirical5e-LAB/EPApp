# CAQDAS example project (ATLAS.ti)

This folder contains the ATLAS.ti project of the example study used in the article. It shows how the phenomenological framework is built and coded in a CAQDAS before the coding matrices are exported to EPApp.

| File | Content |
|---|---|
| `EPA_example_proyect.qdpx` | ATLAS.ti project in the REFI-QDA exchange format (QDPX): anonymized transcripts, quotations, codes with their experiential definitions, and code groups. |

## Open the project

The project uses the REFI-QDA exchange format (QDPX), so it can be opened in ATLAS.ti 8 or newer on Windows or Mac, and also in other CAQDAS that support this standard, such as NVivo and MAXQDA.

1. **Download the file.** Click `EPA_example_proyect.qdpx` in this folder and then the download button (*Download raw file*). Do not unzip it: ATLAS.ti reads the `.qdpx` file directly.
2. **Import it into ATLAS.ti.**
   * *If ATLAS.ti has just been opened:* click **Import Project** on the welcome screen and select the file.
   * *If a project is already open:* on Windows, go to **File → New → Import Project**; on Mac, go to **Project → Import Project**.
3. **Name the project.** ATLAS.ti suggests a name before finishing the import; you can keep it or change it. The project is then stored in your local ATLAS.ti library, and the downloaded file is no longer needed.

## What to look at in the project

* **Documents.** One document per participant interview (S1, S2, …), containing the anonymized transcript.
* **Codes.** The numeric prefix of each code indicates its family and its level in the hierarchy (e.g., `1.3.1` is a subdivision of `1.3`). Family `0` contains the structures of experience, family `1` the diachronic phases, and the remaining families the synchronic categories. The comment of each code contains its experiential definition.
* **Quotations.** Each quotation is a unified analytic unit: it carries one diachronic code (its phase) and one or more synchronic codes.

## Relation to EPApp

The coding matrices exported from this project, one per researcher, are in [`examples/phenomenology`](../examples/phenomenology) (`Coder1.xlsx`, `Coder2.xlsx`, `Coder3.xlsx`), together with the codebook and the protocol. They were exported as described in Stage 4 of the article and can be loaded directly into EPApp to reproduce the agreement report and the triangulation tables.

## Notes on the QDPX format

* QDPX contains the elements shared by all CAQDAS (documents, quotations, codes, comments, memos and groups). Some features specific to ATLAS.ti, such as certain display settings, may not be transferred.
* If the import fails, update ATLAS.ti to the latest version of your release and try again. Projects exported from newer versions cannot always be opened in older ones.
