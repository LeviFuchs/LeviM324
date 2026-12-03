# Lernjournal Levi

## 13.11.2026 - DevOps-Kultur: CALMS und The Three Ways (T1)

## Aktivitäten / Tätigkeiten

Leider konnte ich im Unterricht nicht gross mitmachen, da ich Mühe mit Leseaufträgen habe. Trotzdem konnte ich im Teamdokument meine eigene Zuordnung festhalten: die CI/CD-Pipeline zum CALMS-Bereich Automation und zum First Way. Obwohl ich im Unterricht nicht gut mitmachen konnte, habe ich den verpassten Stoff mit Claude als Tutor nachgeholt. Ich habe mir den Stoff erklären lassen und ihn mit unserer Pipeline aus dem Betrieb verbunden.

## Learnings

Ich habe gemerkt, dass der Fluss, den wir im Betrieb mit Dev, Preprod und Produktion nutzen, dem First Way entspricht.

Laut der Theorie bremsen unnötige Freigaben den Fluss. Das habe ich auch bei uns erkannt, da für das Deployment auf Preprod und Produktion eine andere Person die Freigabe erteilen muss. Bei unserer Applikation ist das eher eine Bremse, da sie nicht sicherheitskritisch ist. Bei einer kritischen Applikation wäre die Freigabe aber eine sinnvolle Sicherheit. Bei uns erteilen wir uns meistens selbst die Freigabe.

## Bezug zur Praxis

Bei uns wird momentan alles manuell getestet. Wir schreiben die Testfälle in einem Word-Dokument Schritt für Schritt auf, und der Tester testet sie selbst im UI. Ich würde vorschlagen, dass wir unseren Fluss mit automatisierten Tests verbessern. Die Tests laufen automatisch in der Pipeline und zeigen Fehler sofort, darum wird das Deployment sicherer und schneller.

## Selbstreflexion

Letzte Woche fiel es mir schwer, die Aufträge konzentriert und motiviert zu lesen. Bei grossen Leseaufträgen bin ich schnell demotiviert. Wenn das nochmals der Fall ist, möchte ich mir eine Zusammenfassung schreiben lassen und mich danach mit meinen Kollegen austauschen.