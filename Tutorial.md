Im nun folgenden Tutorial möchte ich Ihnen nahebringen wie Sie diesen Quelltext für Ihre Projektarbeit einsetzen können.

* Im ersten Schritt wollen wir die Adressverwaltung um ein weiteres Feld erweitern - Email. Allerdings wollen wir, dass das Feld Email kein Pflichtfeld ist.
* Im zweiten Schritt wollen wir, dass es für einen Adressdatensatz eine Detailansicht gibt. (aktuell kann man die Werte nur sehen wenn man auf bearbeiten klickt)
* Im dritten Schritt erweitern wir die Detailansicht um einen Button "[VCard](https://de.wikipedia.org/wiki/VCard) herunterladen".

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

Bisschen komplizierter - weil ungewohnt ist, dass ausgerechnet dieser View über AJAX und die REST Schnittstelle an die Anwendung geschickt wird. Das heißt wir müssen nicht nach einem Controller suchen, sondern nach dem REST Service. Dieser findet sich im Ordner includes/restservices/Address.php

Hier sind 4 Methoden definiert die je nachdem was für eine Methode an die API geschickt wird ausgeführt (Create, Read, Update oder Delete) wird. Klickt der Nutzer auf bearbeiten oder neu, so erhält er das Formular wegen des GET Requests. In der Zeile 25 innerhalb der Methode getRequest der Datei includes/restservices/Address.php werden mit dem Aufruf der statischen Methode 

```php
$dataForView = AddressModel::getAddressById($data['id']);
```

bereits die Werte aus der Datenbank geholt und mittels

```php
$view->setData((array) $dataForView);
```

an den View übergeben. D.h. wir müssen nur prüfen ob das Model auch den Wert von email holt. Dafür gehen wir mit dem Cursor auf den Methodenaufruf "**getAddressById**" und navigieren über den PHPStorm zur Implementierung dieser Methode. In Windows mit der Tastenkombination STRG + B beim Mac mit CMD + B. Glücklicherweise steht im SQL Statement SELECT * FROM address - d.h. das automatisch sämtliche Spalten selektiert werden. Würden hier die Felder einzeln aufgezählt werden die zurückgegeben werden sollen, z.B. mittels SELECT id,userId,firstname,lastname,street,zip,city FROM address dann müssten wir an die Liste noch ,email mit anfügen. Das können wir uns aber sparen. Wie schön. :-)

Dann wäre das ausgeben von Werten aus der Datenbank schon abgehakt ohne, dass wir was getan hätten. Wie sieht es denn mit dem speichern der Werte aus wenn eine Adresse angelegt oder eine bestehende Adresse bearbeitet wird?

Dafür müssen wir einen Blick in die Methoden createRequest (für erzeugen POST Methode) und saveRequest (fürs Speichern PUT Methode) werfen. Scheinbar wird in beiden Fällen nur geprüft ob die Pflichtfelder Werte haben und anschließend wird $data einfach komplett an die jeweiligen statischen Methoden

```php
AddressModel::createNewAddress($data);
```

```php
AddressModel::saveAddress($data);
```

übergeben. D.h. auch hier müssen wir nur sicherstellen, dass diese Methoden unser "email" berücksichtigen. Wir prüfen beide Methoden nacheinander. Navigieren zur Implementierung der Methode AddressModel::createNewAddress indem wir mit dem Cursor auf die Methode "createNewAddress" gehen und STRG + B (Mac CMD + B) drücken.

Hier stellen wir fest, dass email leider fehlt und wir somit gezwungen sind einerseits email anzugeben und als letzten Parameter der VALUES auch den Wert von email mit übergeben.

```php
$sql = "INSERT INTO address(userId,firstname,lastname,street,zip,city,email) VALUES('".$db->escapeString($data['userId'])."','".$db->escapeString($data['firstname'])."','".$db->escapeString($data['lastname'])."','".$db->escapeString($data['street'])."','".$db->escapeString($data['zip'])."','".$db->escapeString($data['city'])."','".$db->escapeString($data['email'])."')";
```
Damit hätten wir erledigt, dass das Feld beim erzeugen von neuen Adressen berücksichtigt wird erledigt.

Jetzt wollen wir noch prüfen ob es beim speichern berücksichtigt wird. In der gleichen Datei includes/models/AddressModel.php in der Zeile 54 ist die Implementierung vom speichern von Werten. Ein Blick auf das SQL Statement zeigt, dass auch leider hier noch nicht berücksichtigt wurde. Das heißt wir müssen email hinzufügen:

```php
$sql = "UPDATE address SET firstname='".$db->escapeString($data['firstname'])."',lastname='".$db->escapeString($data['lastname'])."',street='".$db->escapeString($data['street'])."',zip='".$db->escapeString($data['zip'])."',city='".$db->escapeString($data['city'])."',email='".$db->escapeString($data['email'])."' WHERE id=".intval($data['id']);
```

Glückwunsch! Jetzt müssten wir nur noch Testen, ob unsere Änderungen auch funktioniert haben. Glückwunsch - Sie haben Schritt 1 geschafft!

## Schritt 2 - Detailansicht für einen Adressdatensatz

Im Prinzip benötigen wir einen neuen View und einen neuen Controller für das vorhaben. Anschließend müssen wir nur auf diesen View verlinken. Wir denken uns einfach einen neue URL für unsere Detailansicht aus. Sagen wir, dass eine Detailansicht erreichbar ist unter der URL /adresse?id=XY wobei XY für eine ID der Tabelle Adresse steht.

Was ist also zu tun?
* Eine Route für die URL /adresse definieren und hierfür einen eigenen Controller vorsehen.
* einen neuen Controller erzeugen mit Namen AddressDetailController und implementieren
* einen View erstellen für die Detailansicht mit Namen addressdetail.php

### Route /adresse hinzufügen

Wir öffnen die Datei includes/routes.php und fügen eine neue Route an das Ende hinzu:

```php
[...]
$route['/logout.html'] = array('controller' => 'LogoutController', 'uniqueName' => 'logout');

//neue Route:
$route['/adresse'] = array('controller' => 'AddressDetailController', 'uniqueName' => 'addressdetail'); 
```

### neuen Controller erzeugen mit Namen AddressDetailController

Am besten kopieren wir uns einen bestehenden Controller und benennen diesen um. Dafür nehmen wir den IndexController als Kopiervorlage.

Benennen Sie die kopierte Datei IndexController.php bitte AddressDetailController.php. Die Klasse in AddressDetailController.php muss auch noch von class IndexController extends Controller in class AddressDetailController extends Controller umbenannt werden.

Als $viewFileName nehmen wir nicht "index" sondern "addressdetail" wie wir uns das schon für Schritt 3 überlegt haben. $loginRequired = true lassen wir so - immerhin wollen wir nicht, dass jemand der nicht angemeldet ist einen Adressdatensatz zu sehen bekommt.

In der Methode run passen wir noch den title an zu Adressdetail. username lassen wir so. Die letzte Zeile in der Methode run ändern wir noch ab sodass wir dort $this->view->address = AddressModel::getAddressById($id); stehen haben.

```php
<?php

/**
 * @author Daniel Hoover <https://github.com/danielhoover>
 */
class AddressDetailController extends Controller
{
	protected $viewFileName = "addressdetail"; //this will be the View that gets the data...
	protected $loginRequired = true;


	public function run()
	{
		$this->view->title = "Adressdetails";
		$this->view->username = $this->user->username;

		$this->view->address = AddressModel::getAddressById($id);
	}

}
```
Wir nutzen aktuell eine Variable $id aus dem "nichts". Die hat aktuell noch keinen Wert. Wenn eine Id gesetzt ist, dann soll überhaupt erst ein Wert für $this->view->address gesetzt werden. Parameter über GET bekommen wir über die vordefinierte Variable $_GET. Es gibt eine Funktion isset() von PHP die für uns überprüft ob eine Variable gesetzt ist. Die nehmen wir her.

```php
<?php

/**
 * @author Daniel Hoover <https://github.com/danielhoover>
 */
class AddressDetailController extends Controller
{
	protected $viewFileName = "addressdetail"; //this will be the View that gets the data...
	protected $loginRequired = true;


	public function run()
	{
		$this->view->title = "Adressdetails";
		$this->view->username = $this->user->username;

		if(isset($_GET['id']))
		{
			$id = $_GET['id'];
			$this->view->address = AddressModel::getAddressById($id);
		}
	}

}
```

Jetzt sollten wir vielleicht noch verhindern, dass ein Nutzer einfach den GET Parameter verändert und so durch Zufall zugriff auf eine Adresse erhalten würde, die nicht seine ist. Wir wissen ja welche Id der aktuell angemeldete Nutzer hat und bei der Adresse ist eine userId gespeichert. Wenn die nicht zusammenpassen, dann setzen wir $this->view->address wieder auf null - und somit glaubt der view, dass entweder keine Id oder eine ungültige Id übergeben worden ist.

```php
<?php

/**
 * @author Daniel Hoover <https://github.com/danielhoover>
 */
class AddressDetailController extends Controller
{
	protected $viewFileName = "addressdetail"; //this will be the View that gets the data...
	protected $loginRequired = true;


	public function run()
	{
		$this->view->title = "Adressdetails";
		$this->view->username = $this->user->username;

		if(isset($_GET['id']))
		{
			$id = $_GET['id'];
			$this->view->address = AddressModel::getAddressById($id);
			if($this->view->address !== null && $this->view->address->userId != $this->user->id)
			{
				$this->view->address = null;
			}
		}
	}

}
```

Das müsste reichen um den View mit Daten versorgt und das ganze vor fremden Zugriff geschützt zu haben. Als nächstes muss nur noch der View erstellt und irgendwo ein Link auf diesen neue URL gesetzt werden.