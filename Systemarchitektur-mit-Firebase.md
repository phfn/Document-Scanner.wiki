### Allgemein

Die App ist ein Client und nutzt als Backend [Firebase.](https://firebase.google.com/)

Die Firebase Dienste Auth, Firestore und Storage werden genutzt um den Nutzern eine Login Funktion mit einem Google Account zu bieten und die Dokumente des Users in der Cloud zu speichern.

### Firestore

Der Firestore hat eine "users" collection, jeder User hat ein eigenes Dokument darin.

Die UUID des Dokuments ist die AuthID des Nutzers und hat eine "documents" subcollection worin die Dokumente des Nutzers gespeichert werden.

Jedes Dokument hat eine Liste von UUIDs der zugehörigen Bildern, welche in Firebase Storage gespeichert werden.

### Storage

Jeder Nutzer hat einen eigenen Ordner in Firebase Storage worin seine Dokumente mit einer UUID als Dateiname gespeichert werden.