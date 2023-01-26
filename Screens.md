## WelcomeScreen
<details><summary>Click to expand</summary>
Der WelcomeScreen bietet dem Nutzer die Anmeldefunktion mit FirebaseUI an falls er nicht bereits in Firebase angemeldet ist. Aktuell ist nur die Anmeldung mit einem Google Account unterstützt.
</details>

## DocumentListScreen
<details><summary>Click to expand</summary>
Der Screen wird dem Nutzer beim Öffnen der App angezeigt wenn er angemeldet ist oder sich im WelcomeScreen angemeldet hat. Der DocumentListScreen ist das Hauptmenü der App und hat Navigationsoptionen zu den restlichen Screens.
Die Liste zeigt alle Dokumente die dem Nutzer gehören an und bietet eine Suche nach dem Titel und den Tags von Dokumenten. Dokumente können von hier aus direkt geteilt und gelöscht werden.
</details>

## DocumentEditScreen
<details><summary>Click to expand</summary>
Der DocumentEditScreen wird zur _Erstellung und Bearbeitung_ von Dokumenten verwendet.
Wenn der Screen mit der UUID eines Dokuments aufgerufen wurde, wird das Dokument aus dem Firestore geladen und dann die zugehörigen Bilder aus der Cloud Storage heruntergeladen.
</details>

## DocumentViewScreen
<details><summary>Click to expand</summary>
Alle Seiten eines Dokumentes werden in einer Reihe angezeigt. Die Reihenfolge entspricht der Reihenfolge bei der Erstellung des Dokuments mit dem DocumentEditScreen.
</details>

## UserScreen
<details><summary>Click to expand</summary>
Der Nutzer sieht mit welchem Account er angemeldet ist und kann sich hier abmelden oder Nutzungsstatistiken ansehen.
</details>