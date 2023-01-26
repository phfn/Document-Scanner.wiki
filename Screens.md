## WelcomeScreen
<details><summary>Click to expand</summary>
Der WelcomeScreen bietet dem Nutzer die Anmeldefunktion mit FirebaseUI an falls er nicht bereits in Firebase angemeldet ist. Aktuell ist nur die Anmeldung mit einem Google Account unterstützt.
</details>

## DocumentListScreen
<details><summary>Click to expand</summary>
![grafik](uploads/1cce260e96a21b4405a7066ce093b07f/grafik.png)
Der Screen wird dem Nutzer beim Öffnen der App angezeigt wenn er angemeldet ist oder sich im WelcomeScreen angemeldet hat. Der DocumentListScreen ist das Hauptmenü der App und hat Navigationsoptionen zu den restlichen Screens.
Die Liste zeigt alle Dokumente die dem Nutzer gehören an und bietet eine Suche nach dem Titel und den Tags von Dokumenten. Dokumente können von hier aus direkt geteilt und gelöscht werden.
</details>

## DocumentEditScreen
<details><summary>Click to expand</summary>
![grafik](uploads/e699bdd5d012df8edba598a18fc77e3e/grafik.png)
Der DocumentEditScreen wird zur _Erstellung und Bearbeitung_ von Dokumenten verwendet.
Wenn der Screen mit der UUID eines Dokuments aufgerufen wurde, wird das Dokument aus dem Firestore geladen und dann die zugehörigen Bilder aus der Cloud Storage heruntergeladen.
</details>

## DocumentViewScreen
<details><summary>Click to expand</summary>
![grafik](uploads/6683be20564bd9295738cd3db324ff21/grafik.png)
Alle Seiten eines Dokumentes werden in einer Reihe angezeigt. Die Reihenfolge entspricht der Reihenfolge bei der Erstellung des Dokuments mit dem DocumentEditScreen. Es ist auch möglich den DocumentEditScreen von hier aus aufzurufen.
</details>

## UserScreen
<details><summary>Click to expand</summary>
![grafik](uploads/4bfe56632e0301523b3ba081c6d29976/grafik.png)
Der Nutzer sieht mit welchem Account er angemeldet ist und kann sich hier abmelden oder Nutzungsstatistiken ansehen.
</details>