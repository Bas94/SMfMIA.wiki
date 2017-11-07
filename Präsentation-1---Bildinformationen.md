Herausgearbeitete Informationen sind speziell auf die eigene Implementierungsidee angewandt (weitere sind möglich, z.B. Nutzbarkeit der Ground Truth Masken für das Training von neuronalen Netzen etc.):


## Welche Informationen der Daten sind nutzbar?
vorteilhaft:
- vorrangig starker Kontrast und Homogenität der des Lebergewebes (sowohl in prä- als auch intraoperativen Daten)
- verhältnismäßig glatte Organränder (Oberfläche im 3D)
- kompaktes Organ mit nur einer Oberfläche, vollständig separiert von anderen Strukturen
_(Achtung, größtenteils. Die hintere Hohlvene wirkt teilweise stark verschlungen und die Gallenblase liegt unterhalb des Organs sehr nah, siehe Bilder)_![](https://images02.netdoktor.at/images_neu_content_verdauungssystem.jpg/articletextwide/2824)![](https://i.pinimg.com/474x/7a/ba/b2/7abab2eb0a404cbbe546f86756db55bd--healthy-liver-healthy-tips.jpg)

problematisch:
- häufig lokal beschränktes starkes Rauschen
- häufig lokal beschränkte Kontrastreduktion
- Inhomogenitäten innerhalb des Organs

des Weiteren gegeben:
- rigide registrierte prä- und intraoperative Masken- und Bilddaten (euklidische Distanzen bleiben erhalten)
- Masken (Segmentierung) der präoperativen Bilder
- Ground Truth (Segmentierung) der intraoperativen Bilder


## Wie könnte man diese Informationen nutzen?
- Kontrast (außerhalb) und Homogenität (innerhalb) der Leber erlauben visuelle Abgrenzung zu umliegenden Strukturen   
--> Nutzung der Kanteninformationen via Gradienten (Datenterm)    
--> Nutzung häufig innerhalb der Maske auftretender Grauwerte, z.B. zur Initialisierung von Parametern für Vorverarbeitung oder Segmentierung
- lokal auftretende Störungen ausgleichen:
--> Rauschen im Bild schätzen, lokal filtern (Mittelwert-Filter,  Wiener-Filter)   
--> lokal Kontraste verstärken (Wie?)   
- nutze Modellwissen für uneindeutige Lösungen
--> bspw. Wissen, dass es sich um eine kompakte Struktur handelt ohne 'Löcher' im 3D _(! nicht bezogen auf 'Löcher' in der 2D Maske, gemeint sind 'Löcher' wie bei einem Torus oder Lufteinschluss, siehe Bilder)_
![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/ec/Torus2.png/220px-Torus2.png)![](https://i.ebayimg.com/thumbs/images/g/bxEAAOSwvBBZ44CN/s-l200.jpg)

