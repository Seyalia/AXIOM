# AXIOM für Windows und Steam Deck

**[AXIOM-Launcher für Windows herunterladen (64 Bit)](https://github.com/Seyalia/AXIOM/releases/latest/download/AXIOM-Launcher.exe)**

Diese Anleitung beschreibt **AXIOM 0.3.5**. Der Windows-Launcher lädt die zuletzt freigegebene Spielversion.

[Neu in 0.3.5](#neu-in-035) · [Erster Start](#beim-ersten-start) · [Windows-Update](#auf-035-aktualisieren) · [Steam Deck](#steam-deck) · [Die erste Welle](#die-erste-welle)

Führe die **Mondwacht** oder den **Glutbund** ins Duell. Du wirbst Truppen an und stellst sie auf. Sie kämpfen in jeder Welle selbstständig. Zerstöre das gegnerische Tor, um zu gewinnen.

Für Duelle und Training über den Windows-Launcher brauchst du Internet und die Freigabe des Gastgebers. Sein PC muss online bleiben. Lasst beide Launcher bis zum Spielende geöffnet. Auf dem **Steam Deck** kannst du auch **offline trainieren**.

## Neu in 0.3.5

- Schick **Mondklinge und Schildkröte** gemeinsam auf den Hauptweg. Nach dem ersten Gegentreffer schützt die Wacht beide mit einem Schild. Schon bei der Paketwahl zeigen fünf Symbole, welche Truppen zusammen [Partnerboni](#partnerboni) auslösen können.
- Über die [Rangliste](#rangliste-und-profil) kannst du öffentliche Rangprofile öffnen. Deine letzten 30 Partien beim Gastgeber findest du unter **Mein Profil**. Für das lokale Training auf dem Deck gibt es einen eigenen [Trainingsverlauf](#trainingsverlauf).
- Im [Schlachtbericht](#schlachtberichte) vergleichst du beide Armeen am Ende der Partie und siehst, wie oft jeder Partnerbonus ausgelöst hat.
- Hat ein Kämpfer weniger als die Hälfte seiner Trefferpunkte (TP), siehst du Verletzungsspuren. Bei schweren Wunden ändert sich auch seine Haltung. Beim Heilen verschwinden die Spuren wieder. Alle 42 Truppentypen und sechs Helden haben eine eigene Todesanimation.
- Risse, lose Ziegel und Rauch zeigen Schäden an Türmen und Hauptgebäuden. Über die Sternenfurt ziehen Regenschauer, durch die Reifklamm wehen Schneeböen und in der Sonnenklamm wirbelt goldener Staub auf.

## Beim ersten Start

1. Öffne **AXIOM-Launcher.exe** und klicke auf **Installieren**. Hast du bereits Zugriff, wähle danach **Spielen**.
2. Fehlt dir die Freigabe, klicke auf **Zugriff anfragen**, sobald beide Launcher online sind. Sieht der Gastgeber kein Fenster, klickt er auf **Anfrage prüfen**.
3. Vergleicht innerhalb von zwei Minuten im direkten Gespräch das Siegel, den Namen und alle vier Zeichenblöcke. Nur wenn die Anfrage von dir kommt und alles übereinstimmt, wählt der Gastgeber **Freigeben**. Sonst wählt er **Ablehnen**.

Windows merkt sich die Freigabe für dein Konto auf diesem PC. Ist die Zeit abgelaufen, klicke auf **Erneut versuchen**. Vergleicht anschließend das neue Siegel.

Der Launcher hat keine Windows-Herausgebersignatur. Verwende nur den Download von dieser Seite. Bei Zweifeln frag vor dem Öffnen den Gastgeber.

## Auf 0.3.5 aktualisieren

Für Duelle und das Training unter Windows muss der Gastgeber seinen **privaten Spielserver separat auf 0.3.5 aktualisieren**. Die automatischen Spielupdates der Launcher lassen den Server unverändert.

Die Versionszeile zeigt die **Spielversion**. Der Gast-Launcher behält die Dateiversion **0.2.2.0**. Deine Freigabe bleibt auf demselben PC im selben Windows-Konto gültig, solange der Gastgeber den Familienschlüssel beibehält.

1. Beendet die Partie und schließt das Spiel. Öffnet die Launcher neu oder klickt auf die Versionszeile. Der Gast-Launcher **0.2.2** lädt das Spielupdate automatisch.
2. Im Gast-Launcher **0.2.0** oder **0.2.1** wählst du **Aktualisieren**. Der neue Launcher startet und lädt das Spielupdate. Bei älteren Versionen lädst du die EXE über den Link oben neu herunter.
3. Wartet, bis beide PCs **Version 0.3.5** und **Spielen** anzeigen. Der Gastgeber lässt den aktualisierten Spielserver online.
4. Sobald auf dem Gastgeber-PC **Gastgeber online** erscheint, wählt ihr beide **Spielen**.

## Steam Deck

Verbinde dein Deck mit dem Internet und starte **AXIOM über deinen bisherigen Steam-Eintrag**. Nach der Freigabe lädt der Deck-Starter **0.3.5 Revision 1** und die passenden Trainingsregeln automatisch. Du kannst den Starter aus **0.3.2 Revision 2** weiterverwenden. Deine Einstellungen bleiben erhalten. Die Datei `AXIOM-Deck.json` verarbeitet der Starter selbst.

Bei jedem Start sucht AXIOM auf GitHub nach einer neueren freigegebenen Spielversion und prüft die Signaturen der Downloads. Mit **Jetzt spielen** überspringst du den Download für diesen Start. Wenn der Download oder die Prüfung fehlschlägt, verwendet der Starter die letzte geprüfte lokale Version oder die Basisinstallation.

- **Offline trainieren** kannst du mit leeren Startoptionen. Das Spielmenü öffnet sich automatisch. Der Trainingsserver läuft auf dem Deck. Der PC des Gastgebers kann ausgeschaltet bleiben. Mit **L1 / R1** wechselst du den Gegner, mit **A** bestätigst du.
- **Für ein Duell** brauchst du Internet, eine Online-Freigabe und einen erreichbaren Gastgeber. Trage in Steam unter **Eigenschaften** als einzige Startoption `-Online` ein. Danach fragt der Starter nach dem Familiencode. Gib ihn ausschließlich im Verbindungsfenster ein. Wenn du abbrichst, beendet sich der Starter. **Steam + X** öffnet die Tastatur. Entferne `-Online` für das lokale Training wieder.

Richtest du AXIOM zum ersten Mal ein, folge der Anleitung im separaten Deck-Paket. Wenn noch kein AXIOM-Eintrag vorhanden ist, füge **AxiomDeck.exe** als Steam-fremdes Spiel hinzu und wähle eine stabile Proton-Version sowie das Gamepad-Layout in Steam Input. Für die erste Einrichtung von Proton kann Steam eine Internetverbindung benötigen.

## Duell oder Training

Klicke auf **Spielen**. Im Hauptmenü wählst du dein Volk per Klick oder mit **← / →**. Damit legst du fest, welche Helden du später anwerben kannst.

- **Zu zweit** klickt ihr beide auf **Duell suchen** oder drückt **Enter**. Mit **Esc** brichst du die Suche ab. Wünscht ihr dasselbe Volk, erhält der zweite Spieler das andere.
- **Allein** klickst du auf **Training** oder drückst **T**. Mit **B** wechselst du vorher den Gegner. **Ausgewogen** eignet sich zum Einstieg. **Ansturm** greift früh an, **Wirtschaft** setzt auf Arbeiter und **Verteidigung** sichert die Front. Bei **Überraschung** entscheidet das Los.

## Rangspiel

Öffnet beide im Hauptmenü oben rechts **Rangspiel** oder drückt **R**. Wählt dann **Rangspiel suchen** oder drückt **Enter**. Wenn einer von euch stattdessen **Duell suchen** wählt, landet ihr in getrennten Warteschlangen.

Du beginnst mit **0 Rangpunkten (RP)** in Bronze. Ein Sieg bringt **25 RP**, eine Niederlage kostet bis zu **15 RP**. Dein Stand fällt nie unter null. Bei einem Unentschieden, im normalen Duell und im Training bleibt er gleich. Nach einem gewerteten Duell zeigt der Kampfbericht dein Abzeichen, die Änderung deiner RP und einen möglichen Auf- oder Abstieg.

Alle 100 RP erreichst du den nächsten Rang. Auf **Bronze** folgen **Silber**, **Gold**, **Smaragd**, **Amethyst** und ab 500 RP **Phönix**.

Fehlt **Rangspiel**, prüft die [Versionen](#auf-035-aktualisieren). Startet das Spiel unter Windows über den Launcher und auf dem [Steam Deck](#steam-deck) mit `-Online`. Im lokalen Training ist die Rangliste geschlossen. Ist die Wertung beim Gastgeber vorübergehend nicht verfügbar, könnt ihr ein normales Duell spielen.

### Rangliste und Profil

Drücke im Hauptmenü **R** und wähle **Rangliste**. Klicke auf ein Pseudonym, um das **öffentliche Rangprofil** zu öffnen. Die Spieler beim selben Gastgeber sehen dort Platz, Rang, Punktestand, Bestwert und Bilanz. Als häufigster Trupp zählt der Truppentyp, der in den Aufstellungen am Ende der Rangspiele am häufigsten vorkam.

Unter **Mein Profil → Letzte Partien** findest du deine letzten **30 gespeicherten Partien** beim Gastgeber. Dazu zählen Rangspiele, normale Duelle und Training. **Nur du kannst deinen Verlauf öffnen.** Dein Gegner findet euer gemeinsames Duell in seinem eigenen Verlauf. Mit **Bild ↑ / ↓** blätterst du durch die Seiten.

Deine bisherigen RP bleiben erhalten. [Schlachtberichte](#schlachtberichte) gibt es für Partien ab 0.3.5.

## Trainingsverlauf

Beim **lokalen Training auf dem Steam Deck** gehst du im Hauptmenü von **Training starten** mit dem Steuerkreuz einmal nach rechts und drückst **A**. Mit **L1 / R1** blätterst du durch die Seiten. Auf der Tastatur öffnet **R** den Trainingsverlauf.

Die letzten **30 Trainingspartien** beider Völker bleiben zusammen auf dem Gerät. Das Deck lädt diese Berichte nicht in dein Onlineprofil hoch.

Damit ein Training im jeweiligen Verlauf erscheint, musst du mindestens einmal etwas kaufen und bei Spielende noch verbunden sein. Das gilt auf dem Deck und beim Gastgeber. Eine Aufgabe zählt, ein bloßer Verbindungsabbruch nicht.

## Schlachtberichte

Wähle eine Partie in deinem Profil oder im Trainingsverlauf, um den **Schlachtbericht** zu öffnen. Links siehst du deine Armee, rechts die deines Gegners.

- Die **Bilanz** fasst alle Wellen zusammen. Sie zeigt den Schaden an Truppen und Gebäuden getrennt an. An den Seiten siehst du die Helden und Gaben. Zeige auf **Partnerboni ausgelöst**, um die Zahlen für jedes Symbol zu sehen. Ein Blitz mit zwei Zielen zählt einmal.
- Die **Aufstellung** zeigt beide Heere am Spielende. Zeige auf einen Trupp, um seine Wege, Partner und erlernten Fähigkeiten zu sehen.

Mit **Q / E** oder den **Schultertasten** wechselst du zwischen beiden Ansichten. **Esc** oder **B** bringt dich zurück.

## Karte und Draft

Im Duell und im Training lost der Server zuerst die Karte aus. Unter dem geflügelten Stern siehst du den Kartennamen und die Zahl der Wege. Nach vier Sekunden beginnt der Draft.

| Karte | Wege von oben nach unten |
| --- | --- |
| Sternenfurt | Hauptweg |
| Reifklamm | Nordweg · Hauptweg |
| Sonnenklamm | Nordweg · Hauptweg · Südweg |

1. In jeder der **drei Runden** seht ihr dieselben drei Pakete. Jede Spalte ist ein Paket mit je einem Truppentyp für Haupthaus I, II und III. Neben den Porträts stehen die Kaufpreise.
2. Zeige auf eine Zeile, um unter den Paketen die Fähigkeit und die Spezialisierung der Einheit zu lesen. Mit **← / →** wechselst du das Paket, mit **↑ / ↓** die Stufe.
3. **Enter** bestätigt die markierte Spalte. Per Klick oder mit **1**, **2** oder **3** wählst du ein ganzes Paket direkt. Am Gamepad navigierst du mit dem Steuerkreuz und bestätigst mit **A**.

Deine Wahl steht sofort fest und bleibt für den Gegner verborgen. Ihr dürft beide dasselbe Paket wählen. Nach der dritten Wahl hast du neun verschiedene Truppentypen im Shop. Du kannst Truppen beider Völker kombinieren. Helden wirbst du separat an.

Im **Duell** habt ihr **30 Sekunden pro Runde**. Sobald beide gewählt haben, geht es weiter. Wer die Zeit verstreichen lässt, erhält ein zufälliges Paket. Im **Training** kannst du dir für die Wahl beliebig viel Zeit nehmen. Die Spieluhr startet mit deinem ersten Kauf.

## Partnerboni

1. Achte im [Draft](#karte-und-draft) auf den **Goldring um das kleine Symbol** am Porträt. Er zeigt einen Partner im selben Paket oder in deiner bisherigen Auswahl an. Markiere einen Trupp, damit seine Partner aufleuchten. Schon nach der zweiten Wahl hast du mindestens ein mögliches Paar.
2. Im Shop nennt **„Passt zu“** einen Partner. Kaufe zwei **verschiedene Truppentypen mit demselben Symbol** auf **demselben Weg**. Spätestens mit Haupthaus II kannst du in jeder vollständigen Auswahl ein Paar kaufen.
3. Öffne mit **A** auf der Tastatur oder **Y** am Gamepad den Armeeplaner. **„Aktiv mit“** zeigt, wer beim nächsten Abmarsch ein Paar bildet. Zeige auf das Symbol, um die Wirkung nachzulesen.

Für jeden der 42 Truppentypen gibt es einen **Einsatztipp**. Wähle im Armeeplaner einen Trupp aus und zeige auf sein Feld oder seine Angriffsbeschreibung. Der Tipp erscheint unten im Planer.

Beide Partner müssen in derselben Welle mitmarschieren. Jeder Bonus kann auf jedem Weg **einmal pro Welle** für deine Armee auslösen. Zwei Mondklingen allein bilden kein Paar. Eine dritte Einheit mit demselben Symbol gibt keinen zusätzlichen Bonus. Helden, Beschwörungen und Trugbilder zählen nicht mit.

| Symbol | Wirkung im Kampf |
| --- | --- |
| **Wacht** (Schild) | Nach dem ersten Gegentreffer erleiden bis zu zwei Partner vier Sekunden lang 25 % weniger Schaden. |
| **Wildnis** (Pfote) | Fällt ein Partner auf die Hälfte seiner TP oder darunter, erhalten die beiden am stärksten verletzten Partner je bis zu 40 TP zurück. |
| **Sturm** (Blitz) | Vom getroffenen Ziel springt ein Blitz auf bis zu zwei weitere Gegner im Umkreis von fünf Metern über. Jeder erleidet 24 Schaden. |
| **Schatten** (Auge) | Der erste Treffer schwächt das Ziel und bis zu zwei weitere Gegner im Umkreis von fünf Metern. Sie verursachen vier Sekunden lang 25 % weniger Schaden. |
| **Glut** (Flamme) | Der erste Treffer entzündet das Ziel. Es erleidet drei Sekunden lang 18 Schaden pro Sekunde. |

## Truppen kaufen und Wege wählen

Unten im Shop siehst du drei Gruppen mit je drei Porträts. Innerhalb jeder Stufe steigen die Preise von links nach rechts. Klicke zum Kaufen auf ein Porträt oder drücke die zugehörige Taste **1–9**.

| Tasten | Haupthaus | Truppentypen |
| --- | --- | --- |
| **1–3** | Stufe I · von Anfang an | 3 |
| **4–6** | Stufe II · 150 Gold | 3 weitere |
| **7–9** | Stufe III · weitere 260 Gold | 3 weitere |

Ein gesperrtes Porträt führt dich zum **Haupthaus**. Erst wenn du den Ausbau bestätigst, gibst du Gold aus. Jeden verfügbaren Trupp kannst du mehrmals kaufen, solange Gold und Plätze reichen.

Auf **Reifklamm** und **Sonnenklamm** wählst du den Weg **vor dem Kauf**. Klicke unten links auf den Wegnamen oder wechsle mit **Q / E**. Der Stern markiert deine Auswahl, anfangs den Hauptweg. Jeder Trupp bleibt in allen Wellen auf seinem Weg. Ein Wechsel gilt nur für neue Käufe. Helden nehmen immer den Hauptweg. Ein Klick auf die Minikarte bewegt die Kamera.

Auf umkämpften **Seitenbrücken** rücken Nahkämpfer nebeneinander vor, wenn genug Platz ist. Blockiert ein Verbündeter die Kurve zum gegnerischen Burghof, können Truppen kurz zurückweichen und innen vorbeiziehen.

## Die erste Welle

Du startest mit **120 Gold** und erhältst **2 Gold pro Sekunde**. Die erste Welle zieht nach **12 Sekunden** los, danach alle **25 Sekunden**.

- Für einen einfachen Start drücke zweimal **1**. Je nach Draft kaufst du zwei Frontkämpfer für zusammen 60 Gold oder zwei Schützen für zusammen 90 Gold.
- Hast du **Mondklinge und Schildkröte** im Shop, kannst du gleich die [Wacht](#partnerboni) nutzen. Kaufe zuerst die Mondklinge für 30 Gold. Nach zehn Spielsekunden hast du die 110 Gold für die Schildkröte. Kaufe sie noch vor dem Abmarsch auf demselben Weg.

Deine Truppen tragen **Blau und Mint**, die deines Gegners **Korallrot**. Das gilt für beide Völker.

- **A** öffnet den Armeeplaner. Stelle Nahkämpfer nach vorn und Fernkämpfer dahinter. Ein Klick wählt eine Einheit aus. Halte die linke Maustaste gedrückt und ziehe das Porträt auf ein anderes Feld **desselben Wegs**. Ist das Zielfeld belegt, tauschen beide Plätze. Mit **Esc** brichst du das Ziehen ab. Die Aufstellung gilt ab der nächsten Welle.
- Auf **13 Reihen × 5 Spalten** hast du **20 Truppenplätze für alle Wege zusammen**. Jeder belegte Platz schickt pro Welle einen Kämpfer los.
- Um Platz zu schaffen, klicke auf eine Einheit und dann auf **Verkaufen**. Normalerweise erhältst du den halben Kaufpreis abgerundet zurück, soweit Platz im Goldlager ist.
- Halte die **Mitte der Hauptbrücke** für **+1 Gold pro Sekunde**. Dafür brauchst du im Umkreis von 6 Metern mehr lebende Truppen als dein Gegner. Helden und Trugbilder zählen nicht mit.

## Ausbau und Ausbildung

Ein Klick auf ein Ausbausymbol neben den Truppen kauft die Verbesserung sofort. Mit **U** und **← / →** wählst du ein Symbol aus, mit **Enter** kaufst du.

Mit **U**, dann **W** wirbst du einen Minenarbeiter an. Der erste kostet **100 Gold**. Jeder Arbeiter bringt sofort **1 Gold pro Sekunde** zusätzlich. Das Lager fasst 600 Gold.

Deine **Goldmine** hat anfangs **einen Arbeitsplatz**. Mit dem Haupthaus auf **Stufe II** hast du **drei Arbeitsplätze**, auf **Stufe III** sechs. Auch deine Siedlung hinter dem Tor wächst mit jedem Ausbau des Haupthauses.

In der **Schmiede** erhöht jede Stufe **Angriff** den Schaden um **35 % des Grundschadens**, jede Stufe **Rüstung** die maximalen TP um **35 % der Grund-TP**. Das gilt ab der nächsten Welle für deine ganze Armee einschließlich der Helden. Beide Verbesserungen kosten je **120, 180 und 240 Gold** für Stufe I, II und III. Voraussetzung ist jeweils die entsprechende Haupthausstufe.

### Fähigkeiten lernen

Ausbildungen schalten Fähigkeiten frei. Angriff und maximale TP verbesserst du in der Schmiede. Bei erfolgreichen Käufen und neu erlernten Fähigkeiten leuchten das passende Symbol und die betroffenen Kämpfer auf.

Ein **Stern am Shopporträt** zeigt die nächste Ausbildung für einen Trupp in deiner Armee. Zeige auf das Porträt, um Name, Preis und Wirkung zu sehen. Bei einem bronzefarbenen Stern fehlt noch Gold. Leuchtet er hell, kaufst du die angezeigte Ausbildung mit **Rechtsklick**, **Umschalt + 1–9** oder am Gamepad mit **X**. Verwende die Ziffer am Porträt.

Im **Armeeplaner** kannst du die Ausbildung selbst wählen. Drücke auf der Tastatur **A**, klicke auf eine Einheit und bestätige die gewünschte Fähigkeit mit **Lernen**. Du zahlst für jede Ausbildung nur einmal pro Partie. Sie gilt sofort auf allen Wegen und für künftige Wellen.

- Eine **Spezialisierung** gilt für genau diesen Truppentyp. Ab Haupthaus II kannst du für **85 Gold** allen deinen Mondklingen **Mondreflex** beibringen. Nach einem Block trifft die Klinge damit ihr Ziel und bis zu zwei Gegner dahinter.
- Eine **Klassenausbildung** gilt für alle passenden Truppentypen, auch bei gemischten Völkern. Mit **Doppelschuss** schießen deine Bogenschützen einen zweiten Pfeil auf einen weiteren Gegner für **100 % Angriffsschaden**. Die zweite Klassenausbildung setzt die erste voraus. Drachen und Riesen haben jeweils eine eigene Klassenausbildung ohne Vorstufe.

Über den Gegnern erkennst du **Brand, Verlangsamung und Schwäche** an eigenen Symbolen. Die kurze Leiste zeigt die verbleibende Zeit. Halte den Mauszeiger über eine betroffene Einheit, um die Wirkung nachzulesen.

### Meteor und Feuerfeld

Wähle im Armeeplaner den **Glutrufer II**. Der nächste Klassenzauber steht über der optionalen Spezialisierung **Kometenschweif**.

1. **Meteor · 155 Gold ab Haupthaus II.** Trifft sein Feuerball auf eine Gruppe von mindestens zwei Gegnern, kann der Glutrufer alle acht Sekunden einen Meteor rufen. Nach **0,8 Sekunden** erleiden alle Gegner im Umkreis von **2,8 m** um die markierte Stelle **160 % Angriffsschaden**.
2. **Feuerfeld · 205 Gold ab Haupthaus III.** Nach dem Einschlag brennt die Stelle **drei Sekunden** lang. Nur Gegner im Feuer erleiden alle **0,5 Sekunden** zusätzlich **35 % Angriffsschaden**. Treffen mehrere Feuerfelder gleichzeitig, zählt der stärkste Treffer.

**Tipp zum Shop** · Solange dein Haupthaus noch auf Stufe II ist, bietet der Stern nach Meteor zunächst **Kometenschweif** an. Du kannst direkt auf Stufe III ausbauen und dann **Feuerfeld** lernen.

Hast du auch ein **Sturmorakel**, lernt es mit denselben Käufen zuerst **Doppelblitz**, dann **Gabelblitz**. Du bezahlst für beide Magier zusammen. Der Gabelblitz trifft bis zu vier weitere Gegner für je **90 % Angriffsschaden**.

## Helden

Drücke **H**, dann **1–3**, um einen Helden deines Volkes anzuwerben. Der erste kostet **300 Gold**, der zweite **400**, der dritte **500**. Alle drei kämpfen gleichzeitig und belegen keine Truppenplätze. Jeder der 24 Heldenzauber hat eigene Bewegungen und Klänge.

- Helden erhalten Erfahrung, wenn im Umkreis von 12 Metern Gegner fallen. Gefallene Helden kehren mit der nächsten Welle zurück.
- Jeder Held startet mit einem Punkt und erhält pro Stufe einen weiteren. Klicke oben links auf sein Porträt und dann auf eine Fähigkeit. Die ersten drei Fähigkeiten setzt dein Held automatisch ein.
- Ab **Stufe 6** kannst du am vierten Symbol die **Ultimate** lernen. Du löst sie selbst aus. Wähle den Helden und klicke erneut auf das Symbol oder drücke **R**, sobald ein passendes Ziel in Reichweite ist.

## Gaben

Nach **3 und 7 Spielminuten** pausiert der Kampf. Beide Seiten sehen dieselben drei Gaben. Für die Wahl hast du jeweils **30 Sekunden**.

1. Zeige mit der Maus auf eine Karte oder drücke auf dem **Steuerkreuz ← / →**. Unter den drei Karten erscheinen der Name der markierten Gabe und ein Hinweis zu ihrer Wirkung. Beim zweiten Angebot siehst du dort deine erste Gabe, solange du auf keine Karte zeigst.
2. Wähle per Klick oder mit den Tasten **1–3**. Am Gamepad bestätigst du mit **A**. Sobald beide gewählt haben, geht es weiter. Wer die Zeit verstreichen lässt, erhält eine zufällige Gabe, auch im Training.
3. Zeige im Kampf auf ein Siegel rechts neben der Minikarte. Dort siehst du Wirkung, Hinweis und ab der ersten Auslösung den Zähler. Ein Klick oder **A** am Gamepad öffnet **Deine Gaben**. Unter jeder Karte steht ihr Hinweis. Der Kampf läuft weiter. Mit **Esc** oder **B** schließt du die Übersicht.

- **Brückenblitz** springt von einem getroffenen Gegner in der Brückenmitte auf bis zu drei weitere Feinde über. Die ganze Kette zählt als eine Auslösung.
- **Steinschlag** trifft nach zwei Sekunden dieselbe Stelle erneut. Risse im Boden zeigen dir, wo der zweite Einschlag droht.
- Mit **Königsgambit** erhältst du beim ersten Verkauf je Welle den vollen Kaufpreis zurück, sofern Platz im Goldlager ist. Nur wenn du Bonusgold erhältst, setzt der nächste Rekrut seine erste Welle aus. Verkaufst du ihn vorher, übernimmt sein Ersatz die Pause.

## Gamepad

Mit dem **linken Stick** bewegst du den Zeiger frei. Mit dem **Steuerkreuz** springst du von Feld zu Feld. Die Tasten folgen der Xbox-Belegung.

| Eingabe | Aktion |
| --- | --- |
| **A** | Auswählen oder bestätigen |
| **B** oder **Menü** | Zurückgehen oder abbrechen |
| **Y** | Armeeplaner öffnen oder schließen |
| **A halten** und **Steuerkreuz** | Im Planer einen Trupp verschieben. Lass **A** über dem Zielfeld los. |
| **X** | Im Shop am hellen Stern die nächste Ausbildung kaufen. Im Planer gilt die rechts angezeigte Ausbildung. |
| **LB / RB** | Im Hauptmenü den Trainingsgegner wechseln, im Kampf den Weg für neue Truppen wählen |
| **Linken Stick drücken** | Heldenmenü öffnen oder schließen |
| **Rechter Stick** | Kamera bewegen. Drücke den Stick, um zum letzten Treffer oder zur eigenen Spitze zu springen. |
| **LT / RT** | Herauszoomen / hineinzoomen |
| **View** (Ansicht) | Im Kampf für Schnellbefehle halten. Im Kampfbericht kurz drücken, um zwischen **Einheiten** und **Wege** zu wechseln, falls ein Vergleich verfügbar ist. |

Im **Armeeplaner** wählst du mit einem kurzen Druck auf **A** einen Trupp aus. **X** kauft die rechts angezeigte Ausbildung auch dann, wenn der Zeiger schon über einem anderen Trupp steht. Um eine Verschiebung abzubrechen, drücke **B**, während du **A** noch hältst. Lass dann **A** los. Der Trupp bleibt stehen und der Planer bleibt offen.

### Schnellbefehle mit View

Halte in der Kampfansicht **View** (zwei überlappende Rechtecke) und tippe die gewünschte Taste an. Verfügbare Befehle gelten sofort. Ausbauten und Arbeiter kosten Gold.

| Mit gedrückter View-Taste | Aktion |
| --- | --- |
| **Steuerkreuz ↑** | Haupthaus ausbauen |
| **Steuerkreuz ↓** | Arbeiter anwerben |
| **Steuerkreuz ←** | Angriff verbessern |
| **Steuerkreuz →** | Rüstung verbessern |
| **LB** | Vorherigen angeworbenen Helden auswählen |
| **RB** | Nächsten angeworbenen Helden auswählen |
| **X** | Bereite Ultimate des gewählten Helden einsetzen |
| **A** | Kamera zur eigenen Basis bewegen |
| **Y** | Zum ersten kaufbaren Trupp im Shop springen |
| **B** | Bildrate ein- oder ausblenden |

Halte **View** und wähle mit **LB / RB** einen Helden. Unter dem Porträt steht der Name seiner Ultimate. Bei **X** siehst du, ob du sie einsetzen kannst. Klingt sie noch ab, siehst du dort die verbleibende Zeit. Beim Heldenwechsel verschwindet die Meldung über einen fehlgeschlagenen Einsatz.

Lass **View** los, bevor du mit **A** einen Trupp oder mit **X** eine Ausbildung kaufst. Auf dem Steam Deck heißen die Schultertasten **L1 / R1** und die Trigger **L2 / R2**.

## Kamera und Anzeige

| Eingabe | Aktion |
| --- | --- |
| **Linke Maustaste** | Auf freiem Feld die Kamera ziehen oder auf der Minikarte einen Weg anklicken |
| **Mausrad** | Kamerabstand ändern |
| **F** | Zum letzten Treffer oder zur Spitze der eigenen Armee springen |
| **Leertaste** | Zur Hauptbrücke springen |
| **F3** | Bildrate und mittlere Bildzeit ein- oder ausblenden |
| **Esc** | Ein Fenster schließen oder im Kampf die Rückfrage zum Aufgeben öffnen |

Unter **Einstellungen → 3D-Auflösung** kannst du die Renderauflösung der Spielwelt senken. Die Oberfläche bleibt in voller Auflösung.

Unter **Einstellungen → Musik** regelst du nur die Musiklautstärke von 0 bis 100 %. Sobald die Karte feststeht, geht die Menümusik in das Stück der jeweiligen Arena über.

## Sieg und Niederlage

Alle Wege führen zum selben Turm und Tor. Zerstöre zuerst den Turm, dann das Tor. Der Turm verursacht **55 Grundschaden** pro Schuss, das Tor **64**. Nach **12 Spielminuten** nehmen beide Tore doppelten Schaden. Für den Bonus zählt der Zeitpunkt des Treffers.

Nach **16 Minuten und 52 Sekunden** startet die **41. und letzte Welle**. Danach bleiben höchstens 68 Sekunden. Aufstellung, Truppenkauf, Verkauf und Ausbau sind abgeschlossen. Die Leiste unten zeigt, welche Überlebenden du noch ausbilden kannst. Wähle ein Porträt und bestätige im Armeeplaner mit **Lernen**. Du kannst weiterhin Helden anwerben und Fähigkeiten einsetzen. Gefallene Helden kehren jetzt nicht mehr zurück.

Stehen nach **18 Spielminuten** beide Tore, gewinnt die Seite, deren Tor mehr Trefferpunkte hat. Bei Gleichstand entscheiden die Trefferpunkte der Türme. Sind auch diese gleich oder fallen beide Tore gleichzeitig, endet die Partie unentschieden.

Bei einem **Sieg** steigt ein Stern mit goldenen Flügeln über der Karte auf. Bei einer **Niederlage** fallen glühende Splitter vom zerbrochenen Stern. Bei Unentschieden oder Abbruch entfällt die Szene. Mit **Leertaste**, **Enter**, **Esc** oder am Gamepad mit **B** springst du direkt zum **Kampfbericht**. Dort siehst du die gespielte Karte, Wellen, Einsätze, Schaden, Heilung und Abschüsse.

Gab es auf **Reifklamm** oder **Sonnenklamm** mindestens einen Einsatz, öffnest du mit **Tab** oder einem Klick auf **Wege** den Vergleich. Für jeden Weg siehst du die Einsätze und den Schaden an Turm und Tor, links für deine Armee und rechts für den Gegner. Mit **Tab** wechselst du zurück zu **Einheiten**. Mit **Enter** oder **Esc** kehrst du ins Hauptmenü zurück.

[Nutzungshinweise](NUTZUNG.txt) · Soundeffekte mit [elevenlabs.io](https://elevenlabs.io)
