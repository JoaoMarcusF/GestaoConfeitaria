# PDF text is extracted by pdf.js in the shared web UI and interpreted in Kotlin

Notas can be imported from text-based PDFs (DANFE NFC-e, DANFE NF-e, and the SEFAZ consultation page saved as PDF). pdf.js, bundled in `shared-assets/web/`, only extracts the text lines and their positions, so the phone and the computer run one implementation and the import works offline. Turning those lines into a Nota happens in `core/` (`Importadores`), like the XML import, so the parser is covered by ordinary Gradle tests without adding Node to the build.

## Considered Options

- **Kotlin PDF libraries per platform** (PDFBox on desktop, an Android port on the phone): rejected because it means two dependencies kept in step and breaks `core/`'s rule of having no dependencies.
- **Extract only the chave de acesso and consult SEFAZ**: rejected because it needs internet and only works for NFC-e; an NF-e has no public consultation page.

## Consequences

- PDFs without a text layer (scans) are not read this way. A paper cupom goes through its QR code or, on Android, through reading the printed cupom with the camera.
- pdf.js adds roughly 1 MB to the assets shipped in both apps.
