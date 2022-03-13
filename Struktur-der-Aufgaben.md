Die einzelnen Aufgaben des Trainers wurden als `Task`-Interface definiert und in der `Tasks.ts`-Datei in einer Liste abgespeichert.

## Aufbau des Aufgabenobjektes

### `id`

Die ID der Aufgaben ist ein kurzer String und wird für das Routing und die URL der Aufgabe verwendet. 

Beispiel:

```
id: '79
```

### `schema`

Das Schema der Aufgabe wird für die zuordnung zur aktuell geladenen Datenbank verwendet.

Beispiel:

```
schema: 'fahrrad'
```

### `difficulty`

Der gewünschte Schwierigkeitsgrad kann neben dem Schema ausgewählt werden. Es werden immer nur die Aufgaben die zum aktuellen Schwierigkeitsgrad passen für die zufälligen Auswahl verwendet. 

Beispiel:

```
difficulty: 'schwer'
```

### `text`

Der Text ist die Aufgabenstellung die über der aktuellen Aufgabe angezeigt wird.

Beispiel:

```
text: 'Ermitteln Sie alle Orte (keine Duplikate), in denen Kunden oder Angestellte wohnen oder beides!'
```

### `solutionQuery`

In der solutionQuery wird die jeweilige Musterlösung abgelegt. Diese wird von der Datenbank ausgeführt um eine Lösungstabelle zu erhalten, mit der das Ergebnis des Nutzers verglichen wird.

Beispiel:

```
solutionQuery: 'SELECT DISTINCT Ort FROM Kunden UNION SELECT DISTINCT ort FROM Angestellte'
```

### `selectType`

Der selectType gibt den Typen der Aufgabe vor eventuell Lösungshinweise geben zu können. Er wird aktuell nicht verwendet.

Beispiel:

```
selectType: '11'
```

