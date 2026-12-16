# Prompt Rebuild

[English](README.md) | **Deutsch**

Ein Skill für Claude, der aus einem schnell getippten Prompt einen strukturierten Auftrag macht, nach fehlenden Angaben fragt und dann die Aufgabe erledigt.

Du tippst "mach mir aus der umfrage ne auswertung für dana, nicht zu lang". Claude liest die angehängte Datei, merkt, dass der Zweck fehlt, stellt eine Frage mit Antwortvorschlägen, zeigt den umgebauten Prompt und fängt an.

## Was er tut

1. Er prüft Nachricht, Anhänge, Chat und gespeicherte Vorgaben, bevor er etwas fragt.
2. Er sortiert die Lücken. Entscheidende werden zu Fragen, kleine zu gekennzeichneten Annahmen, der Rest fällt weg.
3. Er fragt einmal, höchstens vier Fragen, jeweils mit konkreten Antworten zur Auswahl.
4. Er zeigt den umgebauten Prompt im Codeblock. Alles Ergänzte steht unter `<assumptions>`.
5. Er erledigt die Aufgabe und prüft das Ergebnis gegen `<done_when>`.

Fehlende Fakten markiert er mit `[OFFEN]`, statt sie zu erfinden. Senden, Löschen und Bezahlen warten auf eine klare Antwort.

## Sprachen

Die Anweisungen sind auf Englisch geschrieben. Fragen, Prompt und Ergebnis kommen in der Sprache, in der du schreibst. Nur die Namen der Tags bleiben Englisch.

## Installation

**Claude Code**

```bash
git clone https://github.com/CS15801/prompt-rebuild.git
mkdir -p ~/.claude/skills
cp -r prompt-rebuild/skills/prompt-rebuild ~/.claude/skills/
```

**Claude im Web oder in der Desktop-App**

Repo als ZIP herunterladen und entpacken. Den Ordner `skills/prompt-rebuild` einzeln wieder als ZIP packen und in den Einstellungen als Skill hochladen.

## Verwendung

```
/prompt-rebuild mach mir aus der umfrage ne auswertung für dana, nicht zu lang
```

Nur den Prompt, etwa für eine andere KI:

```
/prompt-rebuild nur den Prompt, für ChatGPT: ...
```

## Grenzen

Bei Kleinkram bremst der Skill. Einfache Fragen soll er deshalb direkt beantworten, ohne Umbau.

Gedankenstriche sind im umgebauten Prompt verboten. Das ist eine Hausregel. Wer sie nicht will, löscht die Zeile in Schritt 5 der `SKILL.md`.

## Lizenz

[MIT](LICENSE)
