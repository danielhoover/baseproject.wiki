index.php

```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <script type="text/javascript" src="js/jquery-3.2.1.min.js"></script>
    <script type="text/javascript" src="js/core.js"></script>
</head>
<body>

<button type="button" class="clickMe">Do something</button>

</body>
</html>
```

core.js
```javascript
var variableToSendToPHP = "Value to send";

jQuery(document).ready(function() {

    $('.clickMe').click(function () {
        $.ajax({
            url: "saveit.php",
            method: "post",
            data: {parameterInPostName: variableToSendToPHP},
            success: function (receivedData) {
                console.log(receivedData);
            }
        });
    });

});
```

saveit.php
```php
<?php

/**
 * ajax
 *
 * Copyright (c) 2017 Daniel Hoover
 *
 * @author Daniel Hoover <https://github.com/danielhoover>
 */

var_dump($_POST);
```
