# Punto de Venta Dolores

Caja de una nevería: dinero en centavos, carrito, descuentos, cobro con inventario y corte del día sobre SQLite.

**Autor:** Jonathan Venancio Aguilar Hernandez  
**Materia:** Desarrollo Móvil Integral · UTNG  
**Basado en:** Manual paso a paso con TDD del Prof. Anastacio Rodríguez García

## Descripción

Para esta actividad armé un punto de venta para una nevería de Dolores Hidalgo. El dominio (`Dinero`, `Producto`, `Carrito`) es Dart puro y maneja todo en centavos enteros para no tener errores de redondeo; encima va una capa de datos en SQLite (`sqflite`) con inventario, cobro y corte del día.

Una regla importante: si el cobro falla, el inventario no se descuenta. Las pruebas de datos corren sin teléfono usando `sqflite_common_ffi`, y también se prueban el cambio, el código duplicado y los avisos de bajo inventario.

## Estructura del proyecto

```text
punto_venta_dolores/
  lib/
    main.dart
  lib/datos/
    base_datos.dart  repositorio_productos.dart  repositorio_ventas.dart
  lib/dominio/
    carrito.dart  dinero.dart  excepciones.dart  producto.dart  venta.dart
  lib/presentacion/
    caja_viewmodel.dart  pantalla_caja.dart
  test/
    datos_test.dart  dominio_test.dart  dominio_test.dart  dominio_test.dart
```

## Cómo correrlo

Todo esto se corre desde la terminal de Visual Studio Code, parado en la carpeta de la app. El repo trae solo el código (`lib/`, `test/` y `pubspec.yaml`), por eso el primer paso es generar la plataforma Android:

```bash
flutter create .
flutter pub get
flutter test
flutter run
```

`flutter create .` no pisa el código de `lib/`; solo agrega las carpetas `android/`, `ios/` y las demás que faltan. Si `flutter pub get` se queja de alguna versión, borra esa línea del `pubspec.yaml` y mete el paquete con `flutter pub add`, que siempre elige una versión compatible.

### Configuración de Android

Con `sqflite` y `path` no hace falta tocar el manifiesto: la plataforma que genera `flutter create .` es suficiente para correrla en el teléfono.

## Generar el APK para el teléfono

Ya con la configuración de Android lista, desde la misma carpeta:

```bash
flutter build apk
```

El archivo queda en `build\app\outputs\flutter-apk\app-release.apk`. Lo pasas al teléfono (cable USB, Drive o como prefieras), lo abres y aceptas instalar apps de origen desconocido. Igual, con el teléfono conectado y la depuración USB activa, puedes correrla directo con `flutter run`.

## Capturas de la app funcionando

Capturas tomadas en el celular con la app corriendo:

<img src="capturas/app/app_1.jpg" alt="Caja con la lista de productos" width="240">
<img src="capturas/app/app_2.jpg" alt="Cobro con el cambio calculado" width="240">
<img src="capturas/app/app_3.jpg" alt="Venta armada con el total" width="240">

## Pruebas con TDD, ronda por ronda

Cada ronda sigue el ciclo del manual: primero la prueba falla en rojo porque el código todavía no existe, luego se escribe lo mínimo para que pase en verde y al final se ordena sin romper nada.

### Ronda 1. El dinero: la regla de oro

**Código:** `lib/dominio/excepciones.dart`, `lib/dominio/dinero.dart`

**Pruebas:** `test/dominio_test.dart`

```bash
flutter test test/dominio_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 1 en rojo](capturas/fases/fase_01_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 1 en verde](capturas/fases/fase_01_verde.png)

### Ronda 2. El Producto

**Código:** `lib/dominio/producto.dart`

**Pruebas:** `test/dominio_test.dart`

```bash
flutter test test/dominio_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 2 en rojo](capturas/fases/fase_02_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 2 en verde](capturas/fases/fase_02_verde.png)

### Ronda 3. El Carrito (el corazón del negocio)

**Código:** `lib/dominio/carrito.dart`, `lib/dominio/venta.dart`

**Pruebas:** `test/dominio_test.dart`

```bash
flutter test test/dominio_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 3 en rojo](capturas/fases/fase_03_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 3 en verde](capturas/fases/fase_03_verde.png)

### Ronda 4. Base de datos local (SQLite)

**Código:** `lib/datos/base_datos.dart`, `lib/datos/repositorio_productos.dart`

**Pruebas:** `test/datos_test.dart`

```bash
flutter test test/datos_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 4 en rojo](capturas/fases/fase_04_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 4 en verde](capturas/fases/fase_04_verde.png)

### Ronda 5. Cobrar: la transacción

**Código:** `lib/datos/repositorio_ventas.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

🟢 **Verde**

![Fase 5 en verde](capturas/fases/fase_05_verde.png)

### Ronda 6. ViewModel y pantalla

**Código:** `lib/presentacion/caja_viewmodel.dart`, `lib/presentacion/pantalla_caja.dart`, `lib/main.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Suite completa en verde

Al terminar todas las rondas corrí `flutter test` sobre el proyecto completo y pasaron todas las pruebas.

![Suite de pruebas completa en verde, con el nombre del autor](capturas/flutter_test_final.png)

## Nota

El código está tal cual viene en el manual. Lo único que cambié fue la sangría, que venía con espacios especiales del Word y rompe el YAML y Dart.
