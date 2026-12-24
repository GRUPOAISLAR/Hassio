# Lote 101 — guía para agentes

Solo Lote 101. Lo común (repo, domotica-hub, integración `hpa4911`, reglas) está en el
[`AGENTS.md` de la raíz](../../AGENTS.md). Nada de este archivo aplica a Costa 204.

## Identidad

| | |
|---|---|
| Id en domotica-hub | `lote101` (servidores `ha-lote101`, `hacfg-lote101`) |
| Ubicación en HA | Adrogué |
| Home Assistant | 2026.11.1 sobre Raspberry Pi 4 (relevado 11/11/2026) |
| Escala | ~2400 entidades, ~196 automatizaciones, ~47 scripts, 18 áreas |
| Áreas | estar, comedor, cocina, SUM, galería, habitación principal (suite), chicas, Tomás, baño chicos, hall planta alta/baja, hall exterior, lavadero, subsuelo, exterior, Edesur, calefacción |

## Subsistemas

- **Aires BGH** con la integración propia `hpa4911` (este repo): Habitación Principal, Galería,
  SUM, Chicas, Tomás, Pasillo PA y el Termostato BGH (kit HPA-4412) de la habitación principal.
  Firmwares 1.0.0.8 a 1.0.0.17. El kit de Galería informa mal el modo (vuelve solo a *calor*
  ~57 s después de apagarlo) y no manda vibración: usa *Ignorar el modo que informa el kit*.
  El 01/11/2026 un corte de red cambió las IP de todos los kits; desde entonces se siguen por MAC.
- **Aire Estar**: SmartIR sobre Broadlink "IR Estar" (`climate.aire_estar`), con confirmación
  de la orden por consumo.
- **Z-Wave (Z-Wave JS)**: sensores Fibaro FGMS-001 (movimiento/temperatura/luz), KeyFob
  FGKF-601, controlador RGBW (cortinas estar/comedor), módulo de toldo (Sunscreen Estar
  Frente), Smart Implant como contactor del termostato Nest.
- **Zigbee**: ZHA/ConBee (hay complemento deCONZ instalado).
- **Tuya / LocalTuya**, Shelly, Sonoff: luces, teclas de escena, persianas.
- **Calefacción por losa** con caldera: válvulas por zona y contactor que se enciende si
  cualquier zona pide calor. Los termostatos usan `sensor.temperatura_*_combinada`: si el
  Fibaro no se ve hace más de 6 h, toman la temperatura del aire BGH.
- **Consumo**: powermeter por fase (R/S/T), detector de anomalías v5 por fase, runtime y kWh
  por equipo. Ojo: las pinzas están en la salida del C40 de Planta Baja (mide 45–61 % del total).
- **Cortes de luz (Edesur)**: sensor Wi-Fi de corte (Sonoff a pila), contador de cortes,
  "Restaurar estado previo tras recuperar energía". La bomba sumergible **no** se reactiva tras
  un corte (verificado en un corte real el 07/11/2026).
- **Pileta y riego**: placa con PCF8574 (riego y filtrado), llenado de pileta y tanque, riego
  semanal por días.
  Cupo diario de filtrado (12/11/2026): `automation.pileta_calentamiento_solar_filtrado` no arranca
  turnos de 15 min ni sigue filtrando al cortar el solar si la bomba ya anduvo
  `input_number.pileta_horas_de_filtrado_por_dia` (6 h) en el día (`sensor.filtro_pileta_horas_hoy`,
  history_stats desde las 0 h, cuenta solar + filtrado). El calentamiento solar no tiene cupo.
- **Cocina con recetas**: termostatos y timers para queso (Gruyere, Cremón) y yogur.
- **Cámaras**: Foscam y ONVIF, más visión con LLM (personas y autos).
- **Otros**: alarma "Alarma Lote 101", portón de garaje, Sonos y Chromecast, Nest, Grocy,
  lista de compras con pyscript (`lc_*`), bot de Telegram.

## Ruido conocido (no reportar como novedad)

- 350+ entidades `unavailable` son habituales. Importa solo un config entry entero en
  `setup_retry` (pasó con ZHA/ConBee en agosto de 2026).
- Errores de LocalTuya en `discovery.py` (decode / block length).
- Cámaras en `setup_retry` conocidas: Foscam Garage, Lateral, Bodega_Subsuelo, Caja_Fuerte;
  ONVIF Pileta, Bodega Subsuelo, Lateral; linkplay Subsuelo.
- Temperatura estable durante horas **no** es sensor congelado: para saber si un nodo Z-Wave
  está vivo, usar su `_last_seen`.

## Recetas de reparación

- **Sensor Z-Wave a pila sin verse >2 días**: cambiar pila (FGMS-001 → CR123A, KeyFob
  FGKF-601 → CR2450) y despertar con triple click en el botón B. Si no vuelve, acercarlo al
  controlador y repetir. Si tampoco, Z-Wave JS UI → Failed Nodes → **REPLACE (nunca REMOVE)**
  y reponer los parámetros.
- **Nodo Z-Wave a red en `dead`**: verificar alimentación → ping/heal y re-entrevista → si
  sigue, REPLACE.
- **Cortina Comedor (nodo 17, Fibaro Roller Shutter) en `dead`**: no tiene tecla de pared, solo
  se maneja por escenas/HA. El 12/12/2026 se cayó (dead desde el 10/12) y volvió cortando la
  térmica ~30 s; en el mismo corte revivió el Sunscreen Estar Frente (nodo 24, dead desde el
  26/10). Ese corte también deja a HA de Lote 101 inaccesible unos 10 min.
  Esa térmica también apaga la placa de riego (Tasmota): al volver la luz arrancó sin las sondas
  DS18B20 (temperatura pileta y colector solar), desaparecieron de HA y Google Home las quitó.
  Se arregla reiniciando la placa: `mqtt.publish` a `cmnd/tasmota_026BD0/Restart` con `1`.
- Luces del comedor (12/12/2026): `light.spos_cocina_comedor_light_2` = Spot Comedor (dispositivo
  ZHA "Spot Comedor", área Comedor); `_light` = Spot Cocina; `light.spot_galeria` pasó a Galería.
- **Fibaro que no acepta parámetros**: re-entrevista y despertarlo.
- Parámetros de reporte de temperatura Fibaro (desde 21/10/2026): 60=3, 62=600, 64=3600.

## Pendientes estructurales

- Mover las pinzas del powermeter a la entrada general.
- Pasar a `secrets.yaml` la credencial de una cámara Foscam que está en `configuration.yaml`.
- Identificar la otra instancia que usa el bot de Telegram (error "Conflict: terminated by
  other getUpdates request").
- El sensor de Galería (nodo 23) no llega a la red desde la galería: necesita repetidor Z-Wave.

## Notion (estado vivo)

- [🌳 Lote 101 — Base de conocimiento](https://app.notion.com/p/415825a110c3812bb7a0cd6303b8560d)
- [Estado conocido y diagnóstico — Home Assistant](https://app.notion.com/p/403825a110c3819988bce5eefcd1c6d2)
  → secciones "Lote 101 — …" (seguimiento diario de nodos, cortes y pendientes).

## Configuración versionada

Los archivos de configuración de esta casa que se versionen van en `casas/lote101/`
(nunca `secrets.yaml` ni credenciales).

## Aire de la galería (17/11/2026)

- El kit de la galería (`climate.aire_galeria`) no informa el estado real: HA solo sabe lo que él mismo
  mandó. Mandarle "apagar" a ese aire **apagado lo prende**: el 15 y 16/11, "A dormir" lo prendió y
  quedó en frío a 30 °C dos días.
- Con frío a 30 °C el compresor no arranca y el aire consume ~30 W (solo ventilador): la fase S no
  sirve para confirmar si se prendió.
- `script.aire_galeria_apagar_por_consumo` ahora **no manda nada si HA lo tiene apagado**. Si alguien
  lo prende o apaga con el control remoto, hay que igualar HA con `hpa4911.set_assumed_hvac_mode`
  (no manda nada al aire).


## Riego extra del frente en días de calor (30/11/2026)

- Con varios días de calor el césped del frente (vereda) se seca; el fondo no (queda húmedo).
- `automation.riego_frente_extra_en_dias_de_calor`: a las 13:30 y 19:00, si la máxima pronosticada de
  hoy (`weather.forecast_casa`) llega a `input_number.riego_frente_extra_umbral_calor` (29 °C), corre
  `script.riego_frente_corto` (solo frente, `input_number.riego_frente_extra_minutos` = 6 min).
  Respeta "saltar riego hoy", bloqueo y previsión de lluvia, corte de luz y riego en curso.
- El riego semanal (`schedule.riego_semanal` → `script.riego_frente_y_fondo_periodico`) sigue igual.
- Lluvia en 24 h (corregido el 22/12/2026, en `configuration.yaml`): `sensor.openweathermap_rain` es
  **intensidad en mm/h**, no mm. Antes `sensor.lluvia_acumulada_24h` sumaba las muestras cada ~10 min y
  sobrestimaba ~6 veces (marcó 333 mm con un evento que OWM estimaba en ~40 mm). Ahora:
  `sensor.lluvia_acumulada_owm` (plataforma `integration`, Riemann `left`, `max_sub_interval` 10 min)
  integra la intensidad → mm acumulados, y `sensor.lluvia_acumulada_24h` (statistics `change`, 24 h)
  da los mm reales de las últimas 24 h. Mismo entity_id, así que bloqueo, "Listo para regar" y las
  automatizaciones no cambiaron. OWM es un modelo, no un pluviómetro. Copia del archivo previo:
  `configuration.yaml.bak.20261222_lluvia`.
- Umbral de lluvia por estación: `input_number.umbral_lluvia_verano_mm` (12 mm) y
  `input_number.umbral_lluvia_invierno_mm` (5 mm). `automation.riego_umbral_de_lluvia_segun_modo_hogar`
  copia el que corresponde a `input_number.umbral_lluvia_mm` (el que usan los templates): ❄️ Invierno →
  invierno; 🌞 Verano y ✈️ Vacaciones → verano. Corre al cambiar el modo, al tocar un umbral y al iniciar
  HA. `umbral_lluvia_mm` ya no tiene `initial` (lo volvía a 12 en cada reinicio). Para ajustar, tocar el
  de la estación, no `umbral_lluvia_mm`.
- Editar YAML de Lote 101 desde un agente: el File editor no acepta el archivo entero en una llamada
  (~29 KB); funcionó aplicar los cambios con un script corto por la terminal (app Advanced SSH & Web
  Terminal, websocket `tty`), con copia `.bak` y `ha core check` antes. El check informa un error viejo
  y ajeno (`allowlist_external_dirs` → `/media/capturas_foscam`).
- `automation.modo_hogar_aplicar_cambio` (22/12/2026): solo prende `filtrado_de_pileta_..._3` y el riego
  programado; se quitaron referencias a automatizaciones del colector que ya no existen. El colector y el
  filtrado los maneja `automation.pileta_calentamiento_solar_filtrado`, independiente del modo.

## Vigilante de equipos desconectados (01/12/2026)

- `automation.vigilante_equipos_de_pileta_riego_y_agua_desconectados`: Telegram si filtro, válvulas de
  riego y llenado, bomba sumergible, bomba de calor, bypass del colector, sensores de temperatura de la
  placa, cargador del auto, sensor Edesur o la cerradura Yale quedan sin conexión más de 10 min; aviso
  al volver, resumen a las 9:00 y aviso si la batería de la Yale baja del 15 %.

## Tecla touch de la galería (SONOFF TX Ultimate T5-4C-120), 04/12/2026

- Dispositivo "Tecla touch galería" (`switch.sonoff_100217dedf_1..4`, aro LED `light.sonoff_100217dedf`, acción
  `sensor.sonoff_100217dedf_action`), pasado al área Galería (antes figuraba en Estar). Escenas en eWeLink; en HA solo
  la tecla 3 ↔ reflector derecho.
- Se desconecta muy seguido (más de 10 veces por noche): Wi-Fi débil en la galería. Además registra "touch" cada ~90 s
  de madrugada sin que nadie toque.
- El aro LED solo admite encendido/apagado y efectos (Night Light, Party, Leisure, Color, Childhood, Wiper, Fairy,
  Starburst, DIY 1, DIY 2): no acepta un color arbitrario desde HA. `automation.tecla_galeria_aro_de_luz_indicador`:
  portón abierto → DIY 2 (ámbar, a configurar en eWeLink), alarma armada → DIY 1 (rojo), noche hasta la 1:00 →
  Night Light, si no apagado.
- Opción completa: firmware ESPHome (proyecto TX Ultimate Easy) para toque/doble/largo/deslizar y LED por tecla en HA,
  local. Hace falta adaptador USB-TTL de 3,3 V y abrir la tecla.
- Para grabar ESPHome en la TX Ultimate (relevado 04/12/2026): en la placa hay una fila de agujeros 3V3/TX/RX/GND
  y un pad BOOT (GPIO0) que va a GND al arrancar. Se alimenta desde el adaptador, sin 220 V. No hace falta clip:
  se inserta una tira de 4 pines macho y se hace presión de costado, o se suelda. Adaptador USB-TTL **solo de
  3,3 V** que entregue al menos 500 mA (el proyecto lo exige). El paso de 2,54 mm no figura en las fuentes: se
  deduce de que se usa una tira de pines estándar. Fuentes: README de edwardtfn/TX-Ultimate-Easy, blakadder
  (sonoff_T5-1C-86), foro de HA (el 120 usa los mismos agujeros).
- 04/12/2026: pyscript pasó a 3.0.0 (cambios que pueden romper: los servicios fallan con parámetros no declarados;
  docstrings como YAML tipado; imports). Tras el reinicio (HAOS 18.5) solo falló `fondo_silencio.py`:
  `@time_trigger("period(0:01)")` ya no se acepta → `period(now, 1min)`. Las herramientas de archivos de pyscript
  usan `path`, `old_text`, `new_text`, `pattern`, `content` (con otro nombre la llamada falla).
- Riego del frente (09/12/2026): el frente se secaba con riego programado solo lunes y jueves (el lunes 7 se
  suspendió por 15,8 mm de lluvia; último riego completo 03/12). `automation.riego_frente_extra_en_dias_de_calor`
  ahora también riega el frente a las 7:30 los días sin riego programado (`input_boolean.riego_<día>` en off), y el
  umbral de calor bajó a 27 °C. La mancha seca está a la derecha, cerca del cordón: revisar ese aspersor.
- La "Placa Riego y Filtrado Pileta" (ESP32) se reinicia casi cada hora (motivo "Blocked Loop"): puede cortar riegos
  a mitad. Pendiente revisar firmware/alimentación.
- Placa del riego y la pileta = **Tasmota 10.0.0.3 en una KC868-A8 (ESP32)**, por MQTT. Se desconecta de MQTT cada
  ~5 min (`sensor.placa_riego_y_filtrado_pileta_mqtt_connect_count` sube; Wi-Fi estable). El 09/12 perdió la orden de
  apagado y la válvula del frente quedó abierta 2 h. `automation.riego_cerrar_valvulas_que_quedaron_abiertas`: cada
  5 min apaga válvulas de riego y bomba sumergible si no hay riego ni llenado en curso, y avisa.
- Log de Mosquitto del 09/12 (17:40–19:40): **no hay dos equipos con el mismo client ID**. El cliente `DVES_026BD0` es
  la placa sola (puertos de origen consecutivos), pero aparece desde **tres IP distintas** (.166, .104, .181) y corta
  ella misma la conexión cada 4–5 min ("closed by client"), a veces "exceeded timeout". Último reinicio con motivo
  *Blocked Loop*. Hipótesis: la KC868-A8 tiene Ethernet además de Wi-Fi y Tasmota alterna entre interfaces y/o se
  cambia de nodo Deco. Pasos: `Status 5` en la consola; si no hay cable, `Ethernet 0`; si hay cable, `Wifi 0`;
  reservar IP en el Deco; `SetOption56 1` y `SetOption57 1` si queda en Wi-Fi; actualizar Tasmota. Las conexiones de
  127.0.0.1 cada 30 s son el chequeo de salud del add-on (normal).
- 09/12/2026 19:44: la placa **no tiene cable de red**. Se le mandó por MQTT
  `cmnd/tasmota_026BD0/Backlog SetOption56 1; SetOption57 1; Ethernet 0` (tópico por defecto de Tasmota), con todo
  apagado. Reinició ("Software reset CPU") y volvió con contadores Wi-Fi 1 / MQTT 1, relés en el mismo estado. Si el
  contador MQTT vuelve a subir rápido, el siguiente paso es actualizar Tasmota.
  Chequeo 20:46: **1 hora sin ningún corte** (MQTT 1, Wi-Fi 1). Antes cortaba cada 4–5 min: la causa era el Ethernet
  habilitado sin cable.
- Cámara del nivel de la pileta = **Foscam FI9800P V2** (MAC 00626E6F2903). En HA es la entrada ONVIF "Pileta - Onvif"
  (`camera.pileta_prof0_name`, puerto ONVIF 888). Ojo: `camera.pileta` **no es esta cámara**, pertenece a la entrada
  Foscam "Caja_Fuerte" (en `setup_retry`). Desde el 09/12 el reporte diario de nivel usa `camera.pileta_prof0_name` y
  avisa por Telegram si no responde.
- 09/12/2026: la cámara andaba en la app Foscam pero no en HA porque **cambió de IP por DHCP** (HA tenía la vieja). Se
  confirmó que responde en la nueva IP; falta que el dueño haga *Reconfigurar* en la entrada ONVIF con la IP nueva y la
  contraseña (no se maneja desde acá). Para que no se repita: reservar la IP en el router (Deco). Además la cámara
  estaba apuntando hacia adentro (estante), no a la pileta: reorientarla hacia los jets de retorno.
- La ESP32-S3 (`camera.camara_esp32_s3_camara_frente`) está caída desde el 30/11.

## Música para Victoria y Clementina (09/12/2026)

- El panel de la app (add-on) **Music Assistant** solo lo ven administradores: Home Assistant no deja abrir paneles
  de add-ons a usuarios comunes, y las chicas no deben ser admin.
- En su lugar, sus tableros personales (`casa-victoria`, `casa-clementina`) tienen una sección "Música (Music
  Assistant)" con tarjetas de reproductor de los parlantes de MA: Parlante Chicas (`media_player.parlante_chicas_2`),
  TV SUM, Cocina (`sum_3`), Galería (`media_player.chicas`) y Estar. Desde cada tarjeta se busca música con el ícono de
  explorar, y también desde el panel **Medios** de la barra lateral (que sí ven los usuarios comunes).
- La persona Clemen no tiene usuario vinculado en HA: si no tiene cuenta, la tiene que crear el dueño en Configuración
  → Personas (no se gestiona por MCP).

## Panel de energía (10/12/2026)

- El panel de Energía (Configuración → Paneles → Energía) tiene **64 equipos** en *Consumo
  individual*: todos los Shelly, Fibaro y los dos canales de cada Sonoff DUALR3 (`energy_1/2`).
- Se sumaron dos estimados con integración de Riemann (helper *Integración*, método izquierda,
  kWh, intervalo máx. 5 min): `sensor.filtro_pileta_energia` (desde `sensor.filtro_pileta_power`,
  que es una potencia estimada por plantilla) y `sensor.ventilador_suite_energia`.
- No se agregan a propósito: los `powermeter_*` y `energia_*` totales (son la red, ya están como
  fuente), los `*_electric_kwh` duplicados de los Fibaro y medidores que siempre dan 0 W.
- Fuentes: red Edesur (consumo y devolución) y solar SMA STP6.0.

## Reflector derecha y salida living (Sonoff DUALR3 10020649de), 14/12/2026

- Canal 1 = Salida living, canal 2 = Reflectores parque derecha. Se usan las luces de switch_as_x
  (`light.exterior_reflector_derecha_y_deck_salida_living_*`); los `switch.sonoff_10020649de_*`
  quedan ocultos a propósito.
- `cover.reflector_derecha` **no se borra**: solo existe cuando el DUALR3 arranca en modo motor y lo
  usa `automation.reflector_derecha_si_el_dual_r3_vuelve_a_modo_motor_devolverlo_a_interruptor`
  para devolverlo a interruptor. Se renombró "Modo motor (vigilancia)", oculto y sin exponer a
  Google/Assist. Los sensores de corriente/tensión/potencia/energía se renombraron por canal.

## Avisos por parlante (`script.avisar_por_parlante`), 16/12/2026

- La tarjeta "Avisar" del tablero escribe en `input_text.aviso_mensaje`; el texto recién se guarda
  al apretar Enter o salir del campo. El 16/12 se tocó "Enviar aviso" sin guardar y se leyó el
  mensaje anterior. Desde entonces el script borra `input_text.aviso_mensaje` después de leerlo:
  si el texto no se guardó, no se lee nada (en vez de repetir el viejo).

## "Hablale a la casa" en el tablero principal (16/12/2026)

- Tarjeta en `lote101-nuevo` → Inicio, debajo del saludo: toque = abre Assist escuchando
  (pipeline preferido), mantener = Assist para escribir.
- Pipeline preferido desde el 16/12/2026: **"Claude"** (`conversation.claude_conversation`,
  integración Anthropic, modelo recomendado, herramientas "Device control" = solo entidades
  expuestas a Assist). Instrucciones en español rioplatense; no abre puertas, portón ni alarma sin
  pedido explícito. El pipeline anterior "Google IA" (Gemini) sigue existiendo como alternativa.
  Se borraron un agente y una tarea de IA de Claude duplicados (quedan `ai_task.claude_ai_task` y
  `conversation.claude_conversation`).
- Assist de cada HA controla solo esa casa: el de Lote 101 no ve Costa 204.

## Luces navideñas (19/12/2026)

- La placa Sonoff de 4 canales "Resistencia máquina Philips" (CK-BL602-4SW, uiid 141, cocina; en la app
  eWeLink se llama "Dispositivo Navideño") se reusó: salida 3 = `switch.arbol_de_navidad`, salida 4 =
  `switch.luz_navidena_cuadro_elementos_antiguos` (antes `switch.sonoff_100223d53f_3` y `_4`). Las
  salidas 1 y 2 conservan los nombres viejos de riego.
- `automation.luces_navidenas_prender_al_anochecer_y_apagar_a_la_1`: prende las dos a la puesta del sol
  y las apaga a la 01:00.
- La salida 4 era el calefactor de los termostatos de quesería (`climate.queseria_cremon`,
  `queseria_maquina_queso`, `queseria_yogurt`, `queseria_gruyere`); se deshabilitaron el 19/12 para que
  no prendan las luces. Si se vuelve a hacer queso, reasignarles otra salida antes de habilitarlos.
- En HA el equipo se llama "Navidad" (nombre corto para que entre en los tiles) y las salidas "Árbol",
  "Cuadro antiguo", "Libre 1" y "Libre 2". Se borraron los alias de voz viejos (el árbol respondía a
  "Electroválvula Llenado Pileta") y la etiqueta `riego`. Se sacaron de los paneles las filas viejas de
  la resistencia (`dashboard-recetas`: vistas Gruyere y Cremon; `lovelace`: vista Scheduler).
- **SonoffLAN y placas de 4 canales (uiid 141):** con SonoffLAN 3.8.1 (instalación manual) la placa
  figuraba online en los diagnósticos pero HA no creaba sus entidades ("Not adding entity, error adding
  device: 'NoneType' object is not iterable"); lo mismo le pasaba a "Calefacción Planta Alta"
  (10022cf487) desde al menos el 10/12. El 19/12 se actualizó a 3.13.3 desde el Marketplace (HACS),
  con backup previo; después del reinicio las dos placas volvieron a tener entidades y responden.
- Diagrama de cableado de una placa de relés de 4 canales a tomas: `tareas/luces-navidad/`.

## Electroválvula de la manguera con Tuya Local (22/12/2026)

- Equipo Tuya Wi-Fi "Smart Valve Controller" (id `eb77f30ab75e9897a76fia`, MAC D8-FC-92-67-93-90, IP
  192.168.68.188; conviene reservarla en el Deco). Usa **protocolo Tuya 3.5**: LocalTuya (rospogrigio) llega
  solo hasta 3.4 y no la descubre.
- Se instaló **Tuya Local** (make-all/tuya-local) desde el Marketplace como repositorio personalizado, junto a
  Tuya (nube), LocalTuya y LocalTuya RC, sin tocarlos. Se agregó con el modo "SmartLife cloud-assisted"
  (código de usuario de la app + QR), que trae id y clave local solos. La clave nunca se pide por chat.
- Entidades locales: `valve.exterior_electrovalvula_manguera` (área Exterior),
  `select.exterior_electrovalvula_manguera_initial_state`, `time.exterior_electrovalvula_manguera_timer`.
  DPs: 1 = abierta/cerrada, 7 = temporizador, 14 = estado al volver la luz.
- El dispositivo de la nube (Tuya oficial, `switch.smart_valve_controller_switch`) quedó **deshabilitado** para
  no duplicar.
- Si el formulario dice "no se puede conectar": con los mismos datos la conexión anduvo desde la terminal
  (tinytuya, 3.5 OK; 3.4 y 3.3 fallan). Suele ser la app conectada al equipo en ese momento: cerrarla y
  reintentar con 3.5.
- En el Deco aparecen varios "lwip0" (módulos Tuya/BK): la válvula es la de MAC D8-FC-…, no las 50-8B-B9-….
- Aviso de reparación "LC: Auto-reposición 8 AM usa una acción desconocida" (`pyscript.lc_auto_reposicion`):
  aparece cuando pyscript tarda en cargar al iniciar HA; el servicio existe y la automatización corrió el 22/12
  a las 8:00. Se puede descartar.
- Uso de la manguera (22/12/2026): `automation.manguera_al_abrirla_desde_la_canilla_prender_la_bomba_y_cerrar_el_resto`.
  Si la válvula se abre **desde fuera de HA** (contexto sin usuario ni automatización padre: botón de la canilla; la app
  Smart Life no se distingue del botón), corta los scripts de riego en curso, cierra riego frente, riego fondo y
  subida de tanque y prende `switch.bomba_sumergible`. Abierta desde HA no hace nada. Al cerrarse, apaga la bomba si no
  hay otra válvula abierta (incluida la del llenado de pileta) ni riego en curso.
- `script.riego_frente_corto` y `script.riego_frente_y_fondo_periodico` cierran la manguera al empezar. "Riego: cerrar
  válvulas que quedaron abiertas" y "Bomba Sumergible · Seguridad marcha en seco" no actúan con la manguera abierta.
- Manguera desde la app (22/12/2026): tarjeta "Manguera" en `lote101-nuevo` → Exterior → Riego. Tocar =
  `script.manguera_usar` (corta riegos, cierra riego frente/fondo y subida de tanque, abre la manguera, prende la
  bomba); mantener = `script.manguera_cerrar`. Si hay riego, subida de tanque o llenado de pileta en curso, el script
  pregunta antes por notificación a `notify.mobile_app_gboneplus15` ("Usar manguera" / "Dejar como está"; 3 min, sin
  respuesta no hace nada). La tarjeta no tiene botón de abrir directo a propósito: abrir la válvula sola desde HA no
  prende la bomba.
- Corte automático de la manguera (22/12/2026): la misma automatización cierra la válvula si lleva 30 min abierta
  (abierta por cualquier vía) y avisa por Telegram; al cerrarse, la rama de cierre apaga la bomba.
- Prueba del 22/12/2026 20:22: la manguera abrió pero la bomba no, porque la placa del riego (Tasmota, MAC
  78:EE:4C:02:6B:D0, última IP 192.168.68.181) estaba **sin conexión desde ~19:29**: no responde ping ni MQTT, y el
  LWT retenido seguía diciendo "Online", así que HA mostraba las salidas en `off` (no `unavailable`) y el vigilante no
  avisó. `script.manguera_usar` ahora prende la bomba primero y solo abre la manguera si la bomba confirma en 15 s; si
  no, avisa al celular.
- Causa real de esa caída (aclarada el 23/12/2026): después del corte de luz de las 19:31 la placa volvió, pero
  **el Deco la tenía bloqueada** ("El cliente está bloqueado" en la ficha del cliente): se engancha al Wi-Fi pero no
  pasa tráfico. Al desbloquearla, además, su IP vieja (.181) ya la tenía un Shelly Dimmer 2 (MAC EC-64-C9-…), así que
  seguía sin hablar. Se reconectó a MQTT el 23/12 a las 09:37 con **IP 192.168.68.178**. Conviene reservarle esa IP en
  el Deco. Si la placa "desaparece": mirar primero en la app del Deco si figura bloqueada y qué IP tiene
  (`device_tracker.estar_deco_placa_riego` muestra IP y si está conectada). Con la placa caída, los riegos programados
  corren en HA pero no riegan (ej. riego frente corto del 23/12 07:30).
- Prueba OK el 23/12/2026 10:03: `script.manguera_usar` prendió la bomba y abrió la manguera; `script.manguera_cerrar`
  cerró la válvula y la automatización apagó la bomba.
- Aviso de placa caída (23/12/2026): como el LWT retenido puede quedar en "Online" con la placa muerta, la conexión se
  mide por telemetría. `binary_sensor.placa_riego_conectada` (helper de plantilla, clase connectivity) está `on` si
  `sensor.placa_riego_y_filtrado_pileta_esp32_temperature` reportó hace menos de 15 min (Tasmota manda telemetría cada
  ~5 min). `automation.placa_del_riego_aviso_de_desconexion` avisa por Telegram si queda `off` 10 min (o sea, ~25 min
  sin datos) y avisa cuando vuelve, solo si estuvo caída más de 25 min. Tras un reinicio de HA el sensor queda `off`
  hasta la primera telemetría; el `for: 10 min` evita falsos avisos.
