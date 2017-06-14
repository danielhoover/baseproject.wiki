Im nun folgenden Tutorial möchte ich Ihnen nahebringen wie Sie diesen Quelltext für Ihre Projektarbeit einsetzen können.

Im ersten Schritt wollen wir die Adressverwaltung um ein weiteres Feld erweitern - Email. Allerdings wollen wir, dass das Feld Email kein Pflichtfeld ist.
Im zweiten Schritt wollen wir, dass es für einen Adressdatensatz eine Detailansicht gibt. (aktuell kann man die Werte nur sehen wenn man auf bearbeiten klickt)
Im dritten Schritt erweitern wir die Detailansicht um einen Button "[VCard](https://de.wikipedia.org/wiki/VCard) herunterladen".

## Schritt 1 - Adressverwaltung um ein weiteres Feld erweitern (Email)

3 Dinge müssen wir grundsätzlich erledigen:
1. Muss das Feld abgespeichert werden - d.h. wir müssen unsere Tabelle um ein Feld erweitern
2. Muss das Feld auch im Bearbeiten und Neu View mit ausgegeben werden.
3. Müssen Werte die abgeschickt werden auch mit an das Model übergeben und das Model muss die Daten speichern

### Tabelle address um Feld email erweitern

phpMyAdmin aufrufen, die richtige Datenbank auswählen und zur Tabelle address navigieren. Dort auf Struktur klicken. Unterhalb von Struktur findet sich die Möglichkeit x Spalten (an den Anfang, das Ende, nach einem bestimmten Feld einzufügen). Natürlich könnten Sie die Tabelle auch mit einem 

```sql
ALTER TABLE `address` ADD `email` VARCHAR(255) NOT NULL;
``` 

selbst erweitern - aber wir sind faul und klicken uns über die Oberfläche von phpMyAdmin dieses SQL Statement zusammen. Wir entscheiden uns dafür 1 Spalte an das Ende der Tabelle einzufügen und klicken auf "ok". Als Namen für die Spalte vergeben wir "email" und als Datentyp wählen wir varchar aus. Die Länge des Feldes beträgt 255. Mit einem Klick auf speichern ist dieser Teilschritt abgeschlossen.

### Das Feld im Bearbeiten und Neu View mit ausgeben

Damit wir das Feld im View ausgeben können benötigen wir diese Information auch vom Model. Wir gehen aber erstmal davon aus, dass wir diese Information hätten und fügen einfach das Feld unserem Formular im View unter includes/views/address.php nach dem Feld von Ort hinzu.

```html
[...]
<div class="form-group">
	<label for="city">Ort:</label>
	<input type="text" name="city" class="form-control" id="city" value="<?php echo $this->city; ?>">
</div>
<!-- das neue Feld: -->
<div class="form-group">
	<label for="email">Email:</label>
	<input type="email" name="email" class="form-control" id="email" value="<?php echo $this->email; ?>">
</div>
[...]
```

In der gleichen Datei könnten wir im JavaScript unser Feld bei requiredFields mit aufnehmen sofern wir aus dem Feld ein Pflichtfeld machen wollen würden. Wollen wir aber nicht. Es soll optional bleiben. Zufälligerweise ist der Bearbeiten und Neu View genau der gleiche, dass heißt wir haben mit dem einen Feld das wir hinzugefügt haben gleich zwei Dinge auf einmal erledigt. Fehlt nur noch, dass im letzten Schritt der Wert in der Datenbank gespeichert und aus der Datenbank geholt wird wenn man auf speichern klickt.

### Das Model und den Controller mit der neuen Information füttern