# Gestão Confeitaria

Financial control for a confectionery business: what was bought, what each recipe costs, and what was sold, kept identical across the owner's phones and computer.

## Language

### Purchases

**Nota**:
A record of one purchase: supplier, date, items and total. Most come from a Brazilian fiscal document (NFC-e cupom or NF-e); some are entered by hand.
_Avoid_: Recipe, receipt, cupom, nota fiscal (when meaning the record in the app)

**Chave de acesso**:
The 44-digit number that uniquely identifies a fiscal document. A Nota from a fiscal document is identified by its chave de acesso.
_Avoid_: Key, código da nota

**DANFE**:
The printable rendering of a fiscal document (NFC-e cupom or A4 NF-e), often delivered as a PDF. It describes the same purchase as the fiscal document but is not the document itself.
_Avoid_: Nota (when meaning the paper or PDF), cupom PDF

**SEFAZ**:
The state Secretaria de Fazenda whose public consultation page shows an NFC-e's contents. For this business, SEFAZ-RJ.
_Avoid_: Ministério da Fazenda, Receita Federal

### Devices

**Aparelho principal**:
The one computer chosen to hold the reference copy of the data; while it exists, every other device syncs only with it. Optional, and at most one at a time.
_Avoid_: Main device, servidor, master, host

**Alteração não aplicada**:
An edit a device made that the Aparelho principal refused because its own copy of that record had changed since. It stays on the device until applied again or discarded.
_Avoid_: Conflict, rejected change

### Costing

**Insumo**:
Something bought to make products, as it appears across Notas, with its package content and tabled price.
_Avoid_: Ingredient (when meaning the purchased item), produto

**Receita**:
A recipe card: Insumos with quantities, indirect costs, labour and margin, giving a cost and selling price.
_Avoid_: Recipe (when meaning a purchase), ficha (alone)
