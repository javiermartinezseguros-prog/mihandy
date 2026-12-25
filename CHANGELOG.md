# Cambios

## 0.24.5 (25/12/2026)

- **Causa real encontrada** (no era timing): la propia radio protege ciertos bloques contra el cable — el PIN de bloqueo, el Gateway/modo de APRS y otras opciones, la calibración de frecuencia, y las rutas de APRS por canal. Cuando el CPS graba un sector que los toca, la radio los vuelve a dejar como estaban, sin avisar. Por eso «la verificación no coincide» se repetía siempre con el Gateway de APRS: no hay forma de cambiarlo por el cable, nunca la hubo. Ahora, antes de grabar, esto se saca de lo que se manda, y al terminar se avisa qué quedó afuera y que hace falta cambiarlo desde el menú de la radio. El resto de los cambios sí se graba.

## 0.24.4 (25/12/2026)

- La pausa y el reintento de 0.24.3 no alcanzaron: a un colega le seguía fallando «la verificación no coincide» con un cambio grande (fusionar 26 canales + gateway APRS). El mensaje ahora dice en qué dirección del archivo falló y qué se esperaba contra qué se leyó, para encontrar la causa real en vez de seguir probando a ciegas.

## 0.24.3 (25/12/2026)

- **Dos arreglos reales encontrados, probando un cambio grande (fusionar 26 canales en una zona + corregir el gateway de APRS) por primera vez**: 1) la radio guarda algunos ajustes en el flash solo cuando se lo piden; la lectura que se hace antes de escribir no se lo pedía, y a veces eso hacía creer que «la radio cambió desde que la leíste» sin ser cierto. 2) grabar un sector del flash le lleva un rato más de lo que tarda en contestar «listo»; si la verificación posterior llegaba justo en ese momento, salía «la verificación no coincide» aunque el dato sí se hubiera grabado bien. Ahora se espera un poco después de cada sector, y si la verificación falla se reintenta una vez más antes de darla por mala.

## 0.24.2 (25/12/2026)

- **Arreglo real encontrado**: al abrir un archivo .opendmr editado (Ctrl+O) y apretar «Escribir en la radio», salía «Primero leé la radio», y leer la radio pisaba el archivo abierto con lo que hubiera en la radio en ese momento (volviendo a pedir lo mismo en un círculo sin salida). Ahora, al escribir un archivo abierto del disco, la app lee la radio en ese momento nomás para saber qué cambió — sin tocar lo que tenías abierto — y sigue como siempre (copia previa, solo los bytes distintos, comprobación).

## 0.24.1 (25/12/2026)

- **Arreglo real encontrado**: al elegir «Ocultar frecuencia» en una zona salía «el archivo tiene ese dato con otro tamaño». El número que usaba esta app para guardarlo ya estaba ocupado en algunas radios por una build de prueba vieja de OpenDMR (nunca llegó a fusionarse, pero quedó grabada en el flash de datos de esas radios, que no se borra al actualizar el firmware). Cambiado a un número que no choca.

## 0.24.0 (25/12/2026)

- **Ocultar frecuencia por canal y por zona**: hasta ahora era un ajuste único de toda la radio (Opciones → pantalla → Opc. pantalla → Ocultar frec., en el handy). Ahora cada **canal** y cada **zona** pueden quedar en «Como la radio/zona», «Mostrar» u «Ocultar»: el canal manda sobre la zona activa, y la zona sobre el ajuste general de la radio. El de zona solo se puede poner desde acá (las zonas no tienen pantalla propia en el firmware); el de canal se puede cambiar desde los dos lados.

## 0.23.0 (20/12/2026)

- **Bug real encontrado y arreglado**: a un colega le compiló con los tres juegos aunque no había tildado «Juegos». Pasaba en dos lugares: en el `Makefile` del firmware (al pasar `SNAKE=1`/`PACMAN=1`/`TETRIS=1` por la terminal, el intento del Makefile de apagarlos si «Juegos» está en 0 no tenía efecto: en `make`, lo que se pasa por la terminal manda sobre una asignación común dentro del archivo — necesitaba `override`) y en esta app (el comando generado mandaba esos tres tildados de fábrica aunque «Juegos» estuviera destildado). Los dos quedaron arreglados.
- **Firmware a medida**: los tildes de los módulos pasaron a ser interruptores de encendido/apagado, más claros. Snake, Pac-Man y Tetris se ven apagados (grises) mientras «Juegos» esté apagado; al prenderlo, si no tenías ninguno elegido, se prende Snake por defecto, y ya no se puede dejar los tres apagados con «Juegos» prendido (hay que elegir al menos uno, o apagar «Juegos»).
- Arreglé el texto cortado de los recuadros «Si ya tenés el compilador» / «Si no lo tenés»: se achicaban en vez de mostrar todo el comando.
- Rearmé «Firmware a medida» en tres columnas (en vez de una sola angosta), para aprovechar el ancho de la pantalla: entra todo (los 10 módulos, los 4 juegos y los dos recuadros de comando) sin hacer scroll a 1366×768. Verificado con una captura real del navegador a ese tamaño.
- Instalación más simple: en vez de bajar el repo entero, ahora hay un `.zip` listo para usar en cada versión de GitHub Releases, con un lanzador para Windows («Abrir MiHandy.cmd») y uno para Linux («abrir-mihandy.sh»), para no tener que buscar `index.html` entre todos los archivos.

## 0.22.0 (19/12/2026)

- **Firmware a medida**: sumé Pac-Man y Tetris a la sección de Juegos (junto a Snake, de la versión anterior). Los tres son de cero, no de ningún fork de terceros. Si tildás los tres juntos, no se puede combinar con ningún `DEBUG=` del firmware (son para desarrollo): si hace falta, sacá algún juego.

## 0.21.0 (19/12/2026)

- **Firmware a medida**: sumé GPS y Satélites a la lista de módulos que se pueden sacar o dejar (la versión anterior decía que quedaban fijos; ya no). Ahora los 10 módulos que no son DMR/FM/APRS se eligen desde esta pantalla.
- Nueva sección de **Juegos** (experimental, apagada de fábrica): tildando «Juegos» aparece el menú en el handy, y por ahora un juego para elegir, **Snake**. Pac-Man, Tetris y Doom van a sumarse acá mismo, cada uno con su propio tilde.

## 0.20.0 (19/12/2026)

- **Firmware a medida**: sumé P25 (fase 1), NXDN y YSF a la lista de módulos que se pueden sacar o dejar (antes eran siempre fijos). Quedan fijos: DMR, FM, APRS, GPS y Satélites.

## 0.19.0 (19/12/2026)

- Nueva sección **Instalar firmware**: verificá si el handy es compatible (lee las memorias por el cargador interno, sin escribir nada) y, si lo es, grabá un `opendmr.bin` directo desde MiHandy, sin pasar por la terminal. Si algún sector queda mal después de reintentar, no reinicia la radio.
- Nueva sección **Firmware a medida**: elegí qué módulos lleva el firmware que vas a compilar vos (M17, D-STAR, ACARS/VDL2/POCSAG, Tier III, Mapas) y te arma el comando `make` para copiar. Si todavía no tenés el compilador instalado, también te arma el comando con el script nuevo del repo del firmware (`tools/toolchain/instalar.sh`/`.ps1`) que lo instala solo.

## 0.18.0 (19/12/2026)

- Nueva sección **Atajos de teclado**: qué tecla (sola o con SK1/SK2, mantenida o no) hace cada acción, igual que Opciones → Teclado en el handy, pero sin tener que tocarlo desde la radio. Si una tecla ya la usaba otra acción de la misma pantalla, se la saca sola (como hace el firmware). Incluye el atajo nuevo «Canal nuevo directo».

## 0.17.0 (19/12/2026)

- Temas: 3 fondos de regalo para la imagen de inicio (de LU3EEW, del firmware Peperina Reloaded), con su vista previa; se usan con un clic, sin tener que buscar una foto propia.

## 0.16.0 (18/12/2026)

- Zonas: botón «Zona de datos» (ACARS 131.550 y VDL2 136.975, solo recepción).
- Zonas «T3 …» y «CAP …»: muestra cómo las lee el handy.
- Modos M17 y D-STAR marcados: no están en el firmware nuevo.
- Ayuda de las funciones nuevas.

## 0.15.1 (18/12/2026)

- Arreglo: «Instalar otro (archivo .json)» fallaba al abrir el cable (Windows y Linux). Ahora pide confirmar con un botón.
- El español incluido suma los textos nuevos del firmware (recibir datos, mensajes APRS, Tier III).

## 0.15.0 (16/12/2026)
- Menú agrupado por títulos: Programación, Comunicación, Mapas y Radio.

## Pruebas en el handy (16/12/2026)
- Comprobados en el equipo: escritura de mensajes y zonas de 80 canales. Después: «probé todos los menús y anda todo bien».

## 0.14.0 (16/12/2026)
- Idiomas: instalar el español (u otro archivo .json), ver y quitar.

## 0.13.0 (16/12/2026)
- IDs DMR de todo el mundo, con ciudad y país (formato «ODID» del firmware; ids_mundial.js: uso no comercial).

## 0.12.0 (16/12/2026)
- IDs DMR: lista por país desde radioid.net, grabada y verificada en el handy.

## 0.11.0 (16/12/2026)
- Mapas dentro de MiHandy: preparar zonas, traer las del handy y grabarlas con verificación.

## 0.10.0 (16/12/2026)
- Satélites: catálogo incluido para elegir cuáles cargar.

## 0.9.0 (16/12/2026)
- Mensajes predefinidos (y bandejas), Satélites (con actualización de órbitas) y Temas.

## 0.8.0 (16/12/2026)
- Zonas de 80 canales (antes 16): botón en Zonas; las planillas CSV grandes amplían solas.

## 0.7.0 (16/12/2026)
- Depuración: bajar los registros de fallas de la radio (solo lectura).

## 0.6.0 (16/12/2026)
- Importar y exportar planillas CSV (contactos, listas TG, canales y zonas).

## 0.5.0 (16/12/2026)
- «Escribir en la radio»: solo los cambios, con copia previa, verificación y reinicio.
- Escritura probada en un DM-32UV real (un byte, persiste tras reiniciar, y restaurado sin diferencias).
- Conocido: justo después de reiniciar, la primera lectura puede fallar; reintentar.

## 0.4.0 (16/12/2026)
- Imagen de inicio, Ajustes de radio y frecuencias que el escaneo saltea.

## 0.3.0 (16/12/2026)
- Secciones VFO, APRS y General (indicativo e ID DMR).

## 0.2.0 (16/12/2026)
- «Leer de la radio» por el cable (solo lee). Lectura probada con un DM-32UV real desde herramientas/leer_radio.py.

## 0.1.0 (16/12/2026) — primera versión de prueba
- Abrir y guardar archivos .opendmr sin tocar lo que no se edita.
- Editar canales, zonas, contactos y listas TG.
- No se conecta con la radio. Probada solo en Linux.
