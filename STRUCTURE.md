# Structure of oman-law

Folder names are in Arabic, the language the law is written and searched in. Each change to a text is one
commit, dated 12:00 Muscat time on the day it took effect. `git log --follow <file>` gives a text's history.

| Folder | What it holds | Path pattern |
| --- | --- | --- |
| `النظام-الأساسي-للدولة/` | the Basic Statute of the State, with its amendments | `النظام-الأساسي-للدولة/art-NNN.md` |
| `المراسيم-السلطانية/` | royal decrees and the laws they issue | `المراسيم-السلطانية/<السنة>/<رقم>.md`, or `<السنة>/<رقم>/art-NNN.md` for a law split into articles |
| `القوانين/` | laws of 1972-1975 issued as laws (قانون), before royal decrees became the form | `القوانين/<السنة>/<رقم>.md` |
| `القرارات-الوزارية/` | ministerial decisions and decisions of public authorities | `القرارات-الوزارية/<الجهة>/<السنة>/<رقم>.md` |
| `الفتاوى-القانونية/` | legal opinions of the Ministry of Justice and Legal Affairs (names removed at the source) | `الفتاوى-القانونية/<السنة>/<رقم>.md` |
| `الاتفاقيات-الدولية/` | treaties, under the year and number of the ratifying decree | `الاتفاقيات-الدولية/<السنة>/<رقم المرسوم>-<الحرف>.md` |
| `قرارات-اللجنة-العليا-كوفيد-19/` | decisions of the Supreme Committee on Covid-19 | `قرارات-اللجنة-العليا-كوفيد-19/<السنة>/<الشهر>/<اليوم>-<رقم>.md` |
| `data/`, `tools/`, `visualisations/`, `vulnerabilities/` | tables, scripts and reports about the record | |

Inside a law split into articles: `art-001.md`, ... (`art-004-bis.md`, `art-004-bis-2.md` for inserted articles),
`isdar-001.md`, ... for the articles of the issuing decree, `preamble.md` and `README.md`.

A decree or decision as a whole is one file. When it is amended and an amended text is published, that text is a new
commit on the same file, dated by the day the last amendment took effect; an amendment that only corrects the text
(استدراك) has `Kind: correction`.

Decrees and orders about named people (appointments, transfers, honours, retirements, citizenship) are not included.

Every commit carries `Kind:`, `In-force:` and `In-force-basis:` (the clause that sets the day: from issue, from
publication in the Official Gazette, from the day after publication, ...). A text whose in-force day cannot be read
is not committed.

Until 2026-11-26 the folders were `rd/<year>/<number>/`, `nizam-asasi/`, `qanun-al-jaza/` and `himayat-al-bayanat/`;
they were renamed in one commit (file names unchanged), and `data/paths.json` maps each act id to its folder.
