# Templates

File yang HARUS ada di folder ini (belum di-populate):

1. `report-template.html`  — sumber: Confluence page 3938615298 (verify page ID dgn Reza; steering v3 menyebut 3953065991 tapi itu parent page)
2. `comment-template.html` — sumber: Confluence page 3938615311

Cara populate (sekali saja, di dalam session Claude Code setelah MCP confluence connect):

    update template lokal

Claude akan fetch kedua page via `GET /wiki/api/v2/pages/{id}?body-format=storage`
dan menyimpan body storage-format ke file di atas.
