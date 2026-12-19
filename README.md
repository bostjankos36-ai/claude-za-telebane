# 🤖 Claude za telebane

Najpreprostejši vodnik za **Claude** in **Claude Code** — v slovenščini, brez nepotrebne navlake, kar s telefona.

👉 **Preberi ga kot spletno stran:** https://bostjankos36-ai.github.io/claude-za-telebane/

📰 **[Novosti](https://bostjankos36-ai.github.io/claude-za-telebane/novosti.html)** — kaj je novega pri Claudu, posodobljeno vsak mesec.
💡 **[Ideje](https://bostjankos36-ai.github.io/claude-za-telebane/ideje.html)** — namigi za uporabne Projects in Artifacts ter kaj je v trendu, posodobljeno vsak mesec.

## 📖 Poglavja

**Prvič?** Začni s Projects, Memory in Artifacts. Ostalo preberi, ko ga boš potrebovala.

**1. del: Aplikacija Claude** — za vsakogar

1. [Projects](https://bostjankos36-ai.github.io/claude-za-telebane/projekti.html) — mapa za eno temo
2. [Memory](https://bostjankos36-ai.github.io/claude-za-telebane/spomin.html) — Claude si zapomni bistvo
3. [Research](https://bostjankos36-ai.github.io/claude-za-telebane/raziskava.html) — sveže informacije s spleta
4. [Artifacts](https://bostjankos36-ai.github.io/claude-za-telebane/artefakti.html) — strani, dokumenti in tabele, ki ostanejo
5. [Connectors](https://bostjankos36-ai.github.io/claude-za-telebane/povezave.html) — Claude v tvojih aplikacijah
6. [Skills](https://bostjankos36-ai.github.io/claude-za-telebane/vescine.html) — recepti za Clauda
7. [Scheduled tasks](https://bostjankos36-ai.github.io/claude-za-telebane/opravila.html) — Claude dela, ko te ni

**2. del: Claude Code** — za delo z GitHub repozitorijem

8. [Claude Code](https://bostjankos36-ai.github.io/claude-za-telebane/koda.html) — CLAUDE.md, commands, subagents, skills (spodaj)
9. [GitHub Pages](https://bostjankos36-ai.github.io/claude-za-telebane/stran.html) — tvoja prva spletna stran s telefona

---

## Claude Code na kratko

> Ideja: namesto da Claudu vsakič vse razlagaš od začetka, mu pustiš v projektu nekaj datotek z navodili. Potem dela bolje in hitreje.

---

## 📁 Kaj je v tem repozitoriju

```
claude-za-telebane/
├── README.md                  ← ta vodnik
├── CLAUDE.md                  ← "pravila hiše" za Clauda
├── index.html                 ← začetna stran s kazalom
├── *.html, stil.css           ← poglavja spletne strani
└── .claude/
    ├── commands/
    │   ├── razlozi.md         ← command /razlozi
    │   └── shrani.md          ← command /shrani
    ├── agents/
    │   └── pregledovalec.md   ← pomočnik, ki pregleda kodo
    └── skills/
        └── preveri-kodo/
            └── SKILL.md       ← skill za preverjanje
```

Datoteke v `CLAUDE.md` in `.claude/` so navadno besedilo (Markdown). Lahko jih kopiraš v svoj projekt in prilagodiš.

---

## 🧱 4 osnovni gradniki

| Gradnik | Kje je | Čemu služi |
|---|---|---|
| **CLAUDE.md** | koren projekta | Pravila, ki jih Claude prebere **vedno**. Kot listek na hladilniku. |
| **Commands** | `.claude/commands/` | Bližnjice. Napišeš `/razlozi` namesto dolgega navodila. |
| **Subagents** | `.claude/agents/` | Pomočniki z eno nalogo (npr. samo pregled kode). |
| **Skills** | `.claude/skills/ime/SKILL.md` | Recepti, ki jih Claude uporabi sam, ko so potrebni. |

---

## ✅ 10 nasvetov za telebane

1. **Najprej načrt, potem koda.** Reci: *"Najprej mi napiši načrt, ne spreminjaj še ničesar."*
2. **Ena naloga naenkrat.** Majhne prošnje = manj napak.
3. **Bodi konkreten.** Ne *"popravi stran"*, ampak *"gumb Shrani ne dela na telefonu"*.
4. **Pokaži primer.** Slika zaslona ali primer pove več kot opis.
5. **CLAUDE.md naj bo kratek.** Samo pravila, ki res veljajo vedno.
6. **Ko se ponavljaš → naredi command.** Če isto prosiš 3-krat, to sodi v `.claude/commands/`.
7. **Preveri, ne zaupaj na slepo.** Reci: *"Preizkusi, ali dela, in mi pokaži."*
8. **Shranjuj pogosto (commit).** Tako se lahko vedno vrneš nazaj. Bližnjica: `/shrani`.
9. **Ko se zaplete → nov pogovor.** Predolg pogovor zmede tudi Clauda.
10. **Ne razumeš? Vprašaj.** Uporabi command `/razlozi`. Ni neumnih vprašanj.

---

## 🚀 Kako začeti (3 koraki)

1. Kopiraj datoteko `CLAUDE.md` in mapo `.claude/` v svoj projekt.
2. V `CLAUDE.md` popravi opis projekta in svoja pravila.
3. Odpri Claude Code v tem projektu in napiši na primer: `/razlozi index.html`

To je vse. 🎉

---

## 📚 Navdih

Po vzoru odprtokodnega vodnika [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) — tukaj v zelo poenostavljeni, slovenski obliki.
