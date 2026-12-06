# Pioneer Pipelines

![Pioneer Pipelines](https://raw.githubusercontent.com/DerDoesewicht/PioneerPipelines/main/docs/assets/pioneer-pipelines.png)

[English](https://github.com/DerDoesewicht/PioneerPipelines/blob/main/README.md) · [Website](https://derdoesewicht.github.io/PioneerPipelines/)

**Mehr Durchfluss. Vertrautes Bauen. — Version 1.5.0**

Pioneer Pipelines erweitert Satisfactory um Rohrleitungen mit bis zu **1.200 m³/min**, passende Pumpen, Ventile, Verbinder, Flüssigkeitsspeicher, Durchflussmesser, verbesserte Förderanlagen und automatische Entlastungsventile.

## Neu in 1.5.0

Ein eigener **Pioneer-Pipelines-Baureiter** ordnet die Gebäude in Rohre, Verbindungen und Bögen, Pumpen und Ventile, Messung und Entlastung, Flüssigkeitsspeicher und Förderanlagen.

**14 zusätzliche Verbinder** ergänzen das Rohrnetz: Raumverteiler, Raumkreuz, Winkel-T, Y-Verteiler, Dreifachverteiler, Rohrbögen mit 45°/60°/90°/180°, Raumecke, Fünffachkreuz, Vierfachverteiler sowie Fünffach- und Sechsfachverteiler. Die detaillierten Originalmodelle besitzen passende Original-Icons und deutsche/englische Namen.

- Rezepte mit **Kupferblech**, bis zu **1.200 m³/min**, kein Stromverbrauch und keine zusätzliche Förderhöhe.
- Grundfarbe über den normalen Customizer; automatische Färbung passend zum Netzinhalt.
- `pp.autofluidcolor 0` zeigt die manuelle Farbe, `pp.autofluidcolor 1` aktiviert die Inhaltsfarbe wieder. Ein leeres Netz kann noch einen Flüssigkeitstyp zugewiesen haben.
- Geeignete gerade Durchgangsteile lassen sich in vorhandene Rohre einsetzen. Bögen und Formen ohne passendes gegenüberliegendes Anschlusspaar werden an freien Rohrenden gebaut. Passende Rohrstützen dienen als mechanische Platzierungsanker.

## Gebäude

| Gebäude | Kapazität / Funktion |
| --- | --- |
| Pipeline Mk.3 / Mk.4 / Mk.5 | 750 / 900 / 1.200 m³/min |
| Pumpe Mk.1 / Mk.2 | 1.200 m³/min; 20 / 50 m empfohlene Förderhöhe |
| Einstellbares Ventil | 0–1.200 m³/min; 0 schließt das Ventil |
| T, Kreuz und 14 zusätzliche Verbinder | Bis zu 1.200 m³/min |
| Separater Durchflussmesser | Platzierbare Anzeige für das Rohrnetz |
| Kleiner / industrieller Flüssigkeitsspeicher | Standard-Speicherkapazitäten; Anschlüsse bis 1.200 m³/min |
| XL-Flüssigkeitsspeicher | 10.000 m³; vier Ein- und vier Ausgänge |
| Wasserextraktor | 1.920 m³/min bei 100%; 4.800 m³/min bei 250% |
| Öl- und Ressourcenbrunnenextraktor | Bis 1.200 m³/min an einer reinen Quelle bei 250% |
| Automatisches Entlastungsventil | Entfernt Überschuss über einstellbarem Füllstand; bis 1.200 m³/min |

Der Wasserextraktor besitzt fünf Ausgänge mit jeweils bis zu 1.200 m³/min Anschlusskapazität. Das erhöht die Gesamtproduktion nicht auf 6.000 m³/min. Öl- und Brunnenextraktoren liefern bei 100% auf unreinen/normalen/reinen Quellen 120/240/480 m³/min, bei 250% entsprechend 300/600/1.200 m³/min. Der normale Ressourcenbrunnen-Druckerzeuger aktiviert den Brunnen; seine Gesamtanzeige kann den erhöhten Pioneer-Ausstoß unvollständig abbilden.

Kapazitäten sind Obergrenzen. Der tatsächliche Durchfluss hängt von Versorgung, Verbrauch, Füllstand, Förderhöhe und dem gesamten Netz ab. Entlastungsventile **entfernen** Flüssigkeiten und Gase; sie übertragen diese nicht weiter und vergeben keine AWESOME-Sink-Punkte. Flüssigkeiten erscheinen als Ausfluss, Gase als aufsteigender Effekt.

## Installation und Update

Die veröffentlichte Mod über den **Satisfactory Mod Manager** installieren. Server und alle Clients benötigen dieselbe Version. Frühere Linux-Servertests bestätigen nicht automatisch das Multiplayer-Verhalten der neuen Verbinder. Die Hauptfreischaltungen liegen in HUB-Stufe 6; Standardzubehör behält seine eigenen Freischaltungen. DirectX 12 wird für die Materialien empfohlen; bekannte ältere SM5-/DX11-Probleme sind kein Bestandteil dieser Änderung.

Vorhandene **R8-Verbinder bleiben erhalten**. Wer R1–R7 getestet hat, muss die damaligen zusätzlichen Verbinder und direkt angeschlossene kurze Rohre nach der Modellumstellung neu bauen. Die früheren Namen Doppel-T, Senkrecht-T, Kreuzverteiler mit Deckel und Dreifachverteiler mit Deckel heißen jetzt **Raumverteiler, Winkel-T, Fünffachkreuz und Vierfachverteiler**.

## Bilder aus dem Spiel

![Raumverteiler mit Originalmodell und Customizer-Farbe](https://raw.githubusercontent.com/DerDoesewicht/PioneerPipelines/main/docs/assets/fitting-spatial.png)

![Winkel-T mit Originalmodell](https://raw.githubusercontent.com/DerDoesewicht/PioneerPipelines/main/docs/assets/fitting-angled-t.png)

![Vierfachverteiler mit Originalmodell](https://raw.githubusercontent.com/DerDoesewicht/PioneerPipelines/main/docs/assets/fitting-four-way.png)

Die Verbinderbilder stammen aus dem R8-Spieltest. Namen und Menübilder sind im abschließenden Stand korrigiert.

![Drei Pipeline-Stufen](https://raw.githubusercontent.com/DerDoesewicht/PioneerPipelines/main/docs/assets/pipeline-tiers.png)

![Gläserne Flüssigkeitsspeicher mit Entlastungsventilen](https://raw.githubusercontent.com/DerDoesewicht/PioneerPipelines/main/docs/assets/glass-fluid-tanks.png)

Screenshots zeigen einzelne Situationen, teilweise mit anderen Mods; sie sind keine Messung eines dauerhaft garantierten Durchsatzes.

## Credits und Lizenz

Pioneer Pipelines von **Doesewicht**. Die 14 zusätzlichen Originalmodelle, Materialien, Texturen, Anschlusslayouts und passenden Icons stammen aus **Fluid Extras von David H. Gillen / AngryBeaver**. Fluid Extras muss nicht zusätzlich installiert werden.

[Originalprojekt](https://github.com/DavidHGillen/Satisfactory-AB_FluidExtras) · [Originalmod](https://ficsit.app/mod/AB_FluidExtras) · [Quellenhinweise](https://github.com/DerDoesewicht/PioneerPipelines/blob/main/ThirdParty/FluidExtras/NOTICE.md) · [Lizenz](https://github.com/DerDoesewicht/PioneerPipelines/blob/main/ThirdParty/FluidExtras/LICENSE.txt)

Übernommene Inhalte und Ableitungen dürfen ausschließlich für Satisfactory-Modifikationen verwendet oder weitergegeben werden, mit Namensnennung und denselben Einschränkungen. Pioneer ergänzt Durchflussgrenzen, Rezepte, Menüintegration, Platzierungssteuerung und Inhaltsfärbung. Keine offizielle Unterstützung durch den Originalautor oder Coffee Stain Studios wird behauptet.

Logo und einige Illustrationen entstanden mit KI-Unterstützung. Die neuen Original-Verbinder und ihre passenden Original-Icons stammen von Fluid Extras; Spielbilder sind Screenshots. Satisfactory und dessen Spielinhalte gehören ihren jeweiligen Rechteinhabern.

## Fehler melden

[GitHub-Issue öffnen](https://github.com/DerDoesewicht/PioneerPipelines/issues). Bitte Mod-/Spielversion, Einzelspieler oder Server, betroffene Gebäude, Schritte zur Reproduktion und möglichst `FactoryGame.log` angeben. Bei Durchflussproblemen zusätzlich Versorgung, Verbrauch, Förderhöhe, Takt und Ventileinstellungen nennen.
