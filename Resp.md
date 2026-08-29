Fertig — ich habe alle 22 offenen Issues, die geschlossenen Issues/PRs und den aktuellen Code-Stand gegen deine Notizen gehalten. Das Gesamtbild vorweg: **Die Issues sind überwiegend gut und decken die Notizen zu großen Teilen ab. Redundant sind vor allem die sechs Review-Befunde rund um die Betragsvalidierung (#46–#53), dort lässt sich von sechs auf drei kürzen. Vier Themen aus deinen Notizen fehlen dagegen komplett, und zwei Notizen sind schon erledigt, ohne dass du es gemerkt hast.**

## Schon erledigt — dazu braucht es kein Issue mehr

- **„Werte mit 0 sollen funktionieren"** — bereits behoben. Deine Notiz zitiert noch `[Range(0.01, …)]`; im Code steht inzwischen `[Range(0.0, 10_000_000.0)]` (`DamageListingDto.cs:23`). Das war Issue #27, geschlossen über PR #44 („0,00 EUR ist eine Schadensposition").
- **Bug „Mandant-Card auf altem Stand nach Zentralruf-Dialog"** — war Issue #26, geschlossen über PR #43 („Angelegter Mandant landet auf jedem Weg in der Karte").
- **„E-Mail in Outlook öffnen"** — gibt es schon: PR #20 „E-Mail-Versand: senden oder als Entwurf in Outlook öffnen" ist gemerged. Der Teil deiner Outlook-Frage ist also beantwortet.
- **Standardpositionen der Schadensaufstellung** (#30) ist nicht nur erfasst, sondern gerade in Arbeit — dein aktueller Branch `feature/standardpositionen-schadensaufstellung` enthält bereits `standard_schadenspositionen.dart` und das „+"-Menü.

## Redundanz: die sechs Review-Befunde zur Betragsvalidierung

#46, #47, #48, #51, #52, #53 stammen alle aus dem Review zu PR #44 und überlappen stark. Vorschlag, von sechs auf drei zu kürzen:

| Issue                                           | Vorschlag                          | Begründung                                                                                                                                                                                                                                                                                                                        |
| ----------------------------------------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| #46 (aus `1.5` werden 15,00 €)                  | **Behalten, mit #51 verschmelzen** | Beide ändern dieselbe Stelle (`_parseAmount` + `schadenspositionen_pruefung.dart`) und verweisen in ihrer „Abgrenzung" schon aufeinander. Ein PR erledigt beide zwangsläufig zusammen. #46 als führendes Issue, die Akzeptanzkriterien aus #51 (Zeile markieren statt lautlos verwerfen) hineinziehen, #51 mit Verweis schließen. |
| #51 (Position verschwindet lautlos)             | **In #46 aufgehen lassen**         | s. o. — fachlich der gefährlichere Fall (fehlende Forderung im Anspruchsschreiben), gehört daher prominent in den Titel des verschmolzenen Issues.                                                                                                                                                                                |
| #52 (Gebührensatz/Overrides ohne Zeilenprüfung) | **Behalten**                       | Echter, im Alltag erreichbarer Fehler (`0` im Gebührensatz → allgemeine Fehlermeldung ohne Feldmarkierung). Eigenständig genug.                                                                                                                                                                                                   |
| #47 (Summe > 100 Mio. € bricht Vorschau)        | **Schließen oder parken**          | Elf Positionen à 10 Mio. € bei einem Verkehrsunfallmandat — das Issue sagt selbst „jenseits des Denkbaren". Der brauchbare Rest (fehlendes `MaxLength` an `Items`) ist eine Checkbox-Zeile, die man #52 oder #53 mitgeben kann.                                                                                                   |
| #48 (Regel liegt in der Präsentationsschicht)   | **Schließen**                      | Reine Architektur-Diskussion ohne sichtbaren Defekt; das Backend-`[Range]` fängt jeden anderen Erzeuger ohnehin ab. Die Entscheidung („Regel bleibt vorn + Netz hinten") als Zweizeiler in die Fallstricke-Notiz des Features schreiben, dann ist der Gedanke konserviert, ohne ein Issue offen zu halten.                        |
| #53 (tote ModelState-Zweige)                    | **Behalten, niedrig priorisieren** | Sauber geschnitten und entscheidungsreif, aber toter Code ohne Alltagsfolge, sobald #52 die Eingaben vorn abfängt.                                                                                                                                                                                                                |

## Deine Notizen, die noch kein Issue haben — hier lohnen neue

1. **E-Mail-Vorlagen + Grußformel** (deine Beobachtung aus der Kanzlei). Ein Issue „E-Mail-Vorlagen beim Versand" mit: wählbare Vorlage, Signatur, Grußbaustein nach der Anrede. Ein wichtiger Hinweis zur Religions-Idee: **Die Religion des Mandanten in der Datenbank zu speichern ist ein besonderes personenbezogenes Datum (Art. 9 DSGVO)** — gerade für eine Kanzlei heikel. Dasselbe Ziel erreicht ein freies optionales Feld **„persönliche Grußformel"** am Mandanten („Salamu aleikum", „Sat Sri Akal", leer = kein Zusatz), ohne irgendjemanden zu kategorisieren. So würde ich das Issue formulieren.
2. **Anhänge per Drag & Drop aus Outlook.** Eigenes Issue wert, mit technischem Warnhinweis: Outlook liefert beim Ziehen **keine Dateipfade**, sondern die OLE-Formate `FileGroupDescriptorW`/`FileContents` — Standard-Flutter-Drop-Pakete können das nicht, es braucht einen Windows-spezifischen Handler. Das gehört ins Issue, sonst unterschätzt es jeder auf den ersten Blick.
3. **Snackbar-Konzept** (verdeckt Buttons, verschwindet hinter Dialogen). Ein Issue „Rückmeldungen ohne Blockieren": kurze Bestätigungen als nicht-blockierende Einblendung, die nie über Bedienelementen liegt, und keine Snackbar, solange ein Dialog offen ist (Meldung dann in den Dialog selbst). Das ist ein Querschnittsthema — als ein Issue mit Bestandsaufnahme der Aufrufstellen sinnvoller als viele Einzelfixes.
4. **Schriftgröße anheben.** Eigenes Issue, bewusst getrennt von #28 (dessen Abgrenzung verlangt das sogar): zentrale `TextTheme`-Anhebung statt Einzelstellen, mit der Auflage, die Widget-Tests auf Render-Overflows laufen zu lassen.
5. **Platzhalter „Kennzeichen" → „Gegnerkennzeichen".** Fehlt. Passt thematisch als Ergänzung zu #17 (dort geht es genau um die Verwechslung Mandanten- vs. Gegnerkennzeichen) oder als kleines eigenes Issue. Wichtig hinein: Bestandsvorlagen enthalten `{{Kennzeichen}}` — die Ersetzung muss **beide Namen** weiter bedienen, sonst bricht jede existierende Word-Datei.


## Kleinere Korrekturen an bestehenden Issues

- **#50 hat keine Labels** — dabei ist es der schwerste offene Befund (ein bestehender Mandant wird durch Umbenennen stillschweigend überschrieben, alle verknüpften Vorgänge zeigen auf den falschen Menschen). Labels `bug, dart` setzen und die fachliche Frage (Verknüpfung lösen vs. bewusst umbenennen) entscheiden — das ist eine Ein-Satz-Antwort von dir, die das Issue umsetzbar macht.
- **#18 vs. deine Notiz: 4 oder 5 Wochen?** Das Issue dokumentiert die heutige Regel als „heute + 5 Wochen" für `zahlungsfrist`, deine Notiz sagt „HGN-Frist = heute + 4 Wochen". Die einstellbare Vorbelegung aus #18 löst das strukturell, aber der **richtige Standardwert** sollte im Issue stehen — kläre kurz, welcher Wert der gewollte ist.
- **Deine Notizen „alle Erforderlich-Checkboxen auswählen" und „alle Platzhalter als Felder übernehmen, übernommene farblich markieren"** sind durch #35 Teil 3 bereits abgedeckt („Alle übernehmen"-Knopf, abgesetzte Chips, Zählzeile). Deine Idee „nicht doppelt vorkommende standardmäßig nicht erforderlich" wird durch die Kernentscheidung von #35 sogar überflüssig: Die Pflicht wird je gewählter Word-Datei abgeleitet, ein Feld, das nur in einer Datei vorkommt, blockiert die andere nie. Kein neues Issue nötig.

## Reihenfolge-Empfehlung

Es gibt drei explizite Abhängigkeiten, die die Reihenfolge vorgeben: **#35 vor #36** (steht so in #36), **#33 vor #39** (relative Pfade sind die Voraussetzung der Arbeitsplatz-Übergabe), und **#38 vor #32** (ob im Dateinamen das Zeichen steht, klärt #38). Danach würde ich so priorisieren:

1. **Datenverlust/Geldfehler zuerst:** #37 (Eingabestand), #46+#51 (Beträge), #50 (Mandant überschrieben)
2. **Alltagsblocker:** #19 (4000 Ordner), #35 (tote Schaltfläche)
3. **Sichtbare Qualität:** #38, #32, #31, #36, #29, #28, #52, #18, #17 + die neuen E-Mail-/UX-Issues
4. **Infrastruktur:** #33 → #39, #40
5. **Parken/Schließen:** #47, #48 (zu), #53 (niedrig)

Wenn du willst, setze ich das direkt um: #51 in #46 einarbeiten und schließen, #47/#48 mit Begründung schließen, Labels an #50, und die vier bis fünf neuen Issues im Stil der bestehenden anlegen.