# Costa 204 — guía para agentes

Solo Costa 204. Lo común (repo, domotica-hub, integración `hpa4911`, reglas) está en el
[`AGENTS.md` de la raíz](../../AGENTS.md). Nada de este archivo aplica a Lote 101.

## Identidad

| | |
|---|---|
| Id en domotica-hub | `costa204` (servidores `ha-costa204`, `hacfg-costa204`) |
| Ubicación en HA | Costa 204 |
| Home Assistant | Core 2026.11.1 (actualizado 11/11/2026 07:14, tras backup completo 6beeb1fd); OS 18.5 (actualizado 11/11/2026 07:24) |
| Escala | ~1100 entidades, ~96 automatizaciones, ~17 scripts, 17 áreas |
| Áreas | estar, comedor, cocina, galería, baño galería, habitación principal, habitación de servicio, chicas, hall dormitorios, baño dormitorios, hall planta baja, toilette, lavadero, subsuelo, accesos, exterior, cooperativa |

## Subsistemas

- **Calefacción eléctrica por zonas**: 9 termostatos (dormitorios 1 y 2, galería, habitación
  principal, baños, hall dormitorios, estar, cocina-comedor) con fase, muestras, runtime y kWh
  por zona, y estado previo para restaurar.
- **Termotanques eléctricos** (habitación principal y lavadero) con limitador de potencia. El
  termotanque eléctrico existe solo en esta casa.
- **Solar**: inversor y pronóstico de producción; automatización "Corte – evaluar margen solar".
- **Cortes de luz**: bloqueo de dispositivos durante el corte y restauración de estado previo.
- **Aire York del estar** ("AC Estar"): único aire de la casa, trifásico. **No** tiene entidad
  `climate`: solo medición de consumo (`sensor.ac_estar_consumo`, `sensor.ac_estar_energy`).
  En las habitaciones hay ventiladores.
  **Medición inferida, no directa**: el powermeter mide toda la casa; `binary_sensor.ac_estar_prendido`
  se deducía de "fase T > 1500 W" y `sensor.ac_estar_consumo` restaba bases a las tres fases.
  Eso da falsos positivos con calefacción/termotanques en la fase T.
  **Desde el 11/11/2026 el York está desconectado** (controlador retirado, placa en
  reparación): el binario quedó fijo en `false` (la fórmula original está comentada dentro del
  helper). Al volver el equipo, detectarlo como carga trifásica (subida simultánea y pareja en
  R, S y T), no por una sola fase. Ver la página de Notion del York (receptor IR,
  extensión de cable y opción de módulo ESPHome si es fabricación Midea).
- **Pileta**: filtrado programado, protección del filtro sin agua en el skimmer, llenado con
  verificación, ionizador.
- **Riego** con suspensión por lluvia reciente y alerta de bomba sin consumo.
- **Accesos**: cerradura principal Tuya vía Xtend Tuya (desde 20/10/2026; la TTLock
  "Puerta Principal" vieja está rota y deshabilitada). TTLock "Puerta Lateral" con gateway.
  Script "Huésped: generar acceso (puertas y app)" y datos de inquilino.
  **Bienvenida hablada** (11/11/2026): generar el acceso del huésped deja
  `input_boolean.bienvenida_inquilino_pendiente` en on; la primera apertura con clave
  temporal (`event.puerta_principal_unlock_user_temporary`) dispara, 10 s después,
  `script.bienvenida_inquilino` en todos los parlantes disponibles (lista `parlantes` dentro
  del script; sumar ahí los nuevos), con el nombre de `input_text.inquilino_nombre`. Así no salta cuando entra la inmobiliaria a revisar
  (a menos que use una clave temporal).
  Huella n.º 2 de la cerradura principal = el dueño (sirve para distinguir su llegada de la
  de un inquilino). Tarjetas n.º 102 y 103 = llaveros de huéspedes (cada llavero trae además
  su tarjeta TTLock de la puerta lateral: "Inquilino 2" = 102, "inquilino" = 103); el aviso de
  Telegram los nombra "el huésped (llavero 102/103)". Ver `manual-interno.md`.
- **Reservas de Airbnb (11/11/2026)**: `calendar.reservas_airbnb` (integración Remote Calendar con
  el iCal de exportación de Airbnb; el link es secreto: solo en la integración, nunca en el repo ni en
  Notion). Eventos "Reserved" = reservas; "Airbnb (Not available)" = bloqueos.
  `automation.huesped_airbnb_generar_acceso_el_dia_antes_de_la_llegada` (10:00 del día anterior):
  carga entrada 12:00 / salida 11:00 y corre `script.huesped_generar_acceso`, que ahora también
  cambia la contraseña del usuario `inquilino` (`pyscript.inquilino_cambiar_password`,
  `pyscript/inquilino_password.py`) y manda por Telegram el mensaje listo para pegar en el chat
  de la plataforma. `automation.huesped_airbnb_cerrar_acceso_a_la_app_al_irse` (día de salida
  11:00): contraseña al azar, salvo que ese día entre otra reserva. HomeExchange: pendiente.
  **Telegram y asteriscos (19/12/2026):** el bot de Telegram interpreta `*` y `_` como formato; un
  `*` suelto en el texto hace fallar el envío ("Can't parse entities") y el mensaje para el huésped no
  llega, aunque las claves sí se carguen. No usar esos caracteres en los mensajes del script
  (se cambió "borrá con *" por "borrá con la tecla asterisco").
- **Colector solar según calendario (12/11/2026)**: `automation.colector_solar_pausa_mientras_no_hay_nadie`
  (alias "Colector solar - según calendario de uso") prende o pausa `automation.colector_solar_encendido`.
  La casa "se usa" si hay una reserva "Reserved" en `calendar.reservas_airbnb` o cualquier evento en
  `calendar.uso_propio_costa_204` (Local Calendar) entre hoy y los próximos N días, o si `modo_casa`
  está en Presente o Inquilino. N (precalentamiento) = (`input_number.pileta_temperatura_objetivo_llegada`,
  28 °C, menos la última `sensor.temperatura_pileta_con_circulacion`) / `input_number.pileta_ganancia_neta_solar_por_dia`
  (2 °C/día), entre 2 y 5 días. Medido 11-12/11/2026 con sol: de día +6 °C, de noche -4 °C sin cubrir. Revisa a las 06:00, al iniciar HA y al cambiar
  `modo_casa`. Los bloqueos "Airbnb (Not available)" **no** cuentan: las estadías propias se cargan en
  "Uso propio Costa 204" (cargado: 25/12/2026 al 02/01/2027, Navidad y Año Nuevo; corregido el 24/12, antes 23/12–04/01).
- **Cupo diario de filtrado (12/11/2026)**: `script.filtro_periodico` (turnos de 30 min del schedule
  `schedule.filtradodiario` y de las 00:00) no arranca si la bomba ya anduvo
  `input_number.pileta_horas_de_filtrado_por_dia` (6 h) en el día, contando el calentamiento solar
  (`sensor.exterior_controlador_nicho_pileta_filtro_pileta_horas_hoy`). El mínimo de las 23:00
  (`automation.pileta_filtrado_diario_minimo`, 4 h) y el solar no tienen cupo.
- **Red Wi-Fi: Google Nest Wifi** (router y puntos; los parlantes Nest de las habitaciones también
  son puntos de la malla). Se administra desde la app Google Home. **No es Deco** (el Deco es de
  Lote 101). Los huéspedes usan hoy la red principal; si se arma la red de invitados de Nest Wifi,
  hay que compartirle los TV y parlantes ("dispositivos compartidos") para que puedan transmitir.
- **Shelly sin contraseña (relevado 11/11/2026)**: los 30 Shelly de la casa (26 Dimmer 2, 1PM del
  extractor del toilette, sensor de movimiento, 2 H&T, RGBW2 de la pileta, i4 Gen3) están en HA
  sin usuario ni contraseña: cualquiera en la red principal puede abrir su página y cambiarlos.
  Prioridad: sacar a los huéspedes de la red principal (red de invitados de Nest Wifi). Ponerles
  clave exige además actualizar las credenciales de cada uno en HA, o quedan no disponibles.
- **Seguridad**: Alarmo (sirena), 5 cámaras (Foscam: Frente_Patio_Interno, Frente_izquierda,
  Fondo_Izquierdo, Lateral_Derecho; más Camara Entrada), modo casa (Presente/Ausente) con sugerencia
  automática si todos están fuera más de 1 h.
- **Cortinas**: verificadas el 11/11/2026 tecla por tecla (blackout habitación principal
  `cover.sonoff_1001d8d39c`, baño principal `…10013b0fa3`, dormitorio 1 `…100155bd91`, baño
  dormitorios `…10013af029`, dormitorio 2 `…100155bb02`, habitación de servicio `…10013af1d0`).
  La del ventanal del estar (`…10013b0576`) tiene controlador pero la cortina **no está
  instalada**. Ventiladores de techo en las habitaciones.
- **Integraciones/complementos**: eWeLink y Sonoff LAN, Shelly, Tuya, Node-RED, Mosquitto,
  Google AI (conversación/TTS/STT), Telegram.

## Conocido / pendientes

- **Luz blanca de las cámaras Foscam: apagada a propósito.** La de `Frente_Patio_Interno`
  (frente, da al garage) estaba siempre prendida: no cumple función, queda fea y consume de
  la alimentación PoE. Se apagó el 11/11/2026 (`switch.frente_patio_interno_white_light` en
  `off`). La visión nocturna infrarroja (`*_infrared_mode`) queda activa. No volver a
  encenderla; si la cámara la reenciende sola, agregar una automatización que la apague.
- **Extractores con apagado automático a los 15 min**: toilette, baños de dormitorios y (desde
  11/11/2026) baño principal (`automation.extractor_bano_principal_auto_off_15_min`) y baño de
  la galería (`automation.extractor_bano_galeria_auto_off_15_min`). Todos los extractores lo
  tienen. Luz de la parrilla: se apaga sola si la galería quedó 1 h apagada.
- **Sensores de temperatura de los baños (revisado 01/12/2026)**:
  - Baño principal: el Shelly H&T gen1 (`sensor.sensor_temperatura_bano_habitacion_principal_temperatura`)
    **volvió a reportar** (el 11/11 no andaba): mide cada ~10 min y es el que usa
    `climate.termostato_bano_principal`. El Sonoff/eWeLink TH01 del mismo baño
    (`sensor.sensor_temperatura_bano_habitacion_principal_temperature`) está no disponible desde
    antes del 23/11 (pila o vínculo Zigbee con el hub eWeLink).
  - Baño de dormitorios 1 y 2: el Sonoff/eWeLink TH01 (`sensor.sensor_temperatura_bano_habitaciones_temperature`)
    anda (batería 91 %), pero `climate.termostato_bano_dormitorio_1_y_2` (YAML) **no lo usa**: sigue
    la temperatura del NSPanel del dormitorio 1 (`sensor.sonoff_10017cb765_temperature`), verificado
    por historial. Para que regule por el baño hay que cambiar su `target_sensor` en el YAML.
  - **Sensores con respaldo (01/12/2026)**, helpers de plantilla creados desde la UI:
    `sensor.temperatura_bano_dormitorios_con_respaldo` (TH01 del baño; si se cae, promedio de los NSPanel
    de los dormitorios 1 y 2) y `sensor.temperatura_bano_principal_con_respaldo` (Shelly H&T → NSPanel de la
    habitación principal; el TH01 de la suite se eliminó). Pendiente (a mano, YAML): poner esos sensores como
    `target_sensor` de `climate.termostato_bano_dormitorio_1_y_2` y `climate.termostato_bano_principal`,
    y recargar los termostatos genéricos (o reiniciar).
- **NSPanel (firmware de fábrica)**: solo maneja equipos de la cuenta eWeLink (Sonoff) y su
  propia calefacción. El complemento **eWeLink Smart Home** (CoolKit, legado) que subía
  entidades de HA a eWeLink —así aparecían las luces Shelly en el panel— fallaba (archivo de
  datos dañado) y el 11/11/2026 se **desinstaló para reinstalarlo, pero ya no compila**: el
  repo `CoolKit-Technologies/ha-addon` está archivado desde el 24/02/2026. El complemento
  nuevo (`iHost-Open-Source-Project/hassio-ihost-addon`) no sube equipos de HA a eWeLink.
  Las entidades plantilla `ewelink_virtual_*` quedaron sin uso. Camino elegido para manejar
  todo desde los paneles: **NSPanel Easy (ESPHome)**, piloto en el panel de la galería (plan y
  riesgos en [`nspanel.md`](nspanel.md)). El
  repositorio de ESPHome ya está en la tienda de complementos.
- **Guía para huéspedes con IA (11/11/2026)**: agente `conversation.guia_costa_204` (Gemini,
  subentrada de Google Generative AI) con el manual como instrucciones y **sin control de
  dispositivos** (`llm_hass_api` vacío: no abre cerraduras ni toca la alarma). Pipeline de
  Assist "Guía Costa 204 (huéspedes)" (STT/TTS Home Assistant Cloud es-AR) y
  `script.guia_responder_en_parlantes` (pregunta → respuesta hablada en los parlantes).
  Acceso del huésped: botón **"Preguntale a la casa"** en el panel `huespedes-costa` (vista Casa),
  que abre Assist con ese pipeline y empieza a escuchar (usuario `inquilino`, app de HA).
  Con Google: `script.guia_de_la_casa` expuesto a Google Assistant (HA Cloud): "Ok Google,
  activá Guía de la casa" → resumen hablado en todos los parlantes. "Ok Google" no puede
  hacer preguntas libres a la guía (va al asistente de Google); solo frases armadas.
  Al cambiar `manual-uso.md`, actualizar también el prompt del agente. Última actualización:
  11/11/2026 tarde, ajustada a las 14:42 (cortina del estar no instalada, teclas sin uso) (toda la casa: entradas, lavadero, cocina, estar, galería, servicio, toilette,
  habitaciones, red; regla "sos la casa, no el anfitrión"). Probada: responde la parrilla y
  deriva Wi-Fi/alarma al anfitrión sin dar claves.
  Probada el 11/11/2026 (tras cargar crédito prepago en Google AI Studio): responde bien
  ubicación de teclas, se niega a dar claves/alarma y dice "no lo sé" ante lo que no está en
  el manual. Si vuelve el error 402, es falta de crédito en AI Studio (afecta también al
  pipeline "Google IA", el preferido de la casa).
- TTLock Puerta Lateral: pilas cambiadas (100 % al 11/11/2026). **Webhook registrado el 11/11**
  (callback URL de Nabu Casa en la app "Costa Esmeralda" de euopen.ttlock.com): los eventos llegan
  al instante (`sensor.puerta_lateral_last_operator` / `_last_trigger`). Avisa por Telegram
  quién abrió y cómo, en la misma automatización que la principal. Auto Lock activo.
- Tecla del acceso (pared de madera junto al pasillo exterior) = Sonoff dual
  `switch.sonoff_10013b00fb_1` → `light.exterior_semi_cubierto_lateral_placard` ("Pasillo Acceso
  Principal Exterior"); el canal 2 es el techo del semicubierto lateral. El 11/11 respondió de
  forma irregular: el primer toque no se registró, el segundo sí.
- Cuenta Tuya compartida con Lote 101: aquí están deshabilitados los equipos de la otra casa.
- Reparaciones abiertas en HA (11/2026): migración de `chat_id` de Telegram en varias
  automatizaciones (rompía en 2026.9) y configuración `http` en YAML pendiente de quitar
  (rompe en 2027.2).
- Tras actualizar a 2026.11.1: 126/130 integraciones cargadas; en `setup_retry` las mismas que
  ya estaban caídas (Shelly spots comedor, 2 Android TV remote, Foscam Frente_izquierda).
  Ninguna automatización usa `climate.turn_on`. Repairs nuevos: `ssl_profile_outdated` (http) y
  un aviso de marketplace (`removed`).
- **Panel "Cocina"** (`panel-cocina`, 480×480 para el NSPanel Pro 86 de la cocina): luces de
  cocina/comedor/galería/pileta, calefacción cocina-comedor, música del estar, "Preguntale a
  la casa" y "Apagar luces". El usuario `panel-cocina` se crea a mano (la API no permite
  crear usuarios).

## Notion (estado vivo)

- [🌊 Costa 204 — Base de conocimiento](https://app.notion.com/p/415825a110c381de8b6ac6b246dcc3e7)
- [Costa 204 · Aire York — receptor IR y extensión de cable](https://app.notion.com/p/404825a110c3810d9499dd32bb883997)
- [Estado conocido y diagnóstico — Home Assistant](https://app.notion.com/p/403825a110c3819988bce5eefcd1c6d2)
  → sección "Costa 204 — conocido".

## Mantenimiento

Registro de reparaciones (colector solar, etc.): [`mantenimiento.md`](mantenimiento.md).

## Manuales, glosario y fotos

- [`glosario.md`](glosario.md): nombre fijo de cada ambiente y equipo, dónde está y su foto.
  Usar esos nombres en todo (manuales, HA, guía con IA, mensajes).
- [`manual-interno.md`](manual-interno.md): propietarios. Tableros y térmicas, medidor de
  tensión, inversores y baterías, tablero solar, sensor de corte, termotanque, ablandador.
- **Shelly Dimmer 2: entradas en `dual_button`** (11/11/2026). Con `one_button` el dimmer
  ignora SW2 y la segunda tecla de cada luz no anda. Si aparece un Shelly nuevo o reseteado,
  revisar ese ajuste. Detalle en `relevamiento-teclas.md`.
- [`relevamiento-teclas.md`](relevamiento-teclas.md): cruce entre la planilla de diseño de la
  domótica (Google Sheets "EJEMPLO DOMOTICA COSTA 204") y lo verificado tecla por tecla.
- [`fotos/README.md`](fotos/README.md): índice de todas las fotos por lugar. Al sumar una foto,
  agregarla ahí.
- Cocina (verificado 11/11 en el registro): spots de la mesada y del pasillo son la misma luz
  `light.luz_spots_cocina`. Desde el arreglo `dual_button`, todas las segundas teclas de los
  Shelly andan directo. Siguen sin función (pendientes de electricista, ver
  `relevamiento-teclas.md`): vajillero derecha, galería jarrones arriba (re-probada 14:34, no
  genera evento), pasillo de servicio medio, hall de entrada derecha abajo; la placa del medio
  hall–estar llega a la SW2 del Shelly de la isla (sin cambiar a propósito).

### Manual de uso

**Guía del huésped en Notion (principal desde el 11/11/2026)**: [Costa 204 · Guía del huésped](https://app.notion.com/p/415825a110c381abb4bde90f3a6f3990), publicada en https://catnip-nerine-9af.notion.site/Costa-204-Gu-a-del-hu-sped-415825a110c381abb4bde90f3a6f3990 (fotos de teclas por ambiente, capturas de la app y "Preguntale a la casa"; sin claves ni link de Home Assistant). El PDF impreso de 3 páginas que va con los llaveros tiene dos QR: app de huéspedes (`/huespedes-costa/casa`) y esta guía. Al cambiar teclas o reglas, actualizar también esta página.

**Guía para huéspedes principal (español, inglés e imprimible de 3 páginas)**: https://claude.ai/artifact/PVbwRKaX5EUgoZdDTJV8hx (lienzo de diseño, armado en otra sesión). Complemento con fotos de las teclas: [`guia-huesped.html`](guia-huesped.html), publicada en https://claude.ai/artifact/Lwtm4mZLvVhNVKVYvFRPFy (privada; se comparte desde el menú Compartir). Secciones según la plantilla "Our home manual template" de HomeExchange. Al cambiar teclas o reglas, actualizar el manual, esta página y el prompt de la guía con IA. Horarios, reglas, basura, llaves, pileta y guardia: en `manual-uso.md` ("Reglas, salida y condiciones") y en el prompt de la guía con IA (actualizado 11/11/2026 tarde). Varias sesiones trabajan en paralelo: coordinar por este repo (subir y traer cambios) y no por archivos locales.

**Sábanas y toallas (18/12/2026):** no se proveen. Corregido en la guía Notion, `guia-huesped.html`, `manual-uso.md`, el lienzo principal (ES, EN e imprimible) y el prompt de la guía con IA ("Guía Costa 204"). En Airbnb lo cambian los anfitriones (servicios "Esenciales" / "Ropa de cama").

Borrador del manual para huéspedes: [`manual-uso.md`](manual-uso.md), con fotos en `fotos/`
(siempre sin metadatos EXIF/GPS, máx. 1600 px). Espejo en Notion: [📖 Manual de uso](https://app.notion.com/p/415825a110c3817a9abdcc4e998142be).

## Configuración versionada

Los archivos de configuración de esta casa que se versionen van en `casas/costa204/`
(nunca `secrets.yaml` ni credenciales).

## Prueba de nivel de la pileta (noviembre 2026)

- 11/11 → 27/11, con el llenado automático apagado: la pileta bajó de 30 a 21 cm (medido desde el piso
  de la playa) y el balde de referencia de 20 a 10 cm. Bajaron lo mismo: por debajo de 30 cm no hay
  pérdida, solo evaporación (~6 mm/día, ~160 L/día, agua a ~32 °C). La pérdida que se veía antes
  estaría más arriba (borde o sistema de desborde: canal, cámara de compensación y caños).
- 27/11, a pedido de Matías (pileta): desborde cerrado y **filtrado apagado hasta nuevo aviso** para
  ver dónde se frena el descenso. Apagadas: `automation.filtrado_periodico`,
  `automation.automatizacion_bomba_de_pileta`, `automation.pileta_filtrado_diario_minimo`,
  `automation.encendido_ionizador`, `automation.colector_solar_encendido` y
  `automation.colector_solar_pausa_mientras_no_hay_nadie` (la que lo reactiva por calendario); bomba e
  ionizador en off. Para volver: prender esas automatizaciones. Antes del 17/12 (precalentamiento
  para el 20/12) hay que reactivar el colector.

## Cortes de luz (30/11/2026)

- Sensor de luz de la Cooperativa: `binary_sensor.shelly_escenas_input_0` (off = sin luz).
- `automation.cortes_de_luz_avisar_y_registrar`: Telegram al cortarse, cada hora mientras dura y al
  volver; registra en `counter.cortes_de_luz_cantidad`, `input_number.cortes_de_luz_minutos_acumulados`,
  `input_number.ultimo_corte_de_luz_duracion`, `input_datetime.ultimo_corte_de_luz_inicio` e
  `input_boolean.corte_de_luz_en_curso`. Si HA arranca en medio de un corte, lo toma como inicio.
- El 28/11 HA se reinició al cortarse la luz (el ahorro corrió 1 min tarde, al arrancar): revisar que
  el equipo de HA y el Nest Wifi estén en tomas respaldados por las baterías.
- `automation.corte_de_energia_guardar_y_apagar_estados` ahora apaga los 9 termostatos (antes 3).
  Cargados a mano los cortes previos: 25/11 02:10–03:55 y 28/11 16:07–18:35 (253 min en total).

## Alarma y modo Presente (01/12/2026)

- Alarmo (`alarm_control_panel.alarmo`) quedó armada en ausente desde el 28/11 (al volver HA después
  del corte) y el 30/11 la automatización de ventiladores apagó el de la habitación principal con la
  casa en Presente.
- `automation.ventiladores_apagar_con_la_casa_en_modo_ausente`: con la casa en Presente o Inquilino
  nunca apaga, aunque la alarma esté armada.
- `automation.alarma_desactivar_al_pasar_a_presente`: al pasar a Presente (o si HA arranca en
  Presente) desarma Alarmo y avisa por Telegram.

### Nivel de corte (01/12/2026)

- Con el filtro y el desborde cerrados (27/11 al 01/12) la pileta bajó hasta quedar **al ras del borde
  inferior de la luz de la playa** (el agua toca la parte de abajo del aro de la luz). Fotos:
  `fotos/pileta-nivel-corte-luz-playa-2026-12-01.jpg` y `fotos/pileta-nivel-corte-esquina-2026-12-01.jpg`.
- Lectura: la pérdida (además de la evaporación) está a la altura de la luz de la playa: su nicho, el
  pasacable o el caño de la luz. Matías ya la había señalado como sospechosa. Por debajo de ese nivel
  solo baja por evaporación (~6 mm/día).
- Pendiente: revisar el nicho y el caño de la luz de la playa (sellado del pasacable). Hasta repararla,
  cada vez que el agua esté por arriba de la luz va a perder por ahí.
- 01/12: se reactivaron filtrado, colector solar y llenado automático para la llegada de inquilinos.
  La electroválvula de llenado (`switch.sonoff_1001d8d053_1`, tablero de riego y llenado) estaba sin
  conexión desde el 29/11 y el flotante Tuya (`switch.nivel_skimmer_switch_1`) desde el corte del 28/11.

## Vigilante de equipos desconectados (01/12/2026)

- `automation.vigilante_equipos_de_pileta_riego_y_agua_desconectados`: Telegram si filtro, ionizador,
  bomba sumergible, válvula de llenado, flotante Tuya, circuitos de riego, sensor de temperatura de la
  pileta, sensor de luz o termotanques quedan sin conexión más de 10 min; aviso al volver y resumen a
  las 9:00 de los que siguen caídos. Lote 101 tiene su equivalente (más batería de la Yale < 15 %).
- Ojo: "Riego" (`switch.sonoff_100187166b_*`) y "Tablero Riego Llenado Pileta"
  (`switch.sonoff_1001d8d053_*`) son equipos distintos. El 01/12 el riego andaba y el que estaba
  caído era solo el de llenado (desde el 29/11).

## Red Zigbee (ZHA), relevada el 01/12/2026

- Coordinador Sonoff Zigbee 3.0 Dongle Plus (EZSP, EmberZNet 6.10.3, viejo), **canal 25**: el más limpio
  según el escaneo de energía (4 %). No choca con el Nest Wifi: no cambiarlo.
- Routers: NSPanel Pro de la cocina (bueno), SONOFF 01MINIZB en un cargador USB de la mesa de luz de la
  suite (desde el 11/11; en HA figura en hall planta baja por error), ZB-SW01 del lavadero (enlace débil) y
  ZB-SW01 del pasillo de dormitorios (**casi aislado**, LQI 24).
- TH01 de la suite: caído desde el 09/02/2026 y roto; **eliminado de ZHA el 01/12/2026** (ya no está en el
  vigilante ni en el sensor con respaldo). Otros caídos (sin re-emparejar todavía):
  MS01 del acceso peatonal y de la galería con la pila agotada (2025); MS01 del
  semicubierto lateral desde el 28/02/2026; botón WB01 y un DS01 sin nombre, de 2024-2025.
- Recomendado: un router enchufado bueno en el hall de dormitorios (S60ZBTPF / S26R2ZB, o ZBMINI-R2 con
  neutro), alargue USB para el coordinador y, más adelante, actualizar el firmware a EmberZNet 7.4.x
  (con backup de ZHA). Tiempos de espera de ZHA por defecto (2 h a red, 6 h a batería): bien así.
- `automation.vigilante_sensores_zigbee`: Telegram si un sensor de temperatura de los baños, el H&T de la
  suite, el SNZB-02D del estar o el sensor de luz quedan caídos más de 3 h, si un ZB-SW01 se cae más de
  30 min, si una batería Zigbee baja de 15 %, y resumen a las 9:01.

## Reparaciones de HA (01/12/2026)

- Telegram: `target` → `chat_id` en 12 automatizaciones (las 3 con reparación y 9 más). Falta
  `automation.tg_cmd_consumo` y la reparación `migrate_chat_ids_in_target_call_service_send_message`,
  que viene de una llamada externa (probablemente un flujo de Node-RED): cambiar `target` por `chat_id` ahí.
- `media_player.tv_chromecast` y `camera.camara_entrada`: el área pasó de la entidad al dispositivo.
- Pendiente a mano, con un reinicio: borrar el bloque `http:` de `configuration.yaml` (ya migrado a la UI),
  pasar el perfil TLS a "Intermediate v6" y desinstalar del Marketplace `openrgb-ha` (archivado, sin uso).

## Modos y bienvenida (01/12/2026)

- `input_select.modo_casa` tenía `initial: Presente`, así que cada reinicio de HA pisaba el modo; se quitó
  y ahora restaura el último valor (importante con inquilinos).
- 22/12/2026: quedaba el mismo problema por otro lado. `input_text.modo_casa_persistente` (lo usa
  `automation.modo_casa_restaurar_tras_reinicio`) tenía `initial: Ausente`: en el reinicio del 21/12 07:57
  volvió a Ausente y la automatización pasó la casa de Inquilino a Ausente con huéspedes adentro
  (`automation.ventiladores_apagar_con_la_casa_en_modo_ausente` les apagó los ventiladores cada 15 min y
  se apagó el termotanque HP). Se quitó el `initial`. Ningún auxiliar de modo debe tener `initial`.
- `automation.startup_restaurar_modo_climatizacion_invierno` forzaba Invierno en cada reinicio; ahora
  solo lo hace de abril a octubre.
- `script.bienvenida_inquilino`: si `input_text.inquilino_nombre` es el nombre de la reserva
  ("Airbnb <código>", porque el iCal de Airbnb no trae el nombre del huésped), saluda sin nombre.
- Códigos de las puertas: la principal (Tuya, `pyscript.cerradura_crear_clave_personalizada`) acepta
  **exactamente 7 dígitos** (probado el 01/12/2026: "la clave tiene que tener exactamente 7 dígitos").
  Por eso el "código de la puerta sugerido" de Airbnb (4 dígitos) no sirve: se usa el que genera
  `script.huesped_generar_acceso` y se manda por el chat de Airbnb.
- Claves fijas (02/12/2026, el número no se guarda acá): Roxana (inmobiliaria), clave propia de 7 dígitos
  en las dos puertas hasta el 31/12/2030. Huella n.º 30 de la puerta principal = Estefi (propietaria).
  `pyscript.cerradura_ultimas_aperturas` devuelve las últimas aperturas con el nombre de cada persona.
- Bienvenida e inmobiliaria (02/12/2026): `/config/pyscript/tuya_lock_claves.py` agrega
  `pyscript.cerradura_claves_vigentes` (nombre, número `sn` y vigencia de las claves en línea; no devuelve
  las claves) y `pyscript.cerradura_nombre_de_clave` (de quién es el número que informa
  `event.puerta_principal_unlock_user_temporary` en `value`). La automatización de bienvenida lo usa: si
  abre la clave de Roxana/inmobiliaria con la bienvenida pendiente, suena `script.bienvenida_aviso_inmobiliaria`
  (le explica a Roxana qué van a escuchar los huéspedes) y la bienvenida sigue pendiente para la primera
  apertura con la clave del huésped. Roxana ya tenía una clave desde el 05/11 (sn 908, "Roxana Inmobiliaria").
- Ojo: las claves en línea recién creadas figuran en Tuya con `phase` 1 y la de Roxana del 05/11 (que anduvo)
  con `phase` 2; falta confirmar si 1 = "pendiente de enviar a la cerradura". Probar cada clave nueva.
- Prueba de la clave del huésped (02/12/2026): la primera apertura con la clave del huésped dentro de los
  15 min de haber entrado Roxana (`input_datetime.ultima_apertura_inmobiliaria`) cuenta como prueba: avisa por
  parlante y Telegram, marca `input_boolean.bienvenida_prueba_de_clave_hecha` y la bienvenida sigue pendiente.
  Una sola prueba por código generado (se resetea al generar el acceso).
- 02/12/2026 15:10: llegada de Vadym. Entraron con una **clave dinámica** (app Tuya) y aperturas remotas desde la
  app; la clave en línea de 7 dígitos del huésped no se usó. Las claves en línea creadas el 01-02/12 siguen en
  `phase` 1 aunque la cerradura despertó varias veces: sospecha fuerte de que no llegan a la cerradura. Respaldo
  confiable: `pyscript.cerradura_crear_clave_temporal` (clave **offline** de 10 dígitos, no necesita
  sincronizar). Pila de la cerradura: 80 % el 01/12 → 40 % el 02/12.
- Corrección 02/12/2026 20:02: la clave de Vadym (sn 907, en `phase` 1) **abrió**. Así que `phase` 1 no impide que
  la clave funcione: las claves en línea de 7 dígitos andan. Roxana entró a las 19:50 (aviso hablado) y a las 20:02
  se abrió con la clave del huésped: contó como prueba y la bienvenida quedó pendiente.
- Luces exteriores: `automation.encender_luces_18_hs` (al ponerse el sol, `script.luces_exteriores_encender`:
  perimetral fondo, perímetro frente, patio interno, estacas) y `automation.apagar_luces_exteriores_puesta_del_sol`
  (4 h antes del amanecer, ~01:20–01:40 en verano). Luz de la pileta: 20:00 a 02:00.
- `automation.inquilinos_control_de_luces_termotanques_y_pileta` (02/12/2026): con modo Inquilino, a las 21:00 y
  08:00 revisa luces exteriores, termotanques y nivel de la pileta; corrige lo que puede y avisa por Telegram solo si
  algo estaba mal.
- Limitador 03/12/2026 07:20: red en 6,7 kW (umbral 5,5 kW) = los dos termotanques recalentando después de las
  duchas (~4 kW) + bomba sumergible del riego de las 7:00 (~1,8 kW) + ~0,9 kW de cocina. Cortó la bomba a mitad del
  riego. `automation.riego_diario_y_humidad_relativa`: a las **05:00 con modo Inquilino** y a las **07:00 sin inquilinos** (09/12).
- `automation.temporal_riego_semillas_germinacion` (riego corto a las 9, 12, 15 y 18) no corre con modo Inquilino
  (03/12/2026). Con inquilinos solo queda el riego de las 05:00; sin inquilinos vuelven solos los riegos de día y el de las 07:00.

## Canaleta cerrada, filtrado solo de fondo (03/12/2026, pedido de Matías)

- Matías pidió **no usar el llenado**: el agua que rebalsa mancha la piedra Bali con verdín y no sale ni con ácido.
  Pasa dos veces por semana; la canaleta (skimmer perimetral) quedó cerrada y el filtro chupa **solo de fondo**.
- `input_boolean.pileta_canaleta_cerrada_filtra_solo_de_fondo` = on. Con eso: `automation.colector_solar_encendido`
  no mira el canal, `automation.pileta_proteger_filtro_sin_agua_en_skimmer` no corta el filtro, y el control de
  inquilinos no avisa por nivel bajo.
- Apagadas: `automation.pileta_llenado_por_camara_sensor_tuya`, `automation.aviso_skimmer_bajo` y
  `automation.pileta_prueba_de_nivel_diaria_09_00`. Para volver: apagar el booleano y prender esas tres.

- **Llenado de madrugada (20/12/2026):** Matías no recomienda llenar todo el tiempo (rebalse = verdín en la Bali),
  pero sí de madrugada. `automation.pileta_llenado_de_madrugada_04_00` corre `script.pileta_llenar_minutos` a las
  04:00 según la última lectura de la cámara del fondo (`sensor.pileta_canal_skimmer`, mide de día y de noche
  conserva el último valor): `casi_lleno` = no llena; `con_agua` o `indeterminado` =
  `input_number.pileta_minutos_de_llenado_de_madrugada` minutos (arranca en 5; en 0 no llena); `seco` = el doble
  (máx. 25). Solo con luz de red, sin minutos extra (el flotante Tuya está desconectado), y avisa por Telegram
  siempre, también cuando no llena. Referencias: evaporación ~6 mm/día; el 27/10 tardó ~18 min de "muy baja" a
  normal. Ajustar los minutos según cómo la vean Matías o la inmobiliaria.
  `automation.pileta_aviso_si_sigue_seca_despues_del_llenado_de_madrugada` controla el resultado: si la primera
  medición de la cámara entre 06:00 y 13:00 da `seco` el día que llenó de madrugada, avisa por Telegram (una vez
  por día).

## Termotanque del lavadero sin calentar (06/12/2026)

- Del 30/11 13:09 al 06/12 el enchufe Tuya (`switch.termotanque_lavadero1_socket_1`) estuvo prendido pero el
  consumo fue 0 W (`sensor.termotanque_lavadero1_power`; 0,08 kWh en diciembre). Los inquilinos se quedaron sin
  agua caliente. Sospechas: contactor que no cierra, termostato de seguridad saltado (botón de rearme) o resistencia.
- El termotanque de la suite no tiene medición propia: `input_number.kwh_hoy_termotanque_hp` es una **estimación**
  (tiempo prendido × 1735 W), no prueba que caliente.
- `automation.termotanque_lavadero_aviso_si_esta_prendido_y_no_calienta`: a las 14:00 y 21:00, si está prendido hace
  más de 12 h y consumió menos de 0,1 kWh en el día, avisa por Telegram.

- **Sin control desde el 20/12/2026 (hasta nuevo aviso):** la inmobiliaria sacó el controlador (enchufe Tuya) y
  el termotanque quedó **conectado directo, siempre prendido**: calienta, pero HA no lo mide ni lo puede apagar
  (ni el modo Ausente, ni el limitador de potencia, ni el modo corte). Para apagarlo hay que bajar la térmica
  "Termotanque y tomas del lavadero". En HA se deshabilitó el equipo "Termotanque Lavadero" (Tuya, desaparecen
  `switch.termotanque_lavadero1_socket_1` y sus sensores), se apagó el aviso de "prendido y no calienta" y se lo
  sacó del vigilante de equipos desconectados. Para volver: reponer el enchufe, habilitar el equipo, prender el
  aviso y sumarlo de nuevo al vigilante (disparadores y `vigilados`).

## Panel de energía (10/12/2026)

- Hasta el 10/12 el panel solo tenía el AC Estar. Ahora tiene **22 equipos** en *Consumo
  individual*.
- Los Sonoff DUALR3 de Costa (SonoffLAN) informan potencia pero **no energía acumulada**, así
  que a cada canal relevante se le creó un helper *Integración* (Riemann, método izquierda, kWh,
  intervalo máx. 5 min), con nombre "<Canal> N Energía": calefacción comedor/estar, habitación
  galería y cocina; reflectores exterior; patio y perímetro; semicubierto lateral; lavadero y
  perímetro; luz galería y habitación de servicio; tablero riego/llenado pileta. Empiezan en
  cero el 10/12.
- Además: termotanque lavadero (Tuya, total), filtro pileta, bomba riego, extractor toilette
  (Shelly 1PM) y luz centro habitación principal (Shelly Dimmer 2).
- No agregados: `acumlado_*`, los `termotanque_lavadero1_*` duplicados y los diarios/mensuales.
- Red (corregido el 10/12): consumo `sensor.energia_total_consumida_powermeter` (kWh) y
  devolución `sensor.energia_exportada_total_red` (Wh, del mismo medidor). Antes la devolución
  era `sensor.energia_total_generada_sma` (generación solar total), lo que hacía que el panel
  mostrara menos consumo de red del real. Solar: `sensor.sn_3017553941_pv_gen_meter`.

## Asistente de voz Claude y "Hablale a la casa" (16/12/2026)

- Integración Anthropic con un solo subentry de conversación (`conversation.claude_conversation`)
  y uno de AI task. Prompt en rioplatense, específico de Costa 204: respuestas cortas, preguntar
  si hay ambigüedad, y **no abrir ni destrabar puertas, cerraduras, portón ni alarma sin pedido
  explícito**. API de HA: `assist` (solo ve las entidades expuestas a Assist de esta casa).
- Pipeline **"Claude"** (preferido desde 16/12): STT y TTS de Home Assistant Cloud en es-AR
  (voz ElenaNeural). Quedan como alternativas "Google IA" (Gemini) y la pipeline
  "Guía Costa 204 (huéspedes)", que no se toca.
- Prueba 16/12: "¿Qué aires hay en la casa y cuáles están prendidos?" → Claude listó los 9
  termostatos con temperatura actual y objetivo; Gemini respondió bien pero sin detalle.
- Tablero `costa-204` → Inicio, sección Casa: tarjeta `shortcut` "Hablale a la casa"
  (toque = Assist escuchando con la pipeline preferida; mantener = Assist para escribir).
  Cada HA controla solo su casa: desde acá no se maneja Lote 101.
