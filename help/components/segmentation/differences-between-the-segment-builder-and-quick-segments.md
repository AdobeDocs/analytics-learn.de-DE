---
title: Unterschiede zwischen Segment Builder und Schnellsegmenten in Analysis Workspace
description: Segmente können eines der leistungsfähigsten Tools in Ihrem Toolkit für die Datenanalyse sein. Erfahren Sie, worin sich die Verwendung von Segment Builder und Schnellsegmenten in Analysis Workspace unterscheidet, um effizienter zu arbeiten.
feature: Segmentation
role: User
level: Beginner
doc-type: article
kt: KT-13118
exl-id: 144e71fd-8d42-4d20-b55e-3d81ad992a79
TQID: https://experienceleague.adobe.com/TCsZTXENXuRAtUM1dzgf2JNAzIYWWy2Z1D-S28D6Mgo
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
subfeature_v2:
  - id: a544b409-2610-410d-a842-474ac1d0d54e
    internal-label: Segment Builder
  - id: b0a1f9d5-5795-42a3-a6d0-bd0e2748fd06
    internal-label: Components
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 677e5a22dab92be7ff021c8410525b9091975aef
workflow-type: tm+mt
source-wordcount: '1269'
ht-degree: 100%
---
# Unterschiede zwischen Segment Builder und Schnellsegmenten in Analysis Workspace

Segmente können eines der leistungsfähigsten Tools in Ihrem Toolkit für die Datenanalyse sein. Lernen Sie die Unterschiede zwischen der Verwendung von Segment Builder und Schnellsegmenten in Analysis Workspace kennen, um Effizienz zu erzielen.

>[!TIP]
>
> Klicken Sie unten auf der Seite auf das Bild, um eine hilfreiche Erinnerung dazu herunterzuladen, wann die einzelnen Tools in Analysis Workspace verwendet werden sollten.

Segmente können eines der leistungsfähigsten Tools in Ihrem Toolkit für die Datenanalyse sein. Wenn Sie bestimmte Traffic-Gruppen, Site-Bereiche oder Kunden-Journeys betrachten möchten, können Sie die Segmentierung als eine gute Möglichkeit nutzen, Ihre Analyse auf eine bestimmte Teilmenge von Traffic auf Ihrer Site zu konzentrieren. Mein Hintergrund ist der Einzelhandel, und einige der nützlichsten Segmente, die ich erstellt habe, sind für verschiedene Kundengruppen, z. B. neue oder vorhandene Kundinnen und Kunden, angemeldete Kundinnen und Kunden gegenüber Gästen usw. Sie können sie aber auch für verschiedene Site-Bereiche, Kundinnen oder Kunden, die bestimmte Aktionen durchführen, oder für alles andere erstellen, was Ihnen einfällt!

**Es gibt zwei Möglichkeiten, Segmente zu erstellen:**

* Verwenden von Segment Builder im Menü „Komponenten“
* Verwenden der Schnellsegmente oben in einem Panel

Wenn Sie Ihr Segment mit Segment Builder erstellen, können Sie es speichern, um es in anderen Projekten wiederzuverwenden. Dies ist eine hervorragende Möglichkeit, um sich auf bestimmte Gruppen von Kundinnen und Kunden zu konzentrieren, z. B. Personen, die bestimmte Bereiche der Site besuchen und dann einen Kauf tätigen. Wenn Sie hingegen eine explorative Analyse durchführen und verschiedene Segmenteinstellungen testen möchten, kann der Segment Builder für Schnellsegmente eine große Hilfe sein. Sehen wir uns einige der wichtigsten Vorteile jeder Methode an.

## Schnellsegmente

Am oberen Rand jedes Panels können Sie auf das Schnellsegmentsymbol (ein Trichter mit dem Symbol +) klicken, um den Builder zu öffnen. Auf diese Weise können Sie ein Segment auf jeder Ebene (Treffer, Besuch oder Besucherin bzw. Besucher) mit bis zu drei Bedingungen erstellen. Ähnlich wie Segment Builder gibt Ihnen dies auf der rechten Seite einen Hinweis dazu, ob das Segment Daten zurückgibt, und den Prozentsatz der gesamten Traffic-Population, der im Segment enthalten ist. Dies ist jedoch eine stärker vereinfachte Version gegenüber der vollständigen Ansicht des Segmentvolumens, die in Segment Builder angezeigt wird. Wenn Sie mehr als eine Bedingung hinzufügen, können Sie die Operatoren „and“ und „or“ verwenden. Leider gibt es keine „then“-Option für Schnellsegmente. Wenn Sie also sequenzielle Segmente benötigen, müssen Sie den vollständigen Segment Builder verwenden. Es gibt außerdem eine Höchstgrenze von einem Container pro Schnellsegment. Das liegt daran, dass dies wirklich für grundlegende Segmente verwendet werden sollte, die schnell erstellt und bearbeitet werden können. Sobald ein Schnellsegment auf ein Bedienfeld angewendet oder gespeichert wurde, kann es nicht mehr im Bedienfeld bearbeitet werden.

Wenn Sie eine explorative Analyse durchführen und verschiedene Arten von Segmenten testen möchten, um zu sehen, wie verschiedene Kundengruppen reagieren oder wie verschiedene Kategorien funktionieren, ist die Verwendung von Schnellsegmenten wesentlich schneller als die Verwendung des Segment Builders. Darüber hinaus sind diese Segmente nur in dem Projekt verfügbar, in dem sie erstellt wurden. Wenn sich also herausstellt, dass sie nicht die gewünschten Ergebnisse liefern, müssen Sie sich nicht darum kümmern, das gespeicherte Segment aus der primären Liste zu löschen. Wenn Sie nach dem Testen der Segmente feststellen, dass es nützlich für andere Projekte sein könnte, können Sie jederzeit auf die Schaltfläche „Builder öffnen“ klicken, um das Segment im vollständigen Segment Builder zu öffnen und es als normales Segment zu speichern. Danach können Sie es jedoch nicht mehr im Schnellsegment-Builder bearbeiten.

![Schnellsegment](assets/quick-segement.png)

## Segment Builder

Sie können auf Segment Builder zugreifen, indem Sie auf das Symbol „+“ über der Segmentliste im Komponentenmenü links klicken oder aus dem Dropdown-Menü „Komponenten“ die Option „Segment erstellen…“ auswählen. Im Gegensatz zu den Schnellsegmenten stehen Ihnen hier alle Optionen zur Verfügung. Um mehrere Bedingungen hinzuzufügen, können Sie sequenzielle Segmente mit dem Operator „then“ erstellen. Mit sequenziellen Segmenten können Sie auch „Logikgruppe“ als Ebene (anstelle von Treffer, Besuch oder Besucher bzw. Besucherin) verwenden. Mit dem Segment Builder können Sie den Segmenten auch eine Beschreibung hinzufügen. So können Sie Kontext dazu geben, wer das Segment erstellt hat oder welche Art von Daten damit gefiltert werden soll, oder Sie können dem Segment einfach „Tags“ für organisatorische Zwecke hinzufügen – beides ist im Builder für Schnellsegmente nicht möglich.

Die Verwendung von Segment Builder ist wichtig, wenn Ihr Segment mehr als drei Bedingungen aufweisen soll, wenn Sie Container verwenden oder sequenzielle Segmente benötigen. Der vollständige Segment Builder bietet wesentlich mehr Optionen, um komplexere Segmente zu erstellen. Dies kann Ihnen helfen, verschiedene Kundentypen, Kategorien, Kunden-Journeys usw. aufzuschlüsseln. Nachdem diese Segmente erstellt und gespeichert wurden, werden sie zur Masterliste der Segmente hinzugefügt, d. h., sie können mit Tags versehen, genehmigt, freigegeben, in mehreren Berichten verwendet und in der Experience Cloud veröffentlicht werden. Durch die Veröffentlichung in der Experience Cloud können Sie das Segment auch in anderen Adobe-Produkten verwenden, z. B. in Adobe Target für Personalisierung. Im Segment Builder erstellte Segmente können nicht im Schnellsegmente-Panel bearbeitet werden. Sie müssen den Segment Builder öffnen, um Änderungen daran vorzunehmen. Glücklicherweise bietet die Vorschau rechts eine detailliertere Analyse des Traffics, den das Segment in den letzten 90 Tagen einbringen würde. Dies bedeutet, dass Sie einfacher sicherstellen können, dass das Segment das einbringt, was Sie möchten, bevor Sie speichern.

![Segment Builder](assets/segment-builder-quick.png)

## Nutzungsszenarios

In verschiedenen Branchen können Ihre Verwendungszwecke für das Erstellen benutzerdefinierter Segmente unterschiedlich sein. In der E-Commerce-Abteilung eines großen Einzelhändlers führen wir häufig Sondierungsanalysen durch, um festzustellen, welche Wege Kundinnen und Kunden zum Kauf einschlagen. Wenn bei Aktionen wie dem Hinzufügen von Produkten zum Warenkorb oder dem Platzieren von Bestellungen Spitzen oder Rückgänge auftreten, kann die Verwendung der Schnellsegmente nützlich sein. Während einer Analyse kann ich schnell ein Segment für einen bestimmten Kundentyp oder für bestimmte Aktionen bzw. Links, auf die geklickt wird, erstellen. Wenn ich den Segment Builder nicht öffnen und jedes Segment speichern muss, kann ich die Bedingungen schnell hinzufügen und sie dann genauso schnell wieder entfernen. Dies spart viel Zeit, wenn erklärt werden soll, warum eine Änderung auf unserer Site zu sehen ist.

Es gibt jedoch Situationen, in denen der Segment Builder meine erste Anlaufstelle ist. Nicht jede Kundin und nicht jeder Kunde ist gleich, und oft möchten wir bestimmte Typen von Kundinnen oder Kunden betrachten, die über von ihnen gewählte Aktionen oder Pfade identifiziert werden. Mithilfe des Segment Builders können wir mehrere Bedingungen hinzufügen, um die verschiedenen Arten von Kunden und Kundinnen zu identifizieren und die Segmente zu speichern, damit sie für mehrere Analysten und Analystinnen freigegeben und von diesen verwendet werden können. Es ist wichtig, dass diese Segmenttypen in allen Berichten konsistent sind. Daher ist es besser, eine Version zu haben, die von allen verwendet werden kann, als dass jede Person ihre eigene Version erstellt, da dies zu unterschiedlichen Ergebnissen führen kann.

Insgesamt sind sowohl die Schnellsegmente als auch Segment Builder hervorragende Tools für Ihre Analyse. Sie haben jeweils ihre Zwecke, Vorteile und Nachteile. Sehen Sie sich unten unser praktisches herunterladbares Blatt mit Tipps und Tricks als Schnellreferenz an.

## Autor

Dieses Dokument wurde verfasst von:

![Mandy George](assets/mandy-george.jpg)

**Mandy George**, Digital Analyst III bei Best Buy Canada

Adobe Analytics-Experte

## Download

[![Herunterladen von Schnellsegmenten](assets/quick-segments-download-small.jpg)](assets/Adobe_Analytics_Segments_Vs_Segment_Builder_Reference_Guide.pdf)
