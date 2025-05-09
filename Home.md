Cambiar pagina inicial del mes actual al mes anterior: (Gracias Rober)

```php
 if (isset($_GET['nav']) && $_GET['nav'] === 'prev') {
-    $startObj->modify('-1 month');
-    $endObj->modify('-1 month');
+    $startObj->modify( 'first day of previous month' );
+    $endObj->modify( 'last day of previous month' );
     $fechaInicio = $startObj->format('Y-m-d');
     $fechaFin = $endObj->format('Y-m-d');
 }
 if (isset($_GET['nav']) && $_GET['nav'] === 'next') {
-    $startObj->modify('+1 month');
-    $endObj->modify('+1 month');
+    $startObj->modify( 'first day of next month' );
+    $endObj->modify( 'last day of next month' );
     $fechaInicio = $startObj->format('Y-m-d');
     $fechaFin = $endObj->format('Y-m-d');
 }
```