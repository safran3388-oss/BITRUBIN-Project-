# BITRUBIN — Whitepaper v2.5
**Burn Bitcoin. Create BITRUBIN.**  
*Ein vorgeschlagenes digitales Geldprotokoll auf Bitcoin-Basis*  
Autor: Faycal Hammouti · 2. Dezember 2026

> **Forschungs- und Entwicklungsstand:** BITRUBIN ist ein Konzept- und Prototypprojekt, nicht produktionsreif. Die technische Annahme und Weiterleitung positiver OP_RETURN-Ausgabewerte wurde auf Signet noch nicht nachgewiesen. Dieses Dokument beschreibt Regeln und offene Fragen, keine bereits funktionierende Ausgabe.

## 1. Ziel und Grundprinzip

BITRUBIN (BRBN) soll ein digitales Geldprotokoll sein, das Bitcoin als einzige Blockchain und einzige Konsensgrundlage verwendet. Es soll Bitcoin ergänzen und keine zweite Blockchain, eigene Blockproduktion oder ein eigenes Mining-/Validatorennetzwerk einführen.

Die zentrale Idee lautet: **Bitcoin verbrennen – BITRUBIN erzeugen.** Der aktuelle Entwurf wertet positive BTC-Werte in qualifizierenden, nicht ausgebbaren OP_RETURN-Ausgaben aus. Ein spezieller BRBN-Marker ist nicht erforderlich. Gezählt werden dürfen nur Ereignisse ab einem künftig festgelegten offiziellen Startblock; eine rückwirkende Ausgabe ist nicht vorgesehen.

## 2. Bitcoin-Burn- und OP_RETURN-Mechanismus

1. Eine Bitcoin-Transaktion enthält eine OP_RETURN-Ausgabe mit positivem BTC-Wert.
2. BITRUBIN CORE liest die bestätigte Transaktion aus der Bitcoin-Kette über Bitcoin Core.
3. CORE prüft anhand festgelegter Regeln, ob der Output qualifiziert, eindeutig und noch nicht verarbeitet ist.
4. Der qualifizierende BTC-Wert wird nach der Regel **1 BTC = 1 BRBN** verbucht; die kleinste benannte Einheit folgt der Regel **1 Satoshi = 1 Rubini**.
5. BPRL (Pearls) wird proportional zur gültigen BRBN-Ausgabe berechnet.

Eine OP_RETURN-Ausgabe ist nicht ausgebbar. Davon getrennt zu prüfen ist, ob Bitcoin Core positive OP_RETURN-Werte als standardmäßig akzeptiert, in den Mempool aufnimmt und an Peers weiterleitet. Konsensgültigkeit, Standardness-Policy, lokale Mempool-Annahme und Peer-Relay sind unterschiedliche Fragen. Der Mechanismus ist noch nicht auf Signet nachgewiesen und darf nicht als funktionsfähig beworben werden.

Ein OP_RETURN-Output benennt keinen Empfänger. Die verbindliche Zuordnung zu einer Wallet bzw. Adresse ist noch offen und muss vor der Aktivierung eindeutig beschlossen werden. Eine Zuordnung darf nicht stillschweigend aus einer beliebigen Transaktionsausgabe abgeleitet werden.

## 3. Architektur und Verifikation

Bitcoin ist die einzige Blockchain und Konsensbasis. BITRUBIN CORE ist eine deterministische Prüf- und Auswertungsschicht über der Bitcoin-Historie; es erzeugt keine eigenen Blöcke und keinen eigenen Konsens.

Das Zielmodell sieht vor, dass jeder Teilnehmer einen eigenen Bitcoin-Core-Vollknoten betreibt und Bitcoin-Daten selbst validiert. Ein zweiter, unabhängig betriebener Bitcoin-Core-Knoten dient als zusätzliche Gegenprüfung. Beide Knoten sollen bei identischer gültiger Kettenhistorie zum gleichen BITRUBIN-Ergebnis gelangen.

Vor der Aktivierung müssen mindestens Startblock, Bestätigungstiefe, eindeutige Ereigniskennung (vorgesehen: TXID plus VOUT), Duplikatvermeidung, ungültige oder mehrdeutige Transaktionen sowie Rollback und Neuberechnung bei Chain-Reorganisationen verbindlich spezifiziert werden.

## 4. Einheiten und Genauigkeit

- **1 BTC = 1 BRBN** (nominale Protokoll- und Buchhaltungsdefinition).
- **1 Satoshi = 1 Rubini** (nominale Definition der kleinsten benannten Einheit).
- BRBN und BPRL verwenden jeweils **38 Dezimalstellen**.
- Alle zustandsbestimmenden Berechnungen müssen deterministisch mit Ganzzahlen erfolgen; Gleitkomma-Arithmetik ist dafür ausgeschlossen.

Diese Einheitsdefinitionen versprechen weder Marktwert noch BTC-Deckung, Rückzahlung, Einlösbarkeit oder einen garantierten Wechselkurs.

## 5. Mengen und Zuteilungen

| Zuteilung | BRBN | BPRL (Pearls) |
|---|---:|---:|
| Öffentliche Zielmenge | 2.100.000 | 700.000 |
| Gründerzuteilung zusätzlich (3 %) | 63.000 | 21.000 |
| Entwicklerzuteilung zusätzlich (2 %) | 42.000 | 14.000 |
| **Geplante Höchstmenge einschließlich Zuteilungen** | **2.205.000** | **735.000** |

Die Gründer- und Entwicklerzuteilungen kommen zusätzlich zur öffentlichen Zielmenge hinzu. Die Entwicklerzuteilung ist nach dem aktuellen Projektwunsch von Beginn an vollständig vorgesehen und nicht an Meilensteine gebunden. Verwahrung, konkrete Empfänger und Übertragungsbedingungen müssen noch dokumentiert werden.

## 6. Pearls (BPRL) — proportional, ohne Halving

BPRL gehört zum BITRUBIN-System und entsteht ausschließlich in Verbindung mit gültiger BRBN-Ausgabe. Die öffentliche Zielmenge beträgt 700.000 BPRL bei einer öffentlichen BRBN-Zielmenge von 2.100.000 BRBN. Daraus ergibt sich als Zielverhältnis **1 BPRL je 3 BRBN** bei vollständiger öffentlicher Ausgabe.

**Es gibt kein Halving und keine Epochen.** Die BPRL-Ausgabe ist proportional zur gültigen BRBN-Ausgabe. Die Berechnung muss deterministisch, mit 38 Dezimalstellen und ohne Vorteil durch Aufteilung auf mehrere Transaktionen erfolgen. Rundungs- und Restbetragsregeln sowie die Durchsetzung der Gesamtobergrenze müssen vor Aktivierung exakt festgelegt und getestet werden. Die gesamte geplante BPRL-Menge einschließlich Gründer- und Entwicklerzuteilung darf 735.000 nicht überschreiten.

## 7. Offene technische Arbeiten

1. Positive OP_RETURN-Ausgabewerte auf Signet konstruieren und Annahme, Mempool-Verhalten und Relay getrennt testen.
2. Empfänger-/Wallet-Zuordnungsregel gemeinsam mit dem Projektinhaber verbindlich festlegen.
3. Offiziellen Startblock und Bestätigungspolitik bestimmen.
4. Output-Qualifikation, Ereigniskennung, Duplikat- und Reorganisationsregeln spezifizieren.
5. 38-stellige Ganzzahlberechnung, proportionale BPRL-Formel, Rundung und Caps implementieren und testen.
6. Ergebnisse zweier unabhängig betriebener Bitcoin-Core-Knoten vergleichen.
7. Reproduzierbare Tests veröffentlichen und eine unabhängige Sicherheitsprüfung durchführen.

## 8. Entwicklungsstatus und Entwicklerübernahme

BITRUBIN sucht einen erfahrenen Bitcoin-/Protocol-Entwickler oder ein Entwicklungsteam, das die technische Prüfung, Spezifikation, Implementierung, Tests und anschließend die vollständige technische Entwicklung bzw. Übernahme des Projekts übernehmen möchte. Die zentralen ersten Aufgaben sind Signet-Forschung zu positiven OP_RETURN-Werten, eine sichere Empfängerregel und ein reproduzierbarer BITRUBIN-CORE-Prototyp.

Bis diese Arbeiten abgeschlossen und unabhängig geprüft sind, bleibt BITRUBIN ein Forschungs- und Prototypprojekt. Es gibt keine produktive Ausgabe und keine Empfehlung, echtes BTC für einen vermeintlichen BRBN-Erwerb einzusetzen.

## 9. Haftungshinweis

Dieses Dokument ist keine Anlageberatung, kein Verkaufsangebot und kein Versprechen von Wert, Rendite, Deckung oder Rückzahlung. Die technische Realisierbarkeit der vorgeschlagenen OP_RETURN-Ausgabe ist offen.

© 2026 Faycal Hammouti. Technischer Entwurf; Änderungen vorbehalten.


## 10. Maximales Sicherheitskonzept und Quantenresilienz

### 10.1 Sicherheitsgrundsatz

BITRUBIN übernimmt ein mehrschichtiges Sicherheitskonzept („Quantum Maximum“). Es ergänzt die bestehende Architektur, ersetzt Bitcoin aber nicht: Bitcoin bleibt die einzige Blockchain und Konsensgrundlage. BITRUBIN kann einen Fehler oder eine Kompromittierung des Bitcoin-Konsenses nicht korrigieren und beansprucht nicht, Bitcoin selbst quantensicher zu machen.

Die Sicherheitsmaßnahmen dürfen die festgelegten BRBN- und BPRL-Kernregeln nicht verändern. Insbesondere bleiben Einheiten, öffentliche Zielmengen, Zuteilungen, 38 Dezimalstellen, proportionale BPRL-Berechnung und der Verzicht auf Halving unverändert.

### 10.2 Unabhängige Bitcoin-Verifikation

- Jeder Teilnehmer soll einen eigenen Bitcoin-Core-Vollknoten als primäre Validierungsbasis verwenden.
- Ein zweiter, unabhängig betriebener Bitcoin-Core-Knoten dient als zusätzliche Vergleichs- und Integritätskontrolle.
- BITRUBIN CORE vergleicht relevante Ketten- und Transaktionsdaten. Abweichungen, unerwartete Daten oder fehlende Übereinstimmung lösen eine Warnung und Untersuchung aus.
- Die Knoten müssen unabhängig betrieben und ihre Software-/Datenquellen nachvollziehbar dokumentiert werden. Zwei Knoten sind eine zusätzliche Kontrolle, aber keine Garantie gegen einen Fehler des Bitcoin-Konsenses.

Bitcoin Core entscheidet weiterhin, welche Bitcoin-Kette nach den Bitcoin-Regeln gültig ist. BITRUBIN führt keine eigene Abstimmung über Bitcoin-Blöcke ein.

### 10.3 Ereignisintegrität und Reorganisationen

Jedes mögliche BITRUBIN-Ereignis soll eindeutig identifiziert werden; TXID plus VOUT ist weiterhin der vorgesehene Ausgangspunkt. CORE muss Duplikate verhindern, unvollständige oder mehrdeutige Daten zurückweisen und die vorgeschriebene Bestätigungstiefe beachten. Die konkrete Bestätigungstiefe und der offizielle Startblock bleiben offene Entscheidungen und dürfen nicht stillschweigend festgelegt werden.

Bei einer Bitcoin-Chain-Reorganisation muss CORE betroffene Ergebnisse anhand der unveränderten Protokollregeln zurücknehmen und neu berechnen. Ein Sicherheitsstopp ist nur eine vorübergehende Betriebsmaßnahme: Nach Klärung müssen alle weiterhin qualifizierenden Ereignisse regelkonform erneut verarbeitet werden. Ein solcher Stopp darf keine BRBN- oder BPRL-Menge dauerhaft löschen, hinzufügen oder die Berechnungsformel verändern.

### 10.4 Vorbereitung auf Post-Quanten-Kryptografie

BITRUBIN soll kryptografisch anpassbar („crypto-agile“) entwickelt werden. Für interne BITRUBIN-Anwendungen wie signierte Software-Releases, Entwicklerartefakte und gegebenenfalls interne Nachrichten-Signaturen sollen standardisierte Post-Quanten-Verfahren technisch geprüft werden. Dazu gehören insbesondere NIST-standardisierte ML-DSA (FIPS 204) und SLH-DSA (FIPS 205).

Diese Verfahren sind Prüf- und Auswahlkandidaten, keine bereits implementierte Funktion. Vor einer Auswahl sind Bibliotheken, Schlüsselverwaltung, Signaturgrößen, Performance, Backup-/Wiederherstellungsverfahren und unabhängige Implementierungsprüfungen zu bewerten. Eine interne BITRUBIN-Signatur macht eine Bitcoin-Transaktion oder einen Bitcoin-Schlüssel nicht quantensicher.

### 10.5 Abhängigkeit von Bitcoin-Upgrades

Bitcoin-Transaktionen und Bitcoin-Schlüssel bleiben den jeweils aktiven Bitcoin-Konsensregeln unterworfen. BITRUBIN darf keine eigene, abweichende Signaturregel für Bitcoin-Transaktionen behaupten oder voraussetzen. Eine Unterstützung künftiger quantenresistenter Bitcoin-Signaturverfahren ist erst möglich, wenn solche Verfahren durch einen Bitcoin-Protokoll-Upgrade tatsächlich aktiviert und von Bitcoin Core unterstützt werden. BITRUBIN muss die Entwicklung verfolgen und darf Vorschläge nicht als aktive Bitcoin-Regeln darstellen.

### 10.6 Software- und Lieferkettenintegrität

Das Sicherheitsziel umfasst:
- signierte BITRUBIN-Software-Releases und überprüfbare Prüfsummen;
- reproduzierbare Builds, soweit technisch erreichbar;
- dokumentierte Schlüsselverwaltung, Zugriffsbeschränkung und Wiederherstellungsverfahren;
- getrennte Entwicklungs-, Test- und Release-Prozesse;
- unabhängige Code- und Sicherheitsprüfungen;
- nachvollziehbare Versionierung und Veröffentlichung bekannter Sicherheitsprobleme.

Diese Kontrollen sind Entwicklungsanforderungen und gelten erst dann als umgesetzt, wenn sie implementiert, dokumentiert und geprüft wurden.

### 10.7 BITRUBIN Quantum Shield

Als separates Überwachungs- und Sicherheitsmodul ist ein „BITRUBIN Quantum Shield“ vorgesehen. Es soll relevante kryptografische Entwicklungen beobachten, die Integrität von Software und Prüfergebnissen überwachen, Abweichungen erkennen und BITRUBIN CORE alarmieren.

Das Modul darf weder BRBN noch BPRL ausgeben, berechnen oder deren Regeln verändern. Es ist kein eigener Konsens, kein Validator und keine zweite Blockchain. Seine Rolle ist Überwachung, Warnung und technische Risikobewertung.

### 10.8 Sicherheitsvorfälle und Grenzen

Bei widersprüchlichen Knotendaten, vermuteter Schlüssel- oder Softwarekompromittierung oder einem schwerwiegenden Integritätsfehler kann die Verarbeitung betroffener Ereignisse vorübergehend angehalten werden, bis die Ursache untersucht ist. Vorfall, Umfang, betroffene Daten und Wiederaufnahme müssen dokumentiert werden. Nach Behebung erfolgt eine regelkonforme Neuberechnung anhand der gültigen Bitcoin-Historie und der unveränderten BRBN-/BPRL-Regeln.

Kein zusätzliches Sicherheitsmodul kann einen kompromittierten Bitcoin-Konsens reparieren. Das Konzept reduziert bestimmte Betriebs-, Implementierungs- und Kryptografierisiken, ist aber keine Garantie gegen alle Angriffe.

### 10.9 Umsetzungsstatus

Das Konzept ist eine Architektur- und Entwicklungsanforderung. Es bedeutet nicht, dass Post-Quanten-Signaturen, Quantum Shield, signierte Releases, reproduzierbare Builds oder alle genannten Kontrollen bereits implementiert sind. Auswahl, Spezifikation, Implementierung, Tests und unabhängige Prüfung stehen noch aus.
