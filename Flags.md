####Wichtigste Flags

**Scancode = 0x0008**

Bei dem Tastendruck soll der Scancode für die Identifizierung der Taste benutzt werden und nicht der Virtualkeycode. Bedeutet implizit auch, dass es sich um ein Keydown-Event handelt.

**Keyup = 0x0002**

Simuliert das Loslassen der Taste.

**Extended Key = 0x0001**

Wird benötigt, wenn Tasten benutzt werden sollen, die nicht auf der Ur-101-Tasten-Tastatur vorhanden waren. Dazu zählen zB Rechtes Alt/Strg, Einfg, Entf, Bild auf/ab, aber auch die Pfeiltasten. Um diesen unnötigen Code zu umgehen können die Pfeiltasten des Numpads benutzt werden.

####Andere Flags
**Unicode = 0x0004**

Für Sonderzeichen - im Stil der Windows Zeichentabelle.

**Keydown = 0x0000 oder 0**

Wird implizit mitgesendet, wenn der Flag Scancode benutzt wird.

Mehr Infos: [MSDN](https://msdn.microsoft.com/en-us/library/windows/desktop/ms646267%28v=vs.85%29.aspx)