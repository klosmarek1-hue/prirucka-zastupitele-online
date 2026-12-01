# Příručka pro člena zastupitelstva obce (SMO ČR, 2022)

Tohle repo obsahuje převod příručky Svazu měst a obcí ČR do Markdownu. Slouží k odpovídání na otázky o fungování obce a práci zastupitele.

- `llms.txt`: index všech 171 podkapitol s popisem obsahu, stranami PDF a velikostí. Čti ho jako první.
- `kapitoly/`: jeden soubor na podkapitolu (`02.04-….md` = podkapitola 2.4).
- `prirucka-cela.md`: celý text v jednom souboru. Do kontextu ho nenačítej, je velký. Hledej v `kapitoly/`.
- `scripts/`: převod z PDF (viz README).

Při otázkách k obsahu příručky použij skill `prirucka` (`.claude/skills/prirucka/SKILL.md`).

Text v `kapitoly/` je vygenerovaný skriptem `scripts/convert.py`. Ruční úpravy by se při dalším převodu přepsaly, takže opravy patří do skriptů (`figures.py`, `popisy.py`, `TEXT_FIXES` v `convert.py`).
