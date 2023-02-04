## Rich text editor
Voorbeeld code:

Deze code is een simpele rijke tekstbewerker. Het definieert een aantal functies die gebruikers toelaten om veelgebruikte tekstopmaaktaken uit te voeren, zoals vet, cursief en onderstreept tekst. De functies handleBold, handleItalic en handleUnderline worden getriggerd door op de overeenkomstige knoppen in de gebruikersinterface te klikken en gebruiken de document.execCommand-methode om de gewenste opmaak toe te passen.

De code definieert ook een wordCount-variabele die het aantal woorden in de tekstbewerker bijhoudt. De functie updateWordCount update het aantal woorden door het aantal woorden in de tekstinhoud van de textarea te tellen.