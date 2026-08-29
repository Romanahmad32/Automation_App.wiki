Vorlage bearbeiten 
alle Erforderlich Checkboxen auswählen button.


Eingabe-stand beim Word ausfüllen zwischenspeichern. Zb. ist schon vorgekommen, dass man alles bereits eingegeben hatte, aber nur vergessen hatte ein Feld in der Formularvorlage zu "nicht Erforderlich" zu ändern oder ein Feld umzubenennen in der Formularvorlage. Dann musste man die Formularvorlage aktualisieren und die "Word Vorlagen" Seite komplett neu laden, wodurch man den gerade eingegebenen Stand komplett verloren hat. 



Standard werte bei einer Schadensaufstellung sollen sein (sie sollen standardmäßig in Tabelle ausgefüllt sein aber auch bearbeitbar und entfernbar sein):
Reparaturkosten netto nach Gutachten
Wertminderung nach Gutachten
Unkostenpauschale
Abschleppkosten / Standgeldkosten
Sachverständigenkosten

Bei der Schadensaufstellung Erstellung werte mit 0 sollen auch funktionieren. 
(1. Eine Position mit Betrag 0,00 oder negativ. DamageItemDto.Amount ist [Range(0.01, 10_000_000)] (DamageListingDto.cs:41). Das Formular filtert in damage_listing_form.dart:186 nur leere und unparsbare Beträge weg — 0 und negative Werte gehen durch, und die Summe kann dabei völlig plausibel bleiben.)


Platzhalter für Anwaltskosten nach RVG soll vorhanden sein (Damit man das Ausgerechnete einer Schadensaufstellung auch als platzhalter verwenden kann) 


Trennen zwischen Referenz und Zeichen 
bsp. 216/26 C03_EU-FE 1111 und 216/26 C03
Weil in Vorlagen und in Interner Arbeit wird oft das Zeichen verwendet, die Referenz wird zum Großteil nur für Zentralruf Zuordnung verwendet.

Name der zu speichernden Datei Aufbau:
Anspruchsschreiben an {{Name der Versicherung}} 1 {{Name der Vorlage}}


Platzhalter "Kennzeichen" soll "Gegnerkennzeichen" heißen (Ist Einheitlicher)



Beim Email versenden, soll man eine Email Vorlage auswählbar sein.
Bei einer Mandantenmail soll je nach Religion des Mandanten. Nach der Mandanten Begrüßung ein extra Religiöser Gruß angehängt werden können. Zb. Muslimisch: Salamu aleikum, oder Sikh : Sastria kal usw. oder kein extra gruß


Beim email versenden soll man die Dateien auch per drag und drop anhängen können. Also Draggen von einer Outlook mail in die App

Ich habe Beobachtet, dass in der Kanzleic aktuell Outlook verwendet wird um Mails zu Managen und zu versenden. Dabei
ist mir aufgefallen, dass es Vorkommt, dass man Anhänge einer erhaltenen Mail per Drag und drop als Anhang einer
neuen Mail (entwurf) kopiert, da diese als in den Anhang gehören. Dazu ist mir auch aufgefallen, dass die Kanzlei
auf Outlook bereits eine kleine Email Vorlage (und auch eine Signatur) gibt. Wie sollten wir dieses Problem am
besten lösen? wie können wir das Email absenden verbessern, damit es zu meiner Beobachtung passt? und können wir
auch optional einen Weg einführen, die Email in outlook zu öffnen?


Bei Vorlage erstellen alle Platzhalter als eingabefelder hinzufügen. Die die nicht doppelt vorkommen standardmäßig nicht erforderlich

Die schon übernommenen Platzhalter farblich markieren.


Bei HGn soll der Platzhalter Frist Standardmäßig das aktuelle Datum + 4 Wochen sein.

neuer Appname => Automatation Crashlaw 


Mandanten Erkennung aus dem Kanzlei Ordner verbessern => Bereits einen Chat 

-----------------------------
Beim Vorgang Starten der Button "Mandantendaten aktualisieren" / "Neuen Mandenten speichern" soll etwas größer bzw. Auffälliger sein, da das Risiko besteht, dass wenn man die Mandantendaten eingegeben hat, dass man dann vergisst den Mandanten zu speichern.

Bug: Wenn man neue Mandanten daten eingibt und dann ohne die Mandantendaten zu Speichern auf "Zentralruf-Formular ausfüllen" drückt, dann Erscheint ein Dialog welches einen Fragt, ob man den neuen Mandanten anlegen möchte, wenn man also zustimmt, ist der Mandant zwar im Hintergrund angelegt worden, aber die Card "Mandant" ist noch auf alten Stand (weil man beim "Aus Mandanten übernehmen" diesen neu angelegten Mandanten nicht mehr wählen kann. Dadurch kann man die Mandantendaten in diesem Schritt nicht mehr aktualisieren, was eigentlich gehen sollte. (erst wenn man die Seite neu lädt, ist die Card auf dem neusten Stand)


Eine Sache die mir aufgefallen ist: oft wird eine temporäre Snachbar verwendet um dem User mittzuteilen, dass etwas funktioniert hat oder ob etwas schiefgegangen ist. Problematisch wird es nur wenn die Snackbar Über einen Button angezeigt wird, den man drücken möchte und ihn somit blockiert für eine kurze Zeit. Wie können wir das mit dem Feedback besser lösen, sodass der User zwar eine Mitteilung erhält, aber nicht gehindert wird weiterzuarbeiten?
Außerdem wird manchmal eine Snackbar verwendet um den user zu Informieren wenn er gerade einen Dialog offen hat, dadurch ist die Snackbar schlechter sichtbar.


Bei einigen Buttons in der App (zumindest im Kanzlei Design) ist es visuell schwer zu unterscheiden, ob sie ausgewählt sind oder nicht, da der Kontrast zu schwach ist (man könnte vielleicht auch ein "abgehakt" Icon hinzufügen, wenn der Button ausgewählt ist) (Beispiel : "Word Vorlagen ausfüllen" => "Speichern und weiter" =>  Buttons bei "Was abgelegt wird" (Word,Pdf,Word+Pdf))

Die Textgröße an vielen Stellen ist oft etwas zu klein um den Text gut lesen zu können. Ich möchte die Schriftgröße etwas vergrößern, ohne viele render Overflows zu generieren.
