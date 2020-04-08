Um Ihre in den Übungsaufgaben vorbereiteten Arbeitsergebnisse mit dem Baseprojekt durchzuführen sind folgende Dinge Voraussetzung:

## Arbeitsergebnisse die hierfür Vorliegen müssen

* [x] Konzeptdokument
* [x] ER-Diagramm umgesetzt in phpMyAdmin (evtl. Datenbankdump für Ihre Teamkollegen mit (optional) Dummydaten)
* [x] Alle Screens Ihrer Anwendung / Spiel umgesetzt mittels Bootstrap und eigenem CSS / JavaScript
* [x] SQL Statements für das holen, schreiben, löschen und updaten von Daten in Ihren Tabellen

# Schritt 1: kopieren Ihrer Arbeitsergebnisse in einen Ordner im Baseprojekt

Kopieren Sie zunächst einmal Ihre Arbeitsergebnisse in das Baseprojekt. Ihr Konzeptdokument können Sie in einen Ordner z.B. **documentation** oder **docs** oder was für ein Name auch immer beliebt hineinkopieren.

Die umgesetzten Screens inklusive js/css/img Ordnern kopieren Sie in einen Ordner beliebigen Namens. z.B. **screens**, **ourstuff** oder was auch immer. Wichtig ist, dass egal wie Sie die Sache nennen, dass Sie sich das merken und das Sie nichts vom Baseprojekt überschreiben.

D.h. jetzt ist sichergestellt, dass das Baseprojekt noch immer alle Dateien hat und Ihre Arbeitsergebnisse sind auch zu finden.

# Schritt 2: Verstehen wie Controller, Route und View miteinander arbeiten

Nehmen wir einmal an, dass der Screen den Sie für das Login umgesetzt haben in Ihren Screens unter dem Namen login.html zu finden ist. Für das MVC Pattern müssen wir zunächst einmal einen Controller hierfür erzeugen. Der Controller (als Wiederholung) versorgt den View mit Daten (die er vom Model holt) und kümmert sich um Formulareingaben etc. Für unser Verständnis einigen wir uns darauf, dass der login View von unserer login.html auch einen LoginController hat. Natürlich können Sie den auch anders nennen - aber die Gefahr ist groß, dass für Verwirrung sorgt. Jeder Ihrer Screens benötigt einen eigenen Controller. Damit das System weiß welcher Controller für welche URL aufgerufen werden muss, muss dies in einer Route bekannt gemacht werden. Hierfür ist die Datei includes/routes.php zuständig. Sie definieren die URL die aufgerufen wird und sagen welcher Controller dafür zuständig ist. Außerdem können Sie noch einen eindeutigen Namen vergeben unter der die View / Controller / Routenkombination im View bekannt gemacht wird. Wozu dies nützlich ist wird gleich noch klar.

Sie werden vermutlich festgestellt haben, dass sich manches HTML sehr ähnlich ist. Insbesondere der Kopfbereich und der Footer haben oftmals die Eigenschaft sich bis auf ein paar wenige Kleinigkeiten sehr stark zu ähneln. Weil das so ist gibt es 2 parts die in den Views einfach nur eingebunden werden. Nämlich den header und den footer. Der Rest der nicht ähnlich ist wird in den View selbst heingepackt. Bevor Sie das machen verschieben Sie bitte die Dateien includes/views/parts/header.php und includes/views/parts/footer.php in einen Unterordner den Sie erstellen includes/views/parts/old/header.php und includes/views/parts/old/footer.php. Vorteil: Sie haben die alten Sachen noch so lange bis Ihre Dinge fertig sind und können schauen ob Sie in diesen Dateien vielleicht nützliches für Ihre Zwecke entdecken. Legen Sie dann neue header und footer.php Dateien an und kopieren Sie das für Ihr Projekt entsprechende Markup in diese beiden Dateien.

Gleiches gilt für die Dateien die includes/views/ liegen.

Vergessen Sie abschließend bitte nicht (sofern Sie einen eigenen Controller angelegt haben), dass Sie im Controller noch den Namen des richtigen Views angeben. Nehmen wir an Sie hätten eine Datei Namens wasserhahn.html, dann legen Sie eine Route an die /wasserhahn.html heißt und auf einen Controller WasserhahnController verweist. Im Controller selbst definieren Sie den Namen des views "wasserhahn" und legen dann im Views Ordner eine wasserhahn.php Datei an die das Markup ohne Header und Footer enthält.

# Schritt 3: Nutzen Sie die Dinge die bereits fertig sind

Wichtig für Sie ist, dass Sie die User Klasse so anpassen/erweitern, dass die SQL Statements zu Ihrem Datenbankschema passen. Sollten Sie das gemacht haben, dann ist der Registrierungs/Loginteil eine Sache die schnell erledigt ist. In den Controllern können Sie definieren ob ein Controller erfordert, dass ein Nutzer angemeldet sein muss, damit er diesen aufrufen darf. D.h. Sie können Views vor nicht angemeldeten Nutzern verbergen bzw. einen Aufruf dieser Views durch nicht angemeldete Nutzer verhindern.

Vermutlich haben Sie keine Tabelle "address" aber dafür eine "highscore" Tabelle oder sonstige weitere Tabellen abgesehen von der Nutzertabelle. Nutzen Sie das AddressModel als Kopiervorlage für Ihre anderen Tabellen und fügen Sie die von Ihnen vorbereiteten SQL Statements nach dem Schema ein wie Sie es dort in dem AddressModel bereits implementiert sehen.

# Schritt 4: wo notwendig (in wenigen Ausnahmefällen) erweitern Sie auf Basis dessen was Sie gesehen haben

In den wenigsten Fällen müssen Sie selbst Dinge schreiben. Die Regel sollte eher sein, dass Sie die Prinzipien die Sie in der Dummyanwendung gesehen haben für Ihre Zwecke nutzen bzw. nutzbar machen. In bestimmten Ausnahmefällen (z.B. Bildupload) kann es aber sein, dass Sie eine eigene Methode im entsprechenden Controller hinzufügen müssen. Sollten Sie hierbei Hilfe benötigen zögern Sie bitte nicht mir eine Email zu schreiben. Beachten Sie aber, dass ich an Wochenenden und zu unchristlichen Zeiten eher nicht antworten werde.

