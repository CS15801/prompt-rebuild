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

## Vorher und nachher

Prompt, mit angehängter Umfragedatei: *"mach mir aus der umfrage ne auswertung für dana, nicht zu lang, soll gut aussehen"*

Ohne den Skill legt Claude sofort los. Er rät, was Dana braucht, wählt Länge, Aufbau und Format selbst und liefert etwa:

> **Auswertung der Umfrage: Management Summary**
> Dieser Bericht bietet einen umfassenden Überblick über die Ergebnisse der Umfrage und beleuchtet zentrale Erkenntnisse, Trends und Handlungsempfehlungen...

Mit dem Skill stellt Claude zuerst die eine Frage, an der das Ergebnis hängt:

> Wofür braucht Dana die Auswertung? Entscheidung im Meeting (empfohlen), nur zur Info, Weitergabe nach außen

Danach zeigt er den umgebauten Prompt, hier gekürzt, und erst dann folgt die Arbeit:

```
<goal>
Die Umfrage so auswerten, dass Dana im Meeting entscheiden kann,
ob das Projekt weiterläuft.
</goal>

<rules>
- Kurz halten und ansprechend gestalten.
- Nichts erfinden, fehlende Angaben mit [OFFEN] markieren.
</rules>

<assumptions>
- Word-Datei, höchstens zwei Seiten.
</assumptions>
```

Die Ausgaben oben zeigen den Unterschied beispielhaft und stammen nicht aus einem einzelnen Durchlauf. Die vollständige Vorlage steht in der [`SKILL.md`](skills/prompt-rebuild/SKILL.md).

## Installation

**Claude-App (Web, Desktop):** [prompt-rebuild.zip](https://github.com/CS15801/prompt-rebuild/raw/main/dist/prompt-rebuild.zip) herunterladen und in den Einstellungen von Claude als Skill hochladen. **Claude Code:** `git clone --depth 1 https://github.com/CS15801/prompt-rebuild.git && mkdir -p ~/.claude/skills && cp -r prompt-rebuild/skills/prompt-rebuild ~/.claude/skills/` ausführen. Danach jede Anfrage mit `/prompt-rebuild` beginnen.

## Sprachen

Die Anweisungen sind auf Englisch geschrieben. Fragen, Prompt und Ergebnis kommen in der Sprache, in der du schreibst. Nur die Namen der Tags bleiben Englisch.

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
