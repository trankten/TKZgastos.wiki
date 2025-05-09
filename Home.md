Cambiar pagina inicial del mes actual al mes anterior: (Gracias Rober)

```php
-$fechaInicio = isset($_GET['fecha_inicio']) ? $_GET['fecha_inicio'] : date('Y-m-01');
-$fechaFin = isset($_GET['fecha_fin']) ? $_GET['fecha_fin'] : $ultimaFecha;
+$fechaInicio = isset($_GET['fecha_inicio']) ? $_GET['fecha_inicio'] : date('Y-m-d', strtotime('last day of previous month'));
+$fechaFin = isset($_GET['fecha_fin']) ? $_GET['fecha_fin'] : date('Y-m-d', strtotime('first day of previous month'));
```