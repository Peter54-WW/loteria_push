Lotería Push

Juego de lotería mexicana para Android. El cantor corre en un servidor: cada vez que canta una carta, les llega a todos los jugadores de la sala. Si a un jugador le falta una sola carta para ganar, recibe un aviso de "¡Casi!", y cuando alguien grita Lotería el servidor revisa que de verdad haya ganado.

La app no depende solo de las notificaciones: si se pierde alguna, le pregunta al servidor y se pone al día.

Las cartas "El Taco" y "El Elote" se usaron en lugar de dos cartas con nombres ofensivos.


APK

Lista para instalar: apk/LoteriaPush.apk (18.2 MB)

Salida de Flutter: build/app/outputs/flutter-apk/app-release.apk

Para compilarla:

flutter build apk --release --target-platform android-arm64

El APK funciona en teléfonos arm64 (casi todos los Android recientes). Para instalarlo, copia el archivo .apk al teléfono, ábrelo y permite instalar apps de origen desconocido.


Sin Firebase

Este APK se compiló sin google-services.json, así que no usa notificaciones push. En su lugar, la app le pregunta al cantor cada 5 segundos si hay cartas nuevas. Para activar las notificaciones:

1. Crea un proyecto en la consola de Firebase y registra la app Android mx.edu.utng.loteria_push.

2. Copia google-services.json a app/android/app/ y agrega el plugin com.google.gms.google-services.

3. En el servidor instala firebase-admin, define la variable GOOGLE_APPLICATION_CREDENTIALS y arranca con FCM_REAL=1 npm start.

En la app, toca el botón del servidor para escribir la dirección del cantor (http://IP-DE-TU-PC:8080). El celular y la computadora deben estar conectados a la misma red Wi-Fi.


Estructura del código

El proyecto tiene dos carpetas principales:

server: el servidor del cantor, hecho en Node.

server/: baraja.js, lineas.js, mensajes.js, sala.js, enviador.js y servidor.js

server/test: pruebas del servidor

app: la aplicación en Flutter.

app/lib/dominio: las reglas del juego (cartas, tablas, cuándo se gana).

app/lib/infra: la conexión con Firebase, el servidor y el almacenamiento del teléfono.

app/lib/presentacion: las pantallas de la app (inicio, juego y cantor).

app/test: pruebas de la app


Servidor

Desde la carpeta server:

npm install

npm start

El servidor queda escuchando en el puerto 8080. Si no está configurado Firebase, las notificaciones se muestran en la consola en lugar de enviarse.

Lo que hace el servidor:

Crea salas con un código de 5 letras.

Reparte una tabla de 16 cartas a cada jugador.

Canta las cartas en orden aleatorio y no deja cantar dos seguidas en menos de 2 segundos.

Revisa que quien canta Lotería tenga la línea completa.

Borra los tokens de teléfonos que ya no existen.


Capturas de la app

Tomadas en un teléfono con el APK instalado.

Inicio (unirse a una sala)

![](capturas/app_01_inicio.png)

Pantalla del cantor

![](capturas/app_02_cantor.png)

Tabla con frijolitos

![](capturas/app_03_tabla.png)

Te falta una carta

![](capturas/app_04_casi.png)

Lotería (ganador)

![](capturas/app_05_loteria.png)

Sin conexión con el cantor

![](capturas/app_06_error_sin_servidor.png)


Evidencia del ciclo TDD

1. Rojo: las pruebas se escriben primero y fallan.

Las pruebas de test/ se escribieron antes que el código. Al correr flutter test con lib/ todavía vacía, nada compila.

![](capturas/error_01_rojo_no_compila.png)

2. Error real atrapado por una prueba.

Las pruebas de la pantalla del juego fallaron: en la ventana de prueba (800 x 600) el botón LOTERÍA y el mensaje del ganador quedaban abajo de la tabla, fuera de la vista, y la prueba no los encontraba. Se corrigió dándole a la prueba una pantalla del tamaño de un teléfono (1080 x 3200).

![](capturas/error_02_pantalla.png)


Pruebas de escritorio

Se corrieron en Visual Studio Code con el comando flutter test. Cada captura muestra el archivo de prueba abierto y, en la terminal, el nombre de cada prueba y el resultado. En total son 52 pruebas de la app y todas pasan.

1. controlador_test.dart (22 pruebas): unirse a la sala con o sin permiso de notificaciones, aplicar las cartas que llegan por push, ignorar las repetidas o de otra sala, ponerse al día con el servidor cuando falta una carta y marcar al ganador.

![](capturas/01_controlador_test.png)

2. evento_lineas_test.dart (17 pruebas): leer los datos que llegan en cada notificación (cartas, lotería y "casi"), descartar datos incompletos o raros, y reconocer las líneas ganadoras (filas, columnas y diagonales) igual que el servidor.

![](capturas/02_evento_lineas_test.png)

3. pantalla_test.dart (3 pruebas): la pantalla del juego muestra la sala y la espera, el botón LOTERÍA está apagado hasta completar una línea y, cuando gana otro jugador, sale el mensaje y el botón se apaga.

![](capturas/03_pantalla_test.png)

4. partida_test.dart (10 pruebas): las cartas se aplican en orden, una carta repetida no se aplica dos veces, se detecta cuando falta una carta, el botón de Lotería se habilita al completar una línea y nadie más puede cantar si ya hay ganador.

![](capturas/04_partida_test.png)

5. Todas las pruebas juntas (flutter test): 52 pruebas, todas pasan.

![](capturas/05_todas_las_pruebas.png)

Las pruebas del servidor (carpeta server/test) se corren con npm test y necesitan Node.js instalado.


Pruebas rápidas en la app

1. Cantor: en el teléfono A toca "Soy el cantor" y luego "Crear sala". Debe aparecer el código de la sala (por ejemplo K7M2P).

2. Jugador: en el teléfono B escribe tu nombre y el código, y toca "Unirme". Debe aparecer la tabla de 16 cartas.

3. Cantar: en el teléfono A toca "Cantar la siguiente carta". En el teléfono B debe aparecer la carta con su frijolito en menos de 5 segundos.

4. Freno: canta dos veces muy rápido. Debe salir el mensaje "Canta más despacio".

5. Lotería: completa una fila y toca LOTERÍA. Debe salir "¡Ganaste!", después de que el servidor lo confirme.

6. Sin servidor: apaga el cantor. Debe salir en rojo "No se pudo contactar al cantor".


Cómo correr el proyecto

flutter pub get

flutter run

Para correr las pruebas de escritorio:

flutter test
