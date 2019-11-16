Welcome to the APPLICACIONES-MOVILES wiki!



NOTES


https://rextester.com/VTQTH67911


https://www.w3schools.com/js/tryit.asp?filename=tryjson_parse
<!DOCTYPE html>
<html>
<body>

<h2>Create Object from JSON String</h2>

<p id="demo"></p>

<script>
var text = '{"name":"John", "isan":"function(){precio=273; if(precio<274) {liminf=0;cuota=0;tasa=2;isan=1;}else {if(precio<329){liminf=274;cuota=5499;tasa=5;isan=2;}} return isan;}","city":"New York"}';var obj = JSON.parse(txt);
obj.isan = eval ("("+obj.isan+ ")");
document.getElementById("demo").innerHTML = obj.name + ", " + obj.isan(); #el nombre del objeto y el resultado de ejecutar la funcion#
</script>

</body>
</html>


### Objeto XML HttpRequest
<!DOCTYPE html>
<html>
<body>

<h2>Using the XMLHttpRequest Object</h2>

<div id="demo">
<button type="button" onclick="loadXMLDoc()">Change Content</button>
</div>

<script>
function loadXMLDoc() {
  var controller = new XMLHttpRequest();
  controller.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      document.getElementById("demo").innerHTML =
      this.responseText;
    }
  };
  controller.open("GET", "xmlhttp_info.txt", true);#abre controller y traime el archivo xmlhttp_info.txt que está en el servidor#
  controller.send();
}
</script>

</body>
</html>