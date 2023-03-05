With ajax one of the most interesting things is if you make an event on the page, is not necessary to reload the page. You will see the new things in the piece of the section you need to see. 

To use it, you can implement it using CDN head. Search for new versions  
```
 <head>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.6.3/jquery.min.js"></script>
</head> 
```
## Basic example of a ajax structure 
![image](https://user-images.githubusercontent.com/43184649/222937777-b9d03caf-f6a5-450f-94ea-53a222ecbb4a.png)

```
<body>

    <input type="button" value="SALUDAME" onclick="saludame();">
    <div id="mostrar_mensaje"></div>

    <script>
        function saludame() {
            var parametros = {
                "nombre": "dostin",
                "apellido": "hurtado",
                "telefono": "123456789"
            };
            // pasamos los parametros a nuestro php 
            $.ajax({
                data: parametros,
                url: 'codigo_php.php',
                type: 'POST',

                beforesend: function() {
                    $('#mostrar_mensaje').html("Mensaje antes de Enviar");
                },

                success: function(mensaje) {
                    $('#mostrar_mensaje').html(mensaje);
                }
            });
        }
    </script>
</body>
```