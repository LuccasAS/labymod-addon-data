# FreakyVille Official: data

Alle versioner af addonet henter de samme filer og ser alt, hvad der står i dem. Ændres en værdi (fx en cooldown), får alle versioner den nye værdi.

## Formatet: `schema`

`schema` i `manifest.json` hæves kun, når et felt skifter betydning eller forsvinder. En version af addonet, der ikke kender det nye nummer, bruger sin indbyggede kopi og beder spilleren opdatere addonet.
