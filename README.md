# Læstadiansk prekensøk

Et globalt søk og en kryssreferanse for prekenene til L.L. Læstadius. Finn en preken og se hvor den står i de ulike prekensamlingene: norske, svenske, finske, samiske, tyske og amerikanske.

**Åpne appen:** https://prekensok.github.io/

Appen finnes på norsk, svensk, finsk og engelsk. Velg språk øverst til høyre, eller bruk en direkte lenke:
[svenska](https://prekensok.github.io/?lang=sv) · [suomi](https://prekensok.github.io/?lang=fi) · [English](https://prekensok.github.io/?lang=en).
Bibelbøkene vises med forkortelser på valgt språk, og søket forstår norske, svenske, finske og engelske forkortelser (f.eks. `Luk 15`, `Luuk 15`, `Luke 15`, `Gen 3:15`).

Du kan søke på
- bibeltekst: `Matt 11,2`, `Sal 42,8` (svenske og norske bokforkortelser virker begge)
- søndag eller anledning: `påskedag`, `advent`
- stikkord fra Peltomaas register (svensk): `Absalom`
- samling og nummer: `RRS 83`, `Br 26B`, `Bø 22`, `PI no 12`, `PI sv 12`, `SW 17B`, `NP 3`, `Saarnat 14`, `AK 19`
- bare et nummer: `83` (finner nummeret i alle samlingene)

## Samlinger
| Forkortelse | Samling |
|---|---|
| PI no | Postille I (Biblioteca Laestadiana 2026), norsk |
| PI sv | Postilla I (Biblioteca Laestadiana 2026), svensk |
| RRS | Prekensamling I–III, R. Rustholkarhu-Sund |
| Br | Kirkepostille, A. Brune |
| Bø | Tredje Postille, A. Børresen |
| Saarnat | Saarnat I–III |
| Samlade | Samlade predikningar I–VI |
| Panula | Postilla I–II, A.K. Panula (sidetall) |
| Häkli | Saarnoja, E. Häkli (sidetall) |
| Pieni | Pieni Saarnakokoelma |
| SW / FR | Postilla og Fadersrösten, S. Wettainen |
| JH / PB / JP | Hellman, Boreman, Pietiläinen |
| PW | Poasttal, P. Wigelius (nordsamisk) |
| AK | Sárne, A. Kintel (lulesamisk, 1993, 3 prekener; sidetall etter Peltomaa) |
| D | Predikten, J. Heinonen (tysk) |
| HP / NP / III / IV / V | House, New, Third, Fourth og Fifth Postilla |

## Kilder og data (`data/`)
- `peltomaa-predikotextregister.tsv`: Lauri Peltomaa, *Predikotextregister* (2003), side 8–45, lest maskinelt (OCR) fra skannede sider. Det kan finnes lesefeil.
- `postille1-kryssreferanse.txt`: «Kryssreferanser til andre postiller», Postille I s. 796 (PI | Saa | SW | RRS | Eng).
- `postilla1-svensk.tsv`: «Innehållsförteckning» i den svenske Postilla I (nr. | søndag | innledningstekst | evangelietekst | side), skrevet av slik den er trykt. De 141 prekenene har samme nummer som i den norske Postille I.
- `brune-kirkepostille-1-32.txt`: søndag, år og tekst for Brunes *Kirkepostille* nr. 1–32 (fra OCR).
- `prekener.js`: den samlede databasen som appen bruker, generert fra kildene over. Søndager og tekster for RRS og Postille I kommer fra registrene deres.

Saa-kolonnen i Postille I-tabellen («Saarnat og Samlade Predikningar») vises som to separate referanser med samme nummer. Nummeret stemmer med Saarnat-nummeret hos Peltomaa for 133 av 137 prekener.

Se også [Læstadianske prekensamlinger på Wikipedia](https://no.wikipedia.org/wiki/L%C3%A6stadianske_prekensamlinger).
