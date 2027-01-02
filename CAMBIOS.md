# Registro de cambios

## 2027-01-02 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #94 (`claude/mejora-2027-01-01`), que contiene #78 a #93. Fusionando esta se incorpora todo lo anterior.

### Referencias de competencia
- Listado de clases de yoga en Valdivia (2x3.cl): muestra rango de precio, duración y modalidad, pero casi nada de horarios ni de qué pasa si el clima falla. Idea aplicada en Aire Sur: decir cuándo y cómo se avisa si el sábado al aire libre pasa a la sala.
- Búsquedas de sushi en Valdivia (Uber Eats, Wanderlog): las fichas muestran fotos y precio, pero casi no responden dudas prácticas (sin gluten, niños, abono). Idea aplicada en Kaiyō: tres preguntas concretas. No se copió texto, imágenes ni código. La página de 2x3 no cargó por completo (pide JavaScript), así que la lectura fue parcial.

### Currículum
Sin cambios hoy. Pendiente: rediseño más atrevido, y teléfono o LinkedIn y logros medibles, que solo René puede dar.

### Portafolio
- La insignia «Mejorada hoy» pasa a yoga, sushi, heladería y ferretería, con la novedad en cada tarjeta. 67,3 KB (límite 90 KB).

### Demos tocadas (4)
- `ferreteria/` (Lleuque): la lista «de mayo» para el invierno estaba fuera de temporada; ahora es «La lista de enero: deja la casa lista para el verano» (riego, protector de madera, cerco, parrilla, sombra, mosquiteros, extintor), con total y pedido por WhatsApp. Enlace del menú y ancla pasan a `#temporada`. 58,7 KB.
- `heladeria/` (Maqui): horario de verano. En enero y febrero abre también los lunes (14:00 a 20:00) y de martes a jueves hasta las 21:00; el estado «Abierto/Cerrado» y una nota bajo el horario lo reflejan.
- `sushi/` (Kaiyō): tres preguntas nuevas: sin gluten, menú para niños y formas de pago (con abono de la barra omakase).
- `yoga/` (Aire Sur): texto de «Sábados a la orilla del lago» más concreto (bloqueador, ropa de abrigo, aviso por WhatsApp a las 8:00 si se traslada a la sala). 58,2 KB.
- No regeneré capturas ni agregué fotos: `images.unsplash.com` no es accesible desde el entorno y no verifiqué identificadores nuevos.

### Validación
Portafolio, currículum y las 23 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, sin desplazamiento horizontal, una sola etiqueta `<main>`, anclas válidas y aviso en cada demo. Probé el horario de heladería simulando un lunes de enero y la lista de ferretería.

### Sugerencias para René
- Horarios, precios y abonos son de ejemplo; en un cliente real hay que confirmarlos.
- La lista de ferretería es fija para el verano; en un cliente real convendría cambiarla por temporada.
- Pasado hoy (3 de enero), conviene quitar de `contable/` la sección de cierre de año.
- Currículum: dime la dirección (tipografía, color, composición) y lo rehago en una jornada completa.
- Hay varias solicitudes abiertas (#78 a #94 y esta). Basta con fusionar esta y cerrar las otras.

## 2027-01-01 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #93 (`claude/mejora-2026-12-31`), que contiene #78 a #92. Fusionando esta se incorpora todo lo anterior.

### Referencias de competencia
- Listados de tours de kayak en Valdivia (Civitatis, Tur.com): destacan duración, qué incluye y la salida al atardecer, pero ninguno avisa qué pasa el 25 de diciembre o el 1 de enero. Idea aplicada: el estado en vivo de las demos de turismo y oficio ahora respeta los feriados.
- Notas de prensa sobre cervecerías de Valdivia y el «Pasaporte Cervecero» local: reafirman el sello como gancho; la cervecería ya lo tenía. No se copió texto, imágenes ni código.

### Currículum
- Nueva franja «Páginas que he armado para negocios del sur» en Servicios freelance: cuatro tarjetas con capturas reales del portafolio (Lenga, Alerce Dormido, Termas Vapor Sur, Mawün Kayak) que llevan a cada demo, con aviso de datos ficticios. Oculta al imprimir (A4 intacto). 63 KB (límite 90 KB).
- Sin cambios de contenido. Pendiente: teléfono o LinkedIn y logros medibles, que solo René puede dar.

### Portafolio
- La insignia «Mejorada hoy» pasa a cerveceria, kayak, madera y termas, con la novedad en cada tarjeta. 68,7 KB (límite 90 KB).

### Demos tocadas (4)
- `cerveceria/`: el estado en vivo dice «abre hoy 16:00» el 25 de diciembre y el 1 de enero.
- `kayak/`: el 25 de diciembre y el 1 de enero el estado dice «Hoy no salimos · atendemos reservas desde mañana» (antes decía «Atendiendo ahora» pese al aviso de fiestas).
- `madera/`: estado y horario respetan esos feriados (taller cerrado) y se agrega una nota; suma una foto real (virutas sobre el banco de trabajo) a la galería.
- `termas/`: el 1 de enero y el 25 de diciembre abren desde las 15:00; antes mostraba «Abierto ahora» a media mañana.
- Probé cada estado simulando el 1 de enero de 2027. No regeneré capturas.

### Validación
Portafolio, currículum y las 23 demos a 320, 390 y 1440 px con recursos externos bloqueados y fecha simulada al 1 de enero: sin errores de JavaScript, sin 404 locales, sin desplazamiento horizontal, una sola etiqueta `<main>`, anclas válidas y aviso en cada demo. Vi la captura de la nueva franja del currículum.

### Sugerencias para René
- Los horarios de feriado son de ejemplo: en un cliente real hay que confirmarlos. La lógica de feriados (solo 25/12 y 1/1) sirve de base para sumar Fiestas Patrias y Semana Santa.
- Currículum: falta un rediseño más atrevido; si lo quieres, dime la dirección (tipografía, color, composición) y lo hago en una jornada completa.
- Hay varias solicitudes abiertas (#78 a #93 y esta). Basta con fusionar esta y cerrar las otras.

## 2026-12-31 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #92 (`claude/mejora-2026-12-30`), que contiene #78 a #91. Fusionando esta se incorpora todo lo anterior.

### Referencias de competencia
- Lofwork (estudio contable chileno): su guía de documentos para la Operación Renta separa el listado por tipo de contribuyente y habla directo («nadie puede declarar bien lo que no existe en la carpeta»), con botones de WhatsApp en cada bloque. Idea aplicada en Lenga: una lista corta de cierre de año que arma el mensaje por WhatsApp con lo que el cliente ya hizo.
- Búsqueda de cabañas en Valdivia (listados de Airbnb y Booking): muestran precio, pero no dicen qué semanas quedan libres sin ingresar fechas. Idea aplicada en Alerce Dormido: semanas de enero a la vista por cabaña. No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy. Pendiente: rediseño más atrevido; teléfono o LinkedIn y logros medibles.

### Portafolio
- La insignia «Mejorada hoy» pasa a contable, taller, navidad y cabañas, con la novedad en cada tarjeta. 68,6 KB (límite 90 KB).

### Demos tocadas (4)
- `contable/` (Lenga): «Cinco cosas para dejar listas entre hoy y el 3 de enero», lista marcable con barra de avance, horario de cierre de año y botón que arma el mensaje de WhatsApp con lo marcado.
- `cabanas/` (Alerce Dormido): «¿Qué semana de enero te queda libre?», cinco semanas por cabaña (libre, quedan N noches o completa); al elegir una se arma la consulta por WhatsApp.
- `taller/` (Newen): el horario ahora respeta el 31 de diciembre (hasta las 13:00) y el 1 de enero (cerrado), con aviso de fin de año; la agenda ya no ofrece el 1 de enero.
- `navidad/` (Estrella Austral): «Si lo quieres encendido para el 8 de diciembre, agenda ahora», cuatro semanas de 2027 con cupos de ejemplo y reserva por WhatsApp. Se quitaron comentarios y líneas en blanco del HTML para mantenerla bajo 60 KB.
- No regeneré capturas ni agregué fotos: no encontré fotos nuevas verificables y `images.unsplash.com` no es accesible desde el entorno.

### Validación
Portafolio, currículum y las 23 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, sin 404 locales, sin desplazamiento horizontal, una sola etiqueta `<main>`, anclas válidas y aviso en cada demo. Probé cada función nueva y vi capturas. `contable/` pesa 59,7 KB y `navidad/` 59,2 KB, ambas bajo el límite de 60 KB.

### Sugerencias para René
- Horarios, cupos y plazos son de ejemplo; en un cliente real hay que confirmarlos con él. Los cupos de enero de cabañas deberían salir de un calendario real (o una planilla compartida).
- Pasado el 3 de enero conviene quitar de contable la sección de cierre de año.
- Currículum sigue pendiente: sería la prioridad de las próximas jornadas.
- Hay varias solicitudes abiertas (#78 a #92 y esta). Basta con fusionar esta y cerrar las otras.

## 2026-12-30 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #91 (`claude/mejora-2026-12-29`), que contiene #78 a #90. Fusionando esta se incorpora todo lo anterior.

### Referencias de competencia
- Crónica de La Tercera sobre una panadería de masa madre en Santiago: da precios por pieza y deja claro qué pedir; los listados de Valdivia y Río Bueno que vi en AgendaPro (una barbería y una veterinaria) muestran servicios y horario, pero ni precios ni duraciones, y nada sobre fechas especiales. Idea aplicada: con la cercanía de Año Nuevo, cada demo dice con claridad qué horario tiene el 31 y el 1 de enero. No se copió texto, imágenes ni código.
- Búsquedas de fotos en Unsplash: las que salieron para barbería y veterinaria son de Unsplash+ (licencia de pago), así que no las usé.

### Currículum
Sin cambios hoy. Pendiente: rediseño más atrevido; teléfono o LinkedIn y logros medibles.

### Portafolio
- La insignia «Mejorada hoy» pasa a panadería, barbería, veterinaria y centro cultural, con la novedad en cada tarjeta. 69 KB (límite 90 KB).

### Demos tocadas (4)
- `panaderia/` (Horno Pellín): «Pan para el 31, horno cerrado el 1», calendario del 30 al 3 de enero que marca el día de hoy, con botón que abre el armador de encargos.
- `barberia/` (Tricahue): «Listo para la noche del 31», horas cada 45 minutos entre 09:00 y 15:00 (algunas ocupadas); al elegir una arma el mensaje de WhatsApp.
- `veterinaria/` (Weñi): «Los fuegos artificiales y tu mascota», lista de seis preparativos con barra de avance, más horarios de fin de año y guardia telefónica.
- `centro-cultural/` (Ribera): «Horario del 31 y el primero», tabla del 30 al 4 de enero con el día actual marcado y enlace a los talleres de enero.
- No regeneré capturas ni agregué fotos (las encontradas eran de pago o `images.unsplash.com` no es accesible).

### Validación
Portafolio, currículum y las 23 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, sin 404 locales, sin desplazamiento horizontal, una sola etiqueta `<main>`, anclas válidas y aviso en cada demo. Probé las funciones nuevas y vi capturas. `veterinaria/` pesa 59,2 KB (60.585 bytes), justo bajo el límite; el resto, menos.

### Sugerencias para René
- Los horarios de fin de año son inventados; en un cliente real hay que confirmarlos con él. Estas secciones sirven de plantilla para feriados (Fiestas Patrias, Semana Santa).
- Después del 3 de enero conviene sacar esas secciones o cambiarlas por el próximo feriado.
- Hay varias solicitudes abiertas (#78 a #91 y esta). Basta con fusionar esta y cerrar las otras.

## 2026-12-29 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #90 (`claude/mejora-2026-12-28`), que contiene #78 a #89. Fusionando esta se incorpora todo lo anterior.

### Referencias de competencia
- Nota de Meteored sobre Termas Los Pozones (Pucón): precio, horario, último ingreso, qué llevar y cuánto rato estar en el agua, todo junto y en tono directo. Idea aplicada en Vapor Sur: un reloj por poza con tiempos de referencia.
- Búsquedas de viveros de plantas nativas en Valdivia: casi todo es material técnico, sin guías simples de cuidado para el cliente. Idea aplicada en Raíz Verde: «¿Qué maceta sigue?». No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy. Pendiente: rediseño más atrevido; teléfono o LinkedIn y logros medibles.

### Portafolio
- La insignia «Mejorada hoy» pasa a termas, hostal, fotografía y plantas, y cada tarjeta menciona la novedad. 68 KB (límite 90 KB).

### Demos tocadas (4)
- `termas/` (Vapor Sur): «¿Cuánto rato en cada poza?», reloj con cuenta regresiva (36 °C 30 min, 38 °C 25, 40 °C 20, 42 °C 10 y solo mayores de 14 años, coherente con las preguntas frecuentes).
- `hostal/` (Radal): «¿A qué hora llegas?», según la hora dice si hay desayuno, dónde quedan las mochilas, desde cuándo está la pieza y qué hacer si la recepción ya cerró (22:00).
- `fotografia/` (Cuarto Claro): «¿Para cuándo las necesitas?», con la fecha límite calcula hasta cuándo hacer la sesión (3 días hábiles las 10 primeras fotos, 7 la entrega completa).
- `plantas/` (Raíz Verde): «¿Qué maceta sigue?», maceta siguiente y litros aproximados de sustrato según el diámetro actual.
- No regeneré capturas ni agregué fotos (`images.unsplash.com` no es accesible desde el entorno).

### Validación
Portafolio, currículum y las 23 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, sin 404 locales, sin desplazamiento horizontal, una sola etiqueta `<main>` y aviso en cada demo. Probé cada función nueva y vi captura. Demos tocadas bajo 60 KB.

### Sugerencias para René
- Tiempos en las pozas, horarios, plazos y litros de sustrato son de ejemplo; en un cliente real hay que validarlos con él.
- Los plazos de fotografía no consideran feriados.
- Hay varias solicitudes abiertas (#78 a #90 y esta). Basta con fusionar esta y cerrar las otras.

## 2026-12-28 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #89 (`claude/mejora-2026-12-27`), que contiene #78 a #88. Fusionando esta se incorpora todo lo anterior.

### Referencias de competencia
- Guía de Webflow sobre portafolios de diseño: imágenes grandes primero, contacto sobrio arriba e invitación fuerte al final, movimiento solo si refuerza la identidad. El portafolio ya cumple casi todo; sin cambios de estructura hoy.
- Listados de carpinteros de Valdivia en 2x3.cl: dan rangos de precio pero ningún plazo de entrega ni experiencia. Idea aplicada en Mañío: «¿Para cuándo la necesitas?», que dice hasta cuándo confirmar. No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy. Pendiente: teléfono o LinkedIn y logros medibles.

### Portafolio
- La insignia «Mejorada hoy» pasa a madera, kayak, velas y gimnasio, con la novedad en cada tarjeta. 68 KB (límite 90 KB).

### Demos tocadas (4)
- `madera/` (Mañío): «¿Para cuándo la necesitas?», estimador de plazos en días hábiles (pieza del armador 7 a 10; mesa a medida 2 a 3 semanas, sin feriados) con fecha límite para confirmar.
- `velas/`: la colección pasa de «otoño» a «verano 2026/27» (la página decía otoño en diciembre); pregunta nueva sobre el calor del verano.
- `kayak/` (Mawün): pregunta nueva sobre vales de regalo.
- `gimnasio/` (Forja): pregunta nueva sobre congelar el plan en vacaciones (coherente con «congela tu plan cuando lo necesites»).
- No regeneré capturas ni agregué fotos (`images.unsplash.com` no es accesible desde el entorno).

### Validación
Portafolio, currículum y las 23 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, sin 404 locales, sin desplazamiento horizontal, una sola etiqueta `<main>` y aviso en cada demo. Probé el estimador de plazos y vi captura. Todas las demos tocadas bajo 60 KB.

### Sugerencias para René
- Plazos, políticas de congelar y vales son de ejemplo.
- Pendiente: rediseño más atrevido del currículum; datos reales para él.
- Hay varias solicitudes abiertas (#78 a #89 y esta). Basta con fusionar esta y cerrar las otras.

## 2026-12-27 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #88 (`claude/mejora-2026-12-26`), que contiene #78 a #87. Fusionando esta se incorpora todo lo anterior.

### Referencias de competencia
- Fichas de gimnasios de Valdivia en Wellhub y ClassPass (Podium, Sportlife, FTHaus, Mindfit): horarios y planes sin estado en vivo. Sin cambios en gimnasio hoy; sirve de idea para la ocupación de sala que ya existe.
- Listados de sushi en Valdivia en Uber Eats y guías de comidas: ninguno dice cuánto demora un pedido para llevar. Idea aplicada en Kaiyō: calculadora de hora de retiro. No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy. Sigue pendiente el rediseño más atrevido.

### Portafolio
- La insignia «Mejorada hoy» pasa a heladería, sushi, cafetería y mascotas, y cada tarjeta menciona la novedad. Sin rediseño mayor. 68 KB (límite 90 KB).

### Demos tocadas (4)
- `heladeria/` (Maqui): «Qué queda hoy en la vitrina», pizarra con 14 sabores (hay, quedan pocos, se acabó) y filtros por cremas, sorbetes y solo los que hay; pregunta nueva sobre apartar un sabor.
- `sushi/` (Kaiyō): «¿A qué hora lo retiro?», calculadora según piezas, hora del pedido y día (con peak de viernes y sábado, y aviso si la cocina está por cerrar); pregunta nueva.
- `cafeteria/`: «¿Qué café te toca?», dos preguntas (caliente o frío, qué buscas) y recomendación de la carta con su precio; pregunta nueva para quien no toma café.
- `mascotas/`: «Cómo estrenar un snack nuevo, en cinco días», pasos marcables con barra de avance; pregunta nueva sobre perros que lo rechazan.
- No regeneré capturas ni agregué fotos nuevas (`images.unsplash.com` no es accesible desde el entorno).

### Validación
Portafolio, currículum y las cuatro demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, sin desplazamiento horizontal, una sola etiqueta `<main>` y aviso en cada demo. Probé cada función nueva y vi capturas. Todas las demos tocadas quedan bajo 60 KB.

### Sugerencias para René
- Estados de la pizarra, tiempos de preparación, precios y recomendaciones son de ejemplo.
- Pendiente: rediseño más atrevido del portafolio y del currículum; teléfono o LinkedIn y logros medibles para el currículum.
- Hay varias solicitudes abiertas (#78 a #88 y esta). Basta con revisar y fusionar esta, y cerrar las otras.

## 2026-12-26 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #87 (`claude/mejora-2026-12-25`), que contiene #78 a #86. Fusionando esta se incorpora todo lo anterior.

### Referencias de competencia
- Nota de Meteored sobre turismo cervecero en Chile (Kunstmann, Kross, D'Olbek, Austral y otras): duración, precio, días y forma de reservar a la vista, tono cercano. Idea aplicada: la calculadora de Hualle ofrece algo útil antes de pedir, con tono de mostrador.
- Búsqueda de cabañas en Lago Ranco y Futrono (Airbnb, Yapo): fichas con tarifas pero sin dar los costos extra (leña, tinaja). Idea aplicada en Cabañas: decir cuánto cuesta realmente la leña. No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy. Sigue pendiente el rediseño más atrevido.

### Portafolio
- La insignia «Mejorada hoy» pasa a cervecería, taller, centro cultural y cabañas, y sus tarjetas mencionan la novedad. Sin rediseño mayor hoy.

### Demos tocadas (4)
- `cerveceria/` (Hualle): «¿Cuántas latas llevo?», calculadora para juntas: personas que toman y horas dan latas, cajas de 12 y, si son muchas, sugiere barril de 30 litros; botón con el pedido por WhatsApp.
- `taller/` (Newen): «Revisión de 6 puntos para salir de vacaciones», lista marcable con barra de avance y botón para pedir revisión pre-viaje.
- `centro-cultural/` (Ribera): «Talleres de enero», tres grupos por edad (6 a 8, 9 a 12 y 13 a 16 años) con horario, valor y cupos de ejemplo; se quitó «2026» del ciclo de música, que ya quedaba viejo.
- `cabanas/`: «¿Cuánta leña voy a necesitar?», calculadora por época, noches y tinaja, coherente con el saco extra de $6.000 de las preguntas.
- No regeneré capturas ni agregué fotos nuevas (`images.unsplash.com` no es accesible desde el entorno).

### Validación
Ver el resumen de la solicitud de cambios: páginas renderizadas a 320, 390 y 1440 px con recursos externos bloqueados.

### Sugerencias para René
- Horarios, precios, cupos y fechas de los talleres son inventados para la demo.
- Pendiente: rediseño más atrevido del portafolio y del currículum; teléfono o LinkedIn y logros medibles para el currículum.
- Hay varias solicitudes abiertas (#78 a #87 y esta). Basta con revisar y fusionar esta, y cerrar las otras.

## 2026-12-25 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #86 (`claude/mejora-2026-12-24`), que contiene #78 a #85. Fusionando esta se incorpora todo lo anterior.

### Referencias de competencia
- Directorio de clases de yoga en Valdivia (2x3.cl) y precios de referencia: listas de profesores sin horarios ni sala claros. Refuerza que la demo de yoga muestre qué se practica y cuánto dura, y que ofrezca algo útil antes de pedir una reserva.
- Sitios de contabilidad para pymes en Chile (Lofwork, Contable.app, NSS): promesas de «todo incluido» y cifras de clientes. Idea aplicada con otro enfoque: una calculadora concreta (boleta de honorarios) en vez de eslóganes. La tasa de retención 2026 (15,25 %) se contrastó con prensa y SII. No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy (ya tiene barra de avance, color a elección, menú con sección activa y versión A4). Se mantiene pendiente un rediseño más atrevido.

### Portafolio
- La insignia «Mejorada hoy» pasa a navidad, yoga, contable y ferretería, y sus tarjetas mencionan la novedad. Sin rediseño mayor: carrusel, filtros, demo en vivo y cinta siguen igual. 68 KB (límite 90 KB).

### Demos tocadas (4)
- `navidad/` (Estrella Austral): «Y el 26, ¿cómo lo guardo?», guía con pasos marcables y barra de avance para guardar árbol, luces, adornos frágiles y coronas; ofrece agendar el desarme; pregunta nueva.
- `yoga/` (Aire Sur): «Tres pausas de escritorio» (cuello, espalda baja, muñecas) con duración de cada una y aviso de cuidado; pregunta nueva sobre molestias de espalda.
- `contable/` (Lenga): calculadora de boleta de honorarios con retención 2026 de 15,25 % (en ambos sentidos: bruto a líquido y líquido a bruto); pregunta nueva.
- `ferreteria/` (Lleuque): «¿Qué llevar para colgar sin romper la pared?», broca, tarugo y tornillo según objeto y tipo de pared; pregunta nueva sobre arriendo de taladro. Para mantenerla bajo 60 KB se quitaron comentarios y sangrías del HTML.
- En navidad también se quitaron comentarios CSS y el comentario de Analytics (la guía para WordPress se conserva).
- No regeneré capturas ni agregué fotos nuevas.

### Validación
Portafolio, currículum y las cuatro demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, sin desplazamiento horizontal, anclas válidas, una sola etiqueta `<main>` y aviso en las demos. Probé cada función nueva y vi capturas. Las páginas no tocadas no cambiaron.

### Sugerencias para René
- Fechas de retiro, precios y datos de las demos son de ejemplo. La tasa de retención sube a 16 % en 2027: hay que actualizar la calculadora de Lenga en enero de 2027.
- Pendiente: rediseño más atrevido del currículum y del portafolio; teléfono o LinkedIn y logros medibles para el currículum.
- Hay varias solicitudes abiertas (#78 a #86 y esta). Basta con revisar y fusionar esta, y cerrar las otras.

## 2026-12-24 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #85 (`claude/mejora-2026-12-23`), que contiene #78 a #84. Fusionando esta se incorpora todo lo anterior.

### Referencias de competencia
- Guía de portafolios de diseño web de Webflow (ejemplos recomendados): trabajo primero, un titular claro, proyectos en tarjetas o galería, llamado a contacto discreto y animaciones moderadas. El portafolio ya cumple casi todo eso; no se tocó su estructura.
- Ficha de un centro de entrenamiento de Valdivia en AgendaPro: lista larga de servicios sin precios ni horarios confiables. Refuerza lo que ya hace la demo del gimnasio: precios y horarios a la vista. No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a gimnasio, mascotas, veterinaria y kayak; se actualizó el texto de las tarjetas de gimnasio y mascotas. Sin rediseño mayor hoy. Peso: ver más abajo (límite 90 KB).

### Demos tocadas (4)
- `gimnasio/` (Forja): titular y textos sin clichés; cifras coherentes con lo que muestra la página (19 clases y 4 coaches, antes «+40» y «12»); nueva sección «Sin fila de fierros»: mapa de cuándo suele estar llena la sala, con la hora actual marcada.
- `mascotas/` (Pata Feliz): pasa de Santiago a Valdivia; se quitaron «+2.500 perritos felices», «100 % natural» y «revisada por veterinaria», que eran afirmaciones sin respaldo; reseñas marcadas como ejemplo; nueva sección «¿Te llega a tu casa?» con día y costo de reparto por sector.
- `veterinaria/` (Weñi) y `kayak/` (Mawün): aviso de fiestas (24 y 31 de diciembre, 25 y 1 de enero) que se muestra solo entre el 20 de diciembre y el 3 de enero.
- No regeneré capturas ni agregué fotos nuevas.

### Validación
Portafolio, currículum y las cuatro demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, sin desplazamiento horizontal, anclas válidas, una sola etiqueta `<main>` y aviso en las demos. Vi capturas a 390 px de las secciones nuevas. Las páginas no tocadas no cambiaron.

### Sugerencias para René
- Los horarios de fiestas, costos de reparto y el mapa de ocupación son inventados para la demo; ajústalos a tu estilo.
- El aviso de fiestas de veterinaria y kayak se oculta solo después del 3 de enero.
- Pendiente: rediseño más atrevido del portafolio y del currículum; teléfono o LinkedIn y logros medibles para el currículum.
- Hay varias solicitudes abiertas (#78 a #85 y esta). Basta con revisar y fusionar esta, y cerrar las otras.

## 2026-12-23 (mejora diaria)

Parte desde la rama de la solicitud abierta #84 (`claude/mejora-2026-12-22`), que contiene #78 a #83. Fusionando esta se incorpora todo lo anterior.

### Referencias de competencia
- Nota de La Tercera sobre una panadería de masa madre en Santiago: precios por pieza a la vista, panes descritos por corteza y miga, y posibilidad de reservar y pasar a buscar. Idea aplicada: encargo de pan de pascua con hora de retiro y precio claro.
- Búsqueda de panaderías de masa madre en Valdivia y de agencias web chilenas (Clutch, 2x3.cl): salieron directorios y tiendas grandes, sin sitios propios útiles para observar. No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a panadería, cafetería, barbería y sushi. Sin rediseño mayor hoy: el carrusel, los filtros y la cinta de rubros siguen como estaban. 67 KB (límite 90 KB).

### Demos tocadas (4)
- `panaderia/` (Horno Pellín): sección «Pan de pascua para el 24» con hora de retiro, cantidad, total y encargo por WhatsApp; una foto nueva.
- `cafeteria/` (Grano & Calma): «Cuánto café y cuánta agua», guía para preparar en casa (V60, prensa, moka, espresso) según tazas; banda con foto del tostador.
- `barberia/` (Tricahue): «Cómo pedir tu corte», cinco estilos con explicación y la frase para decírsela al barbero.
- `sushi/` (Kaiyō): «Qué llegó esta semana», pizarra de pescados con origen y día de llegada, y un aviso que cambia según el día.
- No regeneré capturas.

### Validación
Las cinco páginas tocadas (portafolio y cuatro demos) a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, sin desplazamiento horizontal, anclas válidas, una sola etiqueta `<main>` y aviso en las demos. Probé cada función nueva y vi capturas a 390 px. Las demás páginas no cambiaron. Todas las páginas siguen bajo 60 KB.

### Sugerencias para René
- Precios, cupos, horarios y días de llegada del pescado son inventados para la demo; cambia lo que no calce con tu estilo.
- La sección de pan de pascua tiene fechas de Navidad: conviene retirarla después del 24.
- Pendiente: rediseño más atrevido del portafolio y del currículum; teléfono o LinkedIn y logros medibles para el currículum.
- Hay varias solicitudes abiertas (#78 a #84 y esta). Basta con revisar y fusionar esta, y cerrar las otras.

## 2026-12-22 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #83 (`claude/mejora-2026-12-21`), que contiene #78 a #82. Fusionando esta se incorpora todo lo anterior.

### Referencias de competencia
- Nota de El Mostrador sobre helados con sabores chilenos: los sabores se presentan con ingredientes y orígenes concretos y con carta de temporada. Idea aplicada: marcar en la heladería la temporada que corre hoy.
- Búsqueda de termas de Los Ríos (guías de turismo y notas): no encontré sitios propios útiles; se refuerza avisar con franqueza qué llevar. No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a termas, hostal, heladería y fotografía. Sin rediseño mayor hoy. 67 KB (límite 90 KB).

### Demos tocadas (4)
- `termas/`: «Tu bolso en seis cosas», lista para marcar con barra de avance.
- `hostal/`: «Instrucciones para quien te espera», mensaje con dirección, recepción y desayuno y botón para copiarlo.
- `heladeria/`: la temporada del mes corriente se resalta con «ahora» (se arregló un vacío: noviembre no estaba en ninguna temporada; ahora «Septiembre a noviembre»).
- `fotografia/`: «Qué ponerte el día de la sesión», consejos de vestuario por tipo de sesión.
- No regeneré capturas ni agregué fotos.

### Validación
Las 25 páginas a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, sin 404 locales, sin desplazamiento horizontal, anclas válidas, una sola etiqueta `<main>` y aviso en las demos. Probé cada función nueva.

### Sugerencias para René
- Hay varias solicitudes abiertas (#78 a #83 y esta). Basta con revisar y fusionar esta, y cerrar las otras.
- Los consejos de vestuario y del bolso son de sentido común; ajústalos a tu estilo.
- Pendiente: rediseño más atrevido del portafolio y del currículum; teléfono o LinkedIn y logros medibles para el currículum.

## 2026-12-21 (mejora diaria)

Parte desde la rama de la solicitud abierta #82 (`claude/mejora-2026-12-20`), que contiene #78, #79, #80 y #81. Fusionando esta se incorpora todo lo anterior.

### Referencias de competencia
- Guía de portafolios para diseñadores web freelance (alexberman.com): mostrar pocos casos bien contados, llamados a la acción concretos y pensar primero en el celular.
- Selección de portafolios de Colorlib: varios muestran sus sitios funcionando o en video en la primera pantalla. Idea aplicada: dejar probar las demos dentro del portafolio.
- Busqué viveros y talleres de velas del sur, pero no encontré sitios propios útiles (salieron tiendas grandes y notas). No se copió texto, imágenes ni código.

### Currículum
- El mapa 2007 a hoy ahora es clicable (también con teclado): cada barra lleva al cargo y lo destaca.
- Botones para destacar la experiencia por área (cultura y educación, tecnología, administración). Atenúan, no ocultan. La clasificación de cada cargo la hice yo: revísala.
- Texto, secciones, enlaces y datos sin cambios. La impresión A4 sigue en 4 páginas. 60 KB.

### Portafolio
- Nueva sección «Pruébalo en vivo»: ocho demos funcionando dentro de un teléfono o una pantalla de computador, con selector por rubro. Cargan solo al llegar a la sección. 67 KB.
- «Mejorada hoy» pasa a plantas, velas, contable y yoga.

### Demos tocadas (4)
- `plantas/`: se muda a Valdivia; calculadora de reparto por comuna (día y costo, salta feriados fijos); se quitaron las cifras «+3.200 plantas, 4,9 estrellas»; una foto más.
- `velas/`: se muda a Valdivia; sección «Sábados de taller» con fechas, cupos y total; las opiniones quedan marcadas como ejemplo y se quitó «+1.400 clientas»; dos fotos.
- `yoga/`: «Sábados a la orilla del lago» (verano 2027) con fechas reservables y foto de un lago patagónico chileno.
- `contable/`: cuenta regresiva a cada vencimiento, recordatorio mensual descargable para el calendario (.ics) y banda con foto.
- No regeneré capturas.

### Validación
Las 25 páginas a 320, 390 y 1440 px: sin errores de JavaScript, sin 404 locales, sin desplazamiento horizontal, anclas válidas, una sola etiqueta `<main>` y aviso en las demos. Probé las funciones nuevas con una imagen de prueba en lugar de las fotos.

### Sugerencias para René
- Hay varias solicitudes abiertas sin fusionar (#78 a #82 y esta). Basta con revisar y fusionar esta, y cerrar las otras.
- No pude ver las fotos reales desde el entorno: revisa que carguen y no desentonen.
- Precios, fechas y comunas nuevas son ficticios; ajústalos si algo suena irreal.
- Pendiente: teléfono o LinkedIn y logros medibles para el currículum.


## 2026-12-20 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #81 (`claude/mejora-2026-12-19`), que contiene #78, #79 y #80; esta solicitud depende de las cuatro hasta que se fusionen.

### Referencias de competencia
- Búsqueda de agencias de diseño web para pymes en Chile (resultados de 2x3.cl, Clutch, Wix Partners): casi todas se presentan con listas de servicios genéricas. No pude abrir la página de 2x3.cl (error del sitio), así que no hay más observaciones que esa. Refuerza mostrar proyectos concretos, con precio y plazo.
- Búsqueda de panaderías artesanales en el sur (para la demo de panadería): sin sitio propio claro; la información está en notas de prensa y directorios. No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a madera (Mañío), navidad, centro cultural y cabañas. Sin rediseño mayor hoy.

### Demos tocadas (4)
- `cabanas/`, `navidad/`, `madera/`, `centro-cultural/`: banda ancha con foto real y pie de foto concreto (estufa a leña en cabaña, luces cálidas, virutas en el mesón, manos en un torno de greda), con zoom suave, `prefers-reduced-motion` y `onerror` que quita la banda si la imagen no carga. Registradas en `demos/CREDITOS.md`. No regeneré capturas.

### Sugerencias para René
- No pude ver las fotos reales desde el entorno: revisa que carguen y que no desentonen (ninguna es confirmadamente del sur de Chile).
- Pendiente: rediseño más atrevido del portafolio y del currículum; teléfono o LinkedIn y logros medibles para el currículum.

## 2026-12-19 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #80 (`claude/mejora-2026-12-18`), que contiene la #79 y la #78; esta solicitud depende de las tres hasta que se fusionen.

### Referencias de competencia
- Página de Mapu Expediciones y otras agencias en Interpatagonia (Lago Ranco): solo listan agencias con botones de WhatsApp y llamada, sin precios ni duraciones. Aprendizaje: dejar precio, duración y horario a la vista es una ventaja clara de nuestras demos.
- Página de la fábrica Kunstmann en Welcome Chile: relato de tour y degustación en orden, sin horarios ni precios. Refuerza mantener el horario del tour y el precio del growler visibles.
- No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy (ya tiene numerales, línea de tiempo, cinta y menú con sección activa).

### Portafolio
- La insignia «Mejorada hoy» pasa a la cervecería, el kayak, el taller y la ferretería. Sin rediseño mayor hoy (carrusel, filtros y tarjetas ya existentes).

### Demos tocadas (4)
- `ferreteria/`, `taller/`, `kayak/`, `cerveceria/`: una banda ancha nueva con foto real y pie de foto concreto (herramientas en tablero de madera, taller con dos vehículos, kayak en lago calmo, dos vasos de cerveza sobre mesa de madera), con zoom suave, `prefers-reduced-motion` y `onerror` que quita la banda si la imagen no carga. Registradas en `demos/CREDITOS.md`. No regeneré capturas.

### Validación
Las 25 páginas HTML a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, sin desplazamiento horizontal, anclas válidas, una sola etiqueta `<main>`, aviso de datos ficticios en cada demo y pesos bajo el límite. Vi una captura de la banda (ferretería) con imagen de prueba.

### Sugerencias para René
- No pude ver las fotos reales desde el entorno: revisa que carguen y no desentonen (la de kayak no es de Chile).
- Pendiente: rediseño más atrevido del portafolio y del currículum; teléfono o LinkedIn y logros medibles para el currículum.

## 2026-12-18 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #79 (`claude/mejora-2026-12-17`), que a su vez contiene la #78; esta solicitud depende de ambas hasta que se fusionen.

### Referencias de competencia
- Artículo de precios de diseñadores web en 2x3.cl: rango de precios visible cerca del inicio, llamado «Solicitar cotizaciones» repetido al inicio, medio y final, tono didáctico y tranquilizador en tú. Refuerza lo que ya hace el portafolio (precios claros y contacto repetido).
- Selección de portafolios de Shopify: animaciones sutiles en tarjetas, color atrevido, recorrido corto hasta contacto y estudios de caso con contexto. Idea pendiente: pequeños «casos» por demo (problema, solución).
- No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a Nori (sushi), la veterinaria, el gimnasio y la tienda de mascotas. Sin rediseño mayor hoy (63 KB, bajo el límite de 90 KB).

### Demos tocadas (4)
- `sushi/`, `veterinaria/`, `gimnasio/`, `mascotas/`: una foto real nueva en cada una (tabla de sushi sobre madera, gatito en control, fila de máquinas guiadas, perro con la correa listo para salir), con pie de foto concreto y `onerror` que oculta la banda si la imagen no carga. Registradas en `demos/CREDITOS.md`. No regeneré capturas.
- Elegí estas porque tenían la menor cantidad de fotos (cabañas, centro cultural, kayak y navidad ya tienen entre 5 y 16).

### Validación
Las 25 páginas HTML a 320, 390 y 1440 px con recursos externos bloqueados: sin 404 locales, sin errores de JavaScript, sin desplazamiento horizontal, anclas válidas, una sola etiqueta `<main>` y aviso de datos ficticios en cada demo. Vi una captura de la banda de veterinaria con imagen de prueba. Todas las demos tocadas pesan menos de 60 KB.

### Sugerencias para René
- No pude ver las fotos reales desde el entorno: revisa que carguen y que no desentonen.
- Las fotos de veterinaria y gimnasio no son de Chile (solo ambiente).
- Pendiente: rediseño más atrevido del portafolio y del currículum; teléfono o LinkedIn y logros medibles para el currículum.

## 2026-12-17 (mejora diaria)

Parte desde la rama de la solicitud abierta #78 (`claude/mejora-2026-12-16`); esta solicitud depende de ella hasta que se fusione.

### Referencias de competencia
- Selección de portafolios de diseño web (artículo de Elementor con 12 ejemplos): numerales y tipografía grandes, color de marca atrevido, animaciones con propósito, estudios de caso y contacto simple. Idea aplicada: numerales de sección grandes con degradé y microinteracciones en el currículum.
- Nota sobre heladerías chilenas (El Mostrador): sabores presentados con origen concreto (fruta de un valle, receta de casa) y tono cálido. Idea para Maqui: nombrar el origen de cada sabor.
- No se copió texto, imágenes ni código.

### Currículum
- Numerales de sección grandes con degradé (reemplazan la píldora roja diminuta), con línea de acento que se alarga al pasar el cursor.
- Cargo actual de la línea de tiempo con pulso suave; banda de color tenue en Competencias; las chips y tarjetas de formación se levantan al pasar el cursor. Todo con `prefers-reduced-motion` y solo en pantalla (la impresión A4 no cambia). Contenido y enlaces intactos. Pesa 57,7 KB (límite 90 KB).

### Portafolio
- La insignia «Mejorada hoy» pasa a Maqui, Radal, Vapor Sur y Cuarto Claro. Sin rediseño mayor hoy.

### Demos tocadas (4)
- `heladeria/`, `hostal/`, `termas/`, `fotografia/`: tercera foto real en la galería (cono de helado, cocina de uso común, tina de madera en el bosque, equipo fotográfico sobre mesa de madera), pies de foto en todas las fotos y efecto de zoom suave. Las fotos de termas y fotografía son referenciales. Quedan en 3 columnas. Registradas en `demos/CREDITOS.md`.
- No regeneré capturas.

### Validación
Las 25 páginas HTML a 320, 390 y 1440 px con recursos externos bloqueados: sin 404 locales, sin errores de JavaScript, sin desplazamiento horizontal, anclas válidas, una sola etiqueta `<main>` y aviso de datos ficticios en cada demo. Vi capturas del currículum; la galería de Maqui con imágenes bloqueadas muestra solo los pies de foto.

### Sugerencias para René
- Las fotos de termas y fotografía no son de Chile; revisa que no desentonen.
- Pendiente: rediseño más atrevido del portafolio; teléfono o LinkedIn y logros medibles para el currículum.

## 2026-12-16 (mejora diaria, jornada breve)

Parte desde `main` (no había solicitudes abiertas).

### Referencias de competencia
Hoy no revisé sitios de referencia; usé la jornada para conseguir fotos verificadas de Unsplash. No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy.

### Portafolio
Sin rediseño hoy.

### Demos tocadas (4)
- `cafeteria/`, `gimnasio/`, `barberia/`, `panaderia/`: banda con foto real antes de las preguntas frecuentes (cafetera V60, sala con máquinas, sillones de barbero, hogazas en rejilla), con pie de foto y `onerror` que oculta la banda si la imagen no carga.
- Fotos registradas en `demos/CREDITOS.md`. No regeneré capturas.

### Validación
Las 4 demos a 320, 390 y 1440 px con imágenes externas bloqueadas: sin errores de JavaScript, sin desplazamiento horizontal, una sola etiqueta `<main>` y aviso de datos ficticios presente. No vi capturas ni validé el resto de las páginas. Todas bajo 50 KB.

### Sugerencias para René
- Pendiente: rediseño más atrevido del currículum y del portafolio; teléfono o LinkedIn y logros medibles para el currículum.
- Revisa que las fotos nuevas carguen (no pude verlas desde el entorno).

## 2026-12-15 (mejora diaria, jornada breve)

Parte desde `main` (no había solicitudes abiertas; la #76 y anteriores ya están fusionadas).

### Referencias de competencia
Hoy no revisé sitios de referencia: dediqué la jornada a conseguir fotos verificadas. Sin copiar texto, imágenes ni código.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a Plantas, Velas, Yoga y Contable. Sin rediseño hoy.

### Demos tocadas (4)
- `plantas/` (Raíz Verde): banda con 2 fotos de invernadero; pregunta nueva sobre visitar el invernadero.
- `velas/`: banda con foto de mechas mojadas en cera de abeja; pregunta nueva sobre si son hechas a mano.
- `contable/`: tercera foto (escritorio con calculadora) en la galería; pregunta nueva sobre la primera reunión sin costo.
- `yoga/`: pregunta nueva (estacionamiento y bicicletas).
- Fotos enlazadas directo desde Unsplash con `onerror` que las oculta; registradas en `demos/CREDITOS.md`. No regeneré capturas.

### Validación
Portafolio y las 4 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, sin desplazamiento horizontal y una sola etiqueta `<main>`. No vi capturas ni validé todas las páginas. Todas bajo 53 KB.

### Sugerencias para René
- Los datos de las preguntas nuevas son ejemplos ficticios. Revisa que las fotos nuevas carguen (no pude verlas con la red bloqueada).
- Pendiente: rediseño más atrevido del currículum y del portafolio; teléfono o LinkedIn y logros medibles; fotos en barbería y gimnasio.

## 2026-12-14 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #75 (`claude/mejora-2026-12-13`), que depende de la #74 y anteriores (#65 a #74); esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Ferreterías en Río Bueno y Los Ríos: la búsqueda solo devolvió directorios (Mercantil, Yapo) y tiendas grandes, sin sitios propios que comparar. Idea aplicada: preguntas prácticas de mesón (medios de pago, pintura al color con muestra).
- No pude revisar portafolios de agencias en profundidad hoy. No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a Centro cultural, Ferretería, Mascotas y Sushi. Sin rediseño hoy. Pesa 63 KB (límite 90 KB).

### Demos tocadas (4)
- `centro-cultural/`: 2 preguntas nuevas (inscripción a talleres, arriendo de sala).
- `ferreteria/`: 2 preguntas nuevas (medios de pago, pintura al color). Pesa 56 KB (límite 60 KB).
- `mascotas/`: 2 preguntas nuevas (cómo pagar, qué pasa si no le gusta).
- `sushi/`: 2 preguntas nuevas (opciones veganas, mejor hora para ir sin esperar; coherente con el horario martes a sábado).
- Sin fotos nuevas ni capturas regeneradas.

### Validación
Portafolio y las 4 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, sin desplazamiento horizontal y una sola etiqueta `<main>`. No vi capturas.

### Sugerencias para René
- Plazos, medios de pago y condiciones de las preguntas nuevas son ejemplos ficticios.
- La ferretería está cerca del límite de 60 KB: conviene aligerarla antes de agregarle más.
- Pendiente: rediseño más atrevido del currículum; teléfono o LinkedIn y logros medibles; fotos adicionales en barbería y gimnasio.

## 2026-12-13 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #74 (`claude/mejora-2026-12-12`), que depende de la #73 y anteriores; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Barberías en Valdivia: la búsqueda solo devolvió agendadores (Fresha, AgendaPro), sin sitios propios que comparar. Idea aplicada: responder lo práctico (productos para la casa, dónde estacionar en hora punta).
- Portafolio de servicios web en 2x3.cl (visto otros días): precios y pasos visibles. No se copió texto, imágenes ni código. No pude revisar portafolios de agencias en profundidad.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a Barbería, Cafetería, Gimnasio y Panadería. Sin rediseño hoy (carrusel, filtros, tarjetas inclinables y secciones ya existen). Pesa 63 KB (límite 90 KB).

### Demos tocadas (4)
- `barberia/` (Tricahue): 2 preguntas nuevas (productos para casa, estacionamiento).
- `cafeteria/` (Grano & Calma): 2 preguntas nuevas (grupos de trabajo, filtrado a elección).
- `gimnasio/`: 2 preguntas nuevas (descuento estudiante, cambio de plan).
- `panaderia/`: 2 preguntas nuevas (ver el amasado, retiro después del cierre). Descarté una de despacho por contradecir otra pregunta existente.
- Sin fotos nuevas ni capturas regeneradas.

### Validación
Portafolio y las 4 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, sin desplazamiento horizontal, una sola etiqueta `<main>`, anclas válidas y aviso de datos ficticios en las demos. No vi capturas. Demos bajo 48 KB.

### Sugerencias para René
- Precios, plazos y condiciones de las preguntas nuevas son ejemplos ficticios.
- Pendiente: rediseño más atrevido del currículum; teléfono o LinkedIn y logros medibles; fotos adicionales en barbería y gimnasio.

## 2026-12-12 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #73 (`claude/mejora-2026-12-11`), que depende de la #72, #71, #70, #69, #68, #67, #66 y #65; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Clínicas veterinarias en Valdivia y Los Ríos: la búsqueda solo devolvió directorios y agendadores (AgendaPro, Mercantil), sin sitios propios que comparar. Idea aplicada: mostrar lo que se mira en cada control (la boca) y ofrecer presupuesto por escrito antes de un procedimiento.
- Ficha de un servicio de portafolio web en 2x3.cl (visto en días anteriores): precios, plazos y pasos visibles. Sin copiar texto, imágenes ni código. No pude revisar portafolios de agencias en profundidad hoy.

### Currículum
- Sello circular giratorio «Valdivia · Los Ríos · Web y soporte TI» con monograma RC sobre la ficha del cargo actual (decorativo, oculto en impresión y con `prefers-reduced-motion`).
- Las tres cifras de la portada cuentan hasta su valor al aparecer (el texto final no cambia; sin animación si se pide menos movimiento). Contenido, enlaces y versión A4 intactos. Pesa 56 KB (límite 90 KB).

### Portafolio
- La insignia «Mejorada hoy» pasa a Veterinaria, Navidad, Taller y Madera. Sin rediseño hoy (el carrusel, los filtros y las secciones ya existen). Pesa 63 KB (límite 90 KB).

### Demos tocadas (4)
- `veterinaria/` (Weñi): banda con foto de una revisión dental antes de las preguntas; 2 preguntas nuevas (limpieza dental con anestesia y ayuno, ficha para segunda opinión).
- `navidad/` (Estrella Austral): 2 preguntas nuevas (cuánto demora la instalación, consumo de las luces LED).
- `taller/` (Newen): 2 preguntas nuevas (autos con más de diez años, ver el auto durante la reparación).
- `madera/` (Mañío): 2 preguntas nuevas (ver las maderas antes de elegir, reparación de muebles ajenos).
- Foto nueva solo en veterinaria, registrada en `demos/CREDITOS.md` (enlace directo, con `onerror` que oculta la banda). No regeneré capturas.

### Validación
Currículum, portafolio y las 4 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, sin 404 locales, sin desplazamiento horizontal, una sola etiqueta `<main>`, anclas válidas y aviso de datos ficticios en las demos. Vi la captura del currículum; no revisé capturas de las demos ni las 25 páginas. Demos bajo 56 KB.

### Sugerencias para René
- Plazos, tiempos y condiciones de las preguntas nuevas son ejemplos ficticios.
- Revisa que la foto de la veterinaria cargue (no pude verla con la red bloqueada).
- Pendiente: rediseño más atrevido del portafolio; teléfono o LinkedIn y logros medibles en el currículum; fotos en demos que aún tienen pocas (yoga, contable, barbería).

## 2026-12-11 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #72 (`claude/mejora-2026-12-10`), que depende de la #71, #70, #69, #68, #67, #66 y #65; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Hostales en Valdivia: la búsqueda solo devolvió agregadores (Kayak, Hotels.com, Expedia, Airbnb), sin sitios propios que comparar. Idea aplicada: responder lo práctico que preocupa en el sur (ropa mojada por la lluvia, pieza para una persona sola).
- Ficha de un servicio de diseño web en 2x3.cl: estructura clara (descripción, precios, plazos, pasos para contratar) y llamados a la acción directos («Reservar», «Enviar mensaje»). Idea: mantener visibles precios y pasos en el portafolio. No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a Termas, Hostal, Heladería y Fotografía. Sin rediseño hoy. Pesa 63 KB (límite 90 KB).

### Demos tocadas (4)
- `termas/`: 2 preguntas nuevas (cuánto dura el turno, ir solo o en grupo).
- `hostal/`: se corrigió una contradicción (el desayuno decía 7:30 a 10:30 en una parte y 8:00 a 10:00 en una pregunta; ahora ambas dicen 7:30 a 10:30); 2 preguntas nuevas (pieza individual, secar ropa mojada).
- `heladeria/`: 2 preguntas nuevas (probar sabores, atención con lluvia; coherente con el horario: lunes cerrado).
- `fotografia/`: 2 preguntas nuevas (visitar el estudio, fotos sin editar).
- Sin fotos nuevas hoy: estas cuatro ya tienen fotos de Unsplash. No regeneré capturas.

### Validación
Portafolio y las 4 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, desplazamiento horizontal ni problemas de `<main>`; aviso de datos ficticios presente en las demos. No vi capturas ni revisé las 25 páginas. Demos bajo 50 KB.

### Sugerencias para René
- Plazos, cobros y políticas de las preguntas nuevas son ejemplos ficticios.
- Pendiente: rediseño más atrevido del currículum y del portafolio; teléfono o LinkedIn y logros medibles en el currículum.

## 2026-12-10 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #71 (`claude/mejora-2026-12-09`), que depende de la #70, #69, #68, #67, #66 y #65; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Viveros y plantas de interior en Los Ríos: la búsqueda devolvió solo avisos clasificados, directorios y grandes tiendas, sin sitios propios que comparar. Idea aplicada: responder dudas reales de quien compra una planta (poca luz, qué hacer en vacaciones). No se copió texto, imágenes ni código. No revisé portafolios de agencias hoy.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a Plantas, Yoga, Velas y Contable. Sin rediseño hoy. Pesa 63 KB (límite 90 KB).

### Demos tocadas (4)
- `plantas/`: banda con foto de una planta iluminada por la ventana antes de las preguntas; 2 preguntas nuevas (poca luz, vacaciones).
- `yoga/`: 2 preguntas nuevas (cuántas veces por semana, comer antes de la clase).
- `velas/`: 2 preguntas nuevas (apagar sin humo, uso en dormitorio o baño).
- `contable/`: 2 preguntas nuevas (tiempo de respuesta, empezar sin ventas).
- Foto en `demos/CREDITOS.md`. No regeneré capturas.

### Validación
Portafolio y las 4 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, desplazamiento horizontal ni problemas de `<main>`, aviso de datos ficticios presente. No vi capturas ni revisé las 25 páginas. Demos bajo 56 KB.

### Sugerencias para René
- Revisa que la foto de plantas cargue (no pude verla); si falla, la banda se oculta sola.
- Plazos y condiciones de las preguntas nuevas son ejemplos ficticios.
- Pendiente: rediseño más atrevido del currículum y del portafolio; teléfono o LinkedIn y logros medibles en el currículum; fotos en las demos que aún no las tienen.

## 2026-12-09 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #70 (`claude/mejora-2026-12-08`), que depende de la #69, #68, #67, #66 y #65; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Cabañas de Pucón y Villarrica: la búsqueda solo devolvió agregadores (Airbnb, Booking, Interpatagonia), sin sitios propios que comparar. Idea aplicada: responder lo práctico que se pregunta antes de reservar (hora de salida, mínimo de noches, qué pasa si llegas tarde). No se copió texto, imágenes ni código. No revisé portafolios de agencias hoy.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a Sushi, Cabañas, Kayak y Cervecería. Sin rediseño hoy (el carrusel y los filtros ya existen). Pesa 63 KB (límite 90 KB).

### Demos tocadas (4)
- `sushi/`: 2 preguntas nuevas (celebraciones y cumpleaños, qué pasa si no puedes ir a un omakase reservado).
- `cabanas/`: 2 preguntas nuevas (hora de salida, mínimo de noches).
- `kayak/`: banda con foto de un kayak rojo en aguas calmas antes de las preguntas; 2 preguntas nuevas (llegar tarde, mañana o tarde).
- `cerveceria/`: 2 preguntas nuevas (latas para regalar o viajar, cada cuánto sale una cerveza nueva).
- Foto en `demos/CREDITOS.md`. No regeneré capturas.

### Validación
Portafolio y las 4 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, desplazamiento horizontal ni problemas de `<main>`. No vi capturas ni revisé las 25 páginas. Demos bajo 56 KB.

### Sugerencias para René
- Revisa que la foto del kayak cargue (no pude verla); si falla, la banda se oculta sola.
- Plazos, cobros y políticas de las preguntas nuevas son ejemplos ficticios.
- Pendiente: rediseño más atrevido del currículum y del portafolio; teléfono o LinkedIn y logros medibles en el currículum; fotos en las demos que aún no las tienen.

## 2026-12-08 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #69 (`claude/mejora-2026-12-07`), que depende de la #68, #67, #66 y #65; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Panaderías de masa madre en Chile: la búsqueda devolvió notas de prensa, un supermercado y repositorios académicos, no sitios propios de panaderías del sur. Idea aplicada: avisar con franqueza qué pasa con el pan que sobra y a qué hora sale cada horneada. No se copió texto, imágenes ni código. No revisé portafolios de agencias hoy.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a Barbería, Gimnasio, Cafetería y Panadería. Sin rediseño hoy.

### Demos tocadas (4 + 1 arreglo)
- `panaderia/`: 2 preguntas nuevas (pan del día anterior a mitad de precio desde las 17:00, horarios de horneada de las empanadas).
- `gimnasio/`: 2 preguntas nuevas (cómo se paga el plan, reserva de clases con cupos de 16).
- `cafeteria/`: 2 preguntas nuevas (leche sin lactosa, medios de pago).
- `barberia/`: 2 preguntas nuevas (domingos y feriados, cómo cancelar o cambiar la hora).
- `velas/` (arreglo): se quitó una contradicción (una pregunta decía 220 g = 50 horas y otra 200 g = 40–45 horas) y una pregunta repetida sobre cortar la mecha, que se fusionó con la del vaso ennegrecido; pregunta nueva sobre regalos con fecha.
- Sin fotos nuevas ni capturas regeneradas hoy.

### Validación
Revisión de HTML y conteo de preguntas; las páginas editadas solo recibieron texto y una insignia. No hice captura a ojo.

### Sugerencias para René
- Horarios, precios y condiciones de las preguntas nuevas son ejemplos ficticios; ajústalos si algún cliente real se parece.
- Pendiente: rediseño más atrevido del currículum y del portafolio; teléfono o LinkedIn y logros medibles en el currículum; fotos en las demos que aún no las tienen.

## 2026-12-07 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #68 (`claude/mejora-2026-12-06`), que depende de la #67, #66 y #65; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- No revisé sitios de referencia hoy: las búsquedas se dedicaron a obtener fotos verificadas. Sin ideas nuevas que anotar.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a Ferretería, Madera, Centro cultural y Mascotas. Sin rediseño hoy (ya tiene carrusel, filtros, búsqueda, tarjetas con efecto, servicios, proceso y contacto). Pesa 63 KB (límite 90 KB).

### Demos tocadas (4)
- `ferreteria/`: se corrigió una contradicción (una pregunta decía despacho gratis sobre $25.000; el pedido lo da gratis desde $60.000); respuestas de despacho rural y corte de madera más concretas; pregunta nueva sobre factura.
- `madera/`: se quitó una pregunta repetida sobre envíos fuera de la región (quedó una, más completa); aclarado el plazo de una mesa a medida frente al de las piezas del armador; banda con foto de una casa de madera entre árboles.
- `centro-cultural/`: se fusionaron dos preguntas repetidas sobre niños y sobre fotos; banda con foto de una sala de exposición.
- `mascotas/`: 2 preguntas nuevas (qué día llega el pedido, bocaditos para cachorros); banda con foto de un perro y su dueño junto a un lago.
- Fotos registradas en `demos/CREDITOS.md`. No regeneré capturas.

### Validación
Las 25 páginas a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, desplazamiento horizontal ni problemas de `<main>` o aviso de datos ficticios. No vi capturas a ojo; las fotos nuevas se ocultan solas si no cargan.

### Sugerencias para René
- Revisa que las tres fotos nuevas carguen y te gusten; la del perro está tomada en Japón (lago), cámbiala si prefieres un paisaje del sur.
- Plazos, precios y condiciones de las preguntas son ejemplos ficticios.
- Pendiente: teléfono o LinkedIn y logros medibles en el currículum, y un rediseño más atrevido del currículum.

## 2026-12-06 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #67 (`claude/mejora-2026-12-05`), que depende de la #66 y la #65; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Termas del sur de Chile: la búsqueda devolvió notas de prensa y guías de viaje (Meteored, La Tercera, chile.travel), no sitios propios. Idea aplicada: avisar con franqueza lo que la gente pregunta antes de ir (señal de celular, repetir turno). No se copió texto, imágenes ni código. No revisé portafolios de agencias hoy.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a Termas, Hostal, Heladería y Fotografía. Sin rediseño hoy. Pesa 63 KB (límite 90 KB).

### Demos tocadas (4)
- `termas/`: 2 preguntas nuevas (señal de celular, quedarse más de un turno).
- `hostal/`: 2 preguntas nuevas (desayuno, cómo llegar desde el terminal).
- `heladeria/`: 2 preguntas nuevas (helado para llevar en verano, conos sin gluten).
- `fotografia/`: 2 preguntas nuevas (mascotas y familiares, abono y pago).
- Sin fotos nuevas hoy; no regeneré capturas.

### Validación
Las 25 páginas a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, desplazamiento horizontal ni problemas de `<main>` o aviso de datos ficticios. No vi capturas a ojo.

### Sugerencias para René
- Plazos, precios y condiciones de las preguntas son ejemplos ficticios.
- Pendiente: teléfono o LinkedIn y logros medibles en el currículum, rediseño más atrevido del portafolio y del currículum, y fotos en centro-cultural y mascotas.

## 2026-12-05 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #66 (`claude/mejora-2026-12-04`), que a su vez depende de la #65; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Panaderías artesanales: la búsqueda en Valdivia devolvió formularios y avisos de empleo; usé como referencia una nota de La Tercera sobre una panadería de barrio de Santiago. Idea aplicada: datos prácticos de retiro (hasta qué hora guardan el pedido, cuándo hay menos fila) y tono cálido y concreto. No se copió texto, imágenes ni código. No revisé portafolios de agencias hoy.

### Currículum
- El menú de secciones, que desaparecía en móvil, ahora es una franja de botones deslizable bajo la barra superior (con la sección activa resaltada). El contenido no cambió; la versión impresa A4 queda igual (el menú se oculta al imprimir). Pesa 54 KB (límite 90 KB).

### Portafolio
- La insignia «Mejorada hoy» pasa a Panadería, Velas, Gimnasio y Barbería. Sin rediseño hoy. Pesa 63 KB.

### Demos tocadas (4)
- `panaderia/`: se fusionaron dos preguntas repetidas sobre anticipación; 2 preguntas nuevas (retiro tardío, mejor hora para ir).
- `velas/`: se quitó una pregunta que repetía lo de reciclar el vaso; 2 nuevas (duración de la vela, cómo cortar la mecha); banda con foto de una vela sobre mesa de madera antes de las preguntas.
- `gimnasio/`: se quitaron dos preguntas duplicadas que se contradecían (estacionamiento de 20 vs 14 cupos, congelar plan dos veces); 2 nuevas (toalla y candado, cómo darse de baja).
- `barberia/`: 2 preguntas nuevas (hora para dos personas, atraso).
- Foto de velas en `demos/CREDITOS.md`. No regeneré capturas.

### Validación
Las 25 páginas a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, desplazamiento horizontal, anclas rotas ni problemas de `<main>` o aviso de datos ficticios. Vi la captura del currículum a 390 px; no vi capturas de las demos.

### Sugerencias para René
- Revisa que la foto de velas cargue (no la pude ver); si falla, se oculta sola.
- Horarios, duraciones y plazos de las preguntas son ejemplos ficticios.
- Pendiente: teléfono o LinkedIn y logros medibles en el currículum, rediseño del portafolio, y fotos en centro-cultural y mascotas.

## 2026-12-04 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #65 (`claude/mejora-2026-12-03`); esta solicitud depende de ella hasta que se fusione.

### Referencias de competencia
- Talleres mecánicos de Valdivia: la búsqueda devolvió solo directorios (Mercantil, 2x3, Autocosmos) y artículos, ningún sitio propio que comparar. Idea aplicada de lo que suele preguntar la gente: garantía concreta y poder ver la pieza cambiada. No se copió texto, imágenes ni código. No revisé referencias de portafolios de agencias hoy.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a Taller, Navidad, Mascotas y Centro Cultural. Sin rediseño hoy. Pesa 63 KB (límite 90 KB).

### Demos tocadas (4)
- `taller/`: banda con foto de un muro de herramientas antes de las preguntas; 2 preguntas nuevas (garantía del trabajo, ver el desarme).
- `navidad/`: foto de un adorno de madera sobre las preguntas; 2 preguntas nuevas (departamentos chicos, luz que se apaga).
- `mascotas/`: 2 preguntas nuevas (azúcar y sal, gatos).
- `centro-cultural/`: 2 preguntas nuevas (fotos en sala, niños pequeños). Sin foto nueva: no pude abrir más páginas de Unsplash.
- Fotos en `demos/CREDITOS.md`. No regeneré capturas.

### Validación
Las 25 páginas a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, desplazamiento horizontal, anclas rotas ni problemas de `<main>` o aviso de datos ficticios. Peso dentro de los límites. No vi capturas a ojo.

### Sugerencias para René
- Revisa que las fotos de taller y navidad carguen (no pude verlas); si fallan, se ocultan solas.
- Garantías, plazos y horarios de las preguntas son ejemplos ficticios.
- Pendiente: mejoras al currículum (teléfono o LinkedIn, logros medibles), rediseño del portafolio y fotos en centro-cultural y mascotas.

## 2026-12-03 (mejora diaria, jornada breve)

Parte desde `main` (no había solicitudes abiertas de ramas `claude/...`).

### Referencias de competencia
- Cabañas de Pucón y Villarrica: la búsqueda devolvió sobre todo agregadores (Booking, Airbnb); revisé el listado de Interpatagonia. Idea aplicada: datos prácticos primero (qué llevar, dónde comprar, estacionamiento) y tono directo, de tú. No se copió texto, imágenes ni código. No revisé sitios de sushi, kayak ni cervecerías.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a Cabañas, Sushi, Kayak y Cervecería. Sin rediseño hoy; ya tiene carrusel, filtros, cifras y proceso. Pesa 63 KB (límite 90 KB).

### Demos tocadas (4)
- `sushi/`: se quitó una pregunta repetida (delivery aparecía dos veces); pregunta nueva sobre descorche; banda con foto de sushi sobre plato negro antes de las preguntas.
- `cabanas/`: se quitó una pregunta que repetía lo de leña y desayuno; 2 nuevas (sábanas y toallas, dónde comprar).
- `kayak/`: 2 preguntas nuevas (perro, estacionamiento).
- `cerveceria/`: 2 preguntas nuevas (comida, perros).
- Foto en `demos/CREDITOS.md`. No regeneré capturas.

### Validación
Las 25 páginas (portafolio, currículum y 23 demos) a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, desplazamiento horizontal ni problemas de `<main>` o aviso de datos ficticios. No revisé capturas a ojo. Demos bajo 56 KB.

### Sugerencias para René
- Revisa que la foto de sushi cargue (no pude verla); si falla, se oculta sola.
- Descorche, distancias, cupos y horarios son ejemplos ficticios.
- Pendiente: mejoras al currículum (teléfono o LinkedIn, logros medibles) y fotos en centro-cultural, navidad, mascotas y taller.

## 2026-12-02 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #63 (`claude/amigo-secreto-tolerante`); su único cambio es la página de amigo secreto en `propuestas/`. Esta solicitud depende de ella hasta que se fusione.

### Referencias de competencia
- Veterinarias de Valdivia y cabañas de Pucón/Futrono: la búsqueda solo devolvió agregadores (AgendaPro, Booking, Airbnb, Mercantil), sin sitios propios que comparar. Idea aplicada: lo que preguntan los clientes antes de ir (ayuno, quedarse en la sala, cartas del SII, devoluciones). No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a Weñi, Yoga, Contable y Plantas. Sin rediseño hoy.

### Demos tocadas (4)
- `veterinaria/` (Weñi): banda con foto de la camilla de consulta antes de las preguntas; 2 preguntas nuevas (ayuno, quedarse en la sala).
- `yoga/`: 2 preguntas nuevas (lluvia o corte de luz, clase de prueba con una amiga).
- `contable/`: 2 preguntas nuevas (carta del SII, traspaso desde otro contador).
- `plantas/`: 2 preguntas nuevas (plantas que llegan dañadas, maceta incluida o no).
- Foto en `demos/CREDITOS.md`. No regeneré capturas.

### Validación
Portafolio y las 4 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, desplazamiento horizontal ni problemas de `<main>` o aviso de datos ficticios. No vi capturas ni revisé las 25 páginas. Demos bajo 55 KB; portafolio 63 KB.

### Sugerencias para René
- Revisa que la foto de la veterinaria cargue (no pude verla); si falla, la banda se oculta sola.
- Hoy el entorno no me dejó abrir más páginas de Unsplash, por eso solo hay una foto nueva; quedan candidatas en CREDITOS.md.
- Plazos, políticas y datos de las preguntas son ejemplos ficticios.
- Pendiente: rediseño del portafolio, mejoras al currículum (teléfono o LinkedIn, logros medibles) y fotos en más demos.

## 2026-12-01 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #58 (`claude/mejora-2026-11-30`), que encadena la #57, #56, #55, #54 y #53; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Hoy solo busqué fotos en Unsplash (termas, ferretería, cafetería, velas); no revisé sitios de competencia. Las ideas de hoy salen de preguntas que reciben estos negocios (reservar, stock, cambios). No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy.

### Portafolio
- La insignia «Mejorada hoy» pasa a Vapor Sur, Lleuque, Grano & Calma y Luz de Cera. Pesa 63 KB (límite 90 KB). Sin rediseño hoy.

### Demos tocadas (4; las de más tiempo sin cambios)
- `termas/` (Vapor Sur): 3 preguntas nuevas (reservar, ir en invierno, bata y toalla).
- `ferreteria/` (Lleuque): foto de estantes en la galería (ahora 3) y 2 preguntas nuevas (stock y pedidos, traer la pieza vieja).
- `cafeteria/` (Grano & Calma): banda con foto de máquina de espresso antes del pastel del día; 2 preguntas nuevas (reservas, estacionamiento).
- `velas/` (Luz de Cera): 2 preguntas nuevas (cambios, reciclar vasos). Sin foto nueva: no pude confirmar que la candidata fuera de velas.
- Fotos en `demos/CREDITOS.md`. No regeneré capturas.

### Validación
Portafolio y las 4 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, desplazamiento horizontal ni problemas de `<main>` o aviso de datos ficticios. No vi capturas ni revisé las 25 páginas. Demos bajo 56 KB.

### Sugerencias para René
- Revisa que las 2 fotos nuevas carguen (no pude verlas); si fallan, se ocultan solas.
- Plazos de pedido, cupos y políticas de cambio son ejemplos ficticios.
- Pendiente: rediseño del portafolio, mejoras al currículum (teléfono o LinkedIn, logros medibles) y fotos en las demos que aún usan ilustraciones.

## 2026-11-30 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #57 (`claude/mejora-2026-11-29`), que encadena la #56, #55, #54 y #53; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Sushi, gimnasios y panaderías de Valdivia y el sur: la búsqueda solo devolvió agregadores (Wanderlog, Uber Eats, Wellhub, ClassPass) y notas de Santiago, sin sitios propios para comparar. Idea aplicada: lo que más preguntan estos negocios (alérgenos, estacionamiento, congelar el plan o el pan). No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy.

### Portafolio
- El carrusel, los filtros por rubro y las tarjetas con efectos ya existían; hoy solo moví la insignia «Mejorada hoy» a Kaiyō, Mañío, Horno Pellín y Forja. Pesa 63 KB (límite 90 KB).

### Demos tocadas (4; las de más tiempo sin cambios)
- `sushi/` (Kaiyō): sección «¿Algo que evitar?» con filtro de alérgenos (gluten, mariscos, sésamo, huevo, pescado crudo, soya) que lista los platos a consultar; 2 preguntas nuevas (delivery, opciones sin alcohol).
- `madera/` (Mañío): foto de herramientas de taller antes del proceso; 2 preguntas nuevas (despacho fuera de la región, rajaduras).
- `panaderia/` (Horno Pellín): foto de pan de masa madre antes de la carta; 3 preguntas nuevas (sin gluten, congelar, hora límite de encargo).
- `gimnasio/` (Forja): foto de la sala de fuerza en instalaciones; 2 preguntas nuevas (estacionamiento, congelar el plan).
- Fotos registradas en `demos/CREDITOS.md`. No regeneré capturas `demos/img/*.jpg`.

### Validación
Currículum, portafolio y las 4 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, desplazamiento horizontal ni problemas de `<main>` o aviso de datos ficticios. Probé el filtro de alérgenos y vi su captura. No revisé las 25 páginas. Demos bajo 47 KB.

### Sugerencias para René
- Revisa que las 3 fotos carguen: los identificadores salieron de las páginas de Unsplash, pero no pude ver las imágenes (la del gimnasio se verificó solo por su título). Si fallan, se ocultan solas.
- Datos de alérgenos, estacionamiento y congelamiento son ejemplos ficticios; con un cliente real hay que confirmarlos con la cocina o la administración.
- Pendiente: mejoras al currículum y más fotos de contexto en demos que aún usan ilustraciones.
- Currículum: sigue pendiente agregar teléfono o LinkedIn y logros medibles.

## 2026-11-29 (mejora diaria, jornada breve)

Parte desde la rama de la solicitud abierta #56 (`claude/mejora-2026-11-28`), que encadena la #55, #54 y #53; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Barberías de Valdivia (Fresha y AgendaPro): solo agregadores de reservas; muestran servicio, duración y precio. Ya lo tenemos. No encontré sitios propios para comparar.
- Heladerías, fotografía y talleres: sin referencias nuevas hoy. No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy.

### Portafolio
- Insignia «Mejorada hoy» pasa a Tricahue, Cuarto Claro, Maqui y Newen. Pesa 63 KB (límite 90 KB). No hubo rediseño hoy: queda pendiente para la próxima jornada.

### Demos tocadas (4)
- `barberia/` (Tricahue): foto nueva de sillón de barbero en la galería (ahora 3 fotos) y 2 preguntas nuevas (cejas y cera, pelo recién lavado).
- `heladeria/` (Maqui): foto nueva de vitrina en la galería (ahora 3) y 2 preguntas nuevas (opciones sin azúcar, medios de pago y abono).
- `fotografia/` (Cuarto Claro): 2 preguntas nuevas (plazo de entrega, maquillaje y peinado).
- `taller/` (Newen): 2 preguntas nuevas (presupuesto por escrito, grúa si el auto no parte).
- Fotos registradas en `demos/CREDITOS.md`. No regeneré capturas `demos/img/*.jpg`.

### Validación
Probé currículum, portafolio y las 4 demos a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, desplazamiento horizontal ni problemas de `<main>` o aviso de datos ficticios. No revisé las 25 páginas ni vi capturas hoy. Demos bajo 49 KB.

### Sugerencias para René
- Revisa que las 2 fotos nuevas carguen: el identificador salió de la página de resultados de Unsplash y no pude ver la imagen. Si fallan, se ocultan solas.
- La búsqueda de fotos de fotografía y taller falló hoy (permiso de lectura de Unsplash); quedan sin foto nueva.
- Plazos de entrega, abonos y valores de grúa son ejemplos ficticios.
- Pendiente: rediseño del portafolio (carrusel y filtros) y mejoras al currículum; hoy fue una jornada corta.
- Currículum: sigue pendiente agregar teléfono o LinkedIn y logros medibles.

## 2026-11-28 (mejora diaria)

Parte desde la rama de la solicitud abierta #55 (`claude/mejora-2026-11-27`), que a su vez parte de la #54 y la #53; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Cervecerías de Valdivia (Pasaporte Cervecero de Meteored, notas de El Ciudadano, Civitatis): solo vi notas y fichas de tours; lo que más se repite es la degustación en vasos pequeños. Idea aplicada en Hualle: armar tu propia tabla con orden de menos a más amargo.
- Decoración navideña (guías de ferias navideñas de CNN Chile y 24horas): son listados de ferias en Santiago, sin negocios de decoración del sur. La idea sale de la pregunta que más reciben estos negocios: cuántas luces comprar.
- Veterinarias y hostales: la búsqueda no devolvió sitios propios útiles hoy. No se copió texto, imágenes ni código.

### Currículum
Sin cambios hoy; priorizé las demos.

### Portafolio
- Insignia «Mejorada hoy» ahora en Estrella Austral, Hualle, Weñi y Radal (se quitó de las de ayer) y descripciones actualizadas. Pesa 63 KB (límite 90 KB).

### Demos tocadas (4)
- `navidad/` (Estrella Austral): sección «¿Cuántas luces necesita tu árbol?» (altura × estilo → metros de luces, adornos y alargadores) con foto nueva de una corona en puerta de madera.
- `cerveceria/` (Hualle): sección «Elige cuatro vasos» (marcas 4 de las 6 cervezas, máximo 4, y te las ordena de suave a amarga según IBU) con foto nueva; enlace «Degustación» en el menú.
- `veterinaria/` (Weñi): sección «¿Cuánto le doy de comer?» (mascota × peso → gramos de alimento seco al día con consejo de reparto); enlace «Ración». No hay foto nueva: las que encontré hoy eran de pago (Unsplash+).
- `hostal/` (Radal): sección «Cómo llegar» (bus, avión, auto o bici → camino, tiempo y costo aproximado) con foto nueva de un dormitorio con camarotes; enlace en el menú.
- Fotos registradas en `demos/CREDITOS.md`. No regeneré capturas `demos/img/*.jpg`.

### Validación
27 páginas a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, 404 locales, anclas rotas ni desplazamiento horizontal (corregí un desborde propio en cervecería); una sola etiqueta `<main>` y aviso de datos ficticios en cada demo. Probé con clics las cuatro funciones y vi capturas (fotos reemplazadas por una imagen de prueba). Demos bajo 60 KB (navidad 52, cervecería 43, veterinaria 54, hostal 48); portafolio 63 KB.

### Sugerencias para René
- Revisa en el navegador que las 3 fotos nuevas carguen; si fallan se ocultan. Las identificadores salieron de las páginas de Unsplash, pero no vi las imágenes mismas: confirma que la del dormitorio (camarotes con ventilador) te sirva para Radal.
- Cantidades de luces, raciones de alimento, tiempos y tarifas de traslado son ejemplos ficticios; con un cliente real hay que ajustarlos (la ración de la veterinaria debe validarla un profesional).
- Currículum: sigue pendiente teléfono o LinkedIn y logros medibles (no se inventaron datos). Veterinaria sigue sin foto de contexto nueva. Próxima rotación: barbería, fotografía, heladería, termas, taller y ferretería.

## 2026-11-27 (mejora diaria)

Parte desde la rama de la solicitud abierta #54 (`claude/mejora-2026-11-26`), que a su vez parte de la #53; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Diseño web para pymes en Chile (2x3.cl, GoDaddy, Wix Partners, Clutch): solo vi listados y fichas de servicios, sin portafolios con carácter; destacan «sitio autogestionable» y precio claro. Refuerza mantener visible el contacto y los servicios en el portafolio.
- Cabañas en Pucón, Futrono y Lago Ranco (Airbnb, Booking, Interpatagonia): fichas con fotos y precio, nada sobre cómo llegar ni a qué hora. Idea aplicada en Alerce Dormido: planificador de salida según el origen y la hora de llegada. No se copió texto.
- Kayak, mascotas y centros culturales: sin sitios propios útiles hoy; las ideas salen de las preguntas que esos negocios reciben (viento, qué puede comer el perro, arriendo de salas).

### Currículum
Sin cambios hoy; priorizé las demos y el portafolio.

### Portafolio
- Insignia «Mejorada hoy» ahora en Alerce Dormido, Mawün Kayak, Ribera y Pata Feliz (se quitó de las de ayer) y descripciones actualizadas en tarjetas y carrusel. Pesa 63 KB (límite 90 KB).

### Demos tocadas (4)
- `kayak/` (Mawün Kayak): sección «¿Salimos con este viento?» (nivel de la salida × viento en km/h → semáforo: salimos, acortamos o reprogramamos) con foto nueva; pregunta nueva en preguntas frecuentes; enlace «Viento» en el menú.
- `mascotas/` (Pata Feliz): sección «¿Puede comer lo que sobró en la mesa?» (11 alimentos: sí, con cuidado o nunca, con la razón) con foto nueva; enlace «¿Puede comer?».
- `cabanas/` (Alerce Dormido): sección «¿A qué hora tengo que salir?» (origen × hora de llegada → hora de salida, aviso de check-in o llegada tardía y consejos de compras); enlace «Tu llegada».
- `centro-cultural/` (Ribera): sección «Cotiza tu actividad» (sala × horas × entrada gratuita o no × extras → valor referencial y solicitud por WhatsApp) con foto nueva; el enlace de Espacios ahora lleva al cotizador.
- Fotos nuevas registradas en `demos/CREDITOS.md`. No regeneré capturas `demos/img/*.jpg`.

### Validación
27 páginas a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, desplazamiento horizontal ni anclas rotas; una sola etiqueta `<main>` y aviso de datos ficticios en cada demo. Probé con clics las cuatro funciones y vi capturas de kayak y centro cultural (fotos bloqueadas, se ve el color de respaldo). Demos bajo 60 KB (kayak 44 KB, mascotas 35 KB, cabañas 51 KB, centro cultural 48 KB).

### Sugerencias para René
- Revisa en el navegador que las 3 fotos nuevas carguen; van enlazadas y se ven con color de respaldo si fallan. La foto de mascotas es de peluches en una repisa: si no te gusta, se cambia.
- Tarifas del cotizador de Ribera, capacidades, tiempos de viaje y límites de viento son ejemplos ficticios; con un cliente real hay que ajustarlos.
- No toqué el currículum ni agregué foto a cabañas hoy. Próxima rotación: navidad, termas, hostal, ferretería, taller y las de más tiempo sin tocar. Currículum: sigue pendiente teléfono o LinkedIn y logros medibles (no se inventaron datos).

## 2026-11-26 (mejora diaria)

Parte desde la rama de la solicitud abierta #53 (`claude/mejora-2026-11-25`); esta solicitud depende de ella hasta que se fusione.

### Referencias de competencia
- Yoga en Valdivia (2x3, AgendaPro, ClassPass): solo agregadores; muestran clases sueltas y piden elegir una por una. Idea aplicada en Aire Sur: proponer una semana completa según el objetivo.
- Contabilidad para pymes en Chile (contable.app, Lofwork, 2x3): ofrecen "todo incluido" sin decir qué pasa el primer mes. Idea aplicada en Lenga: mostrar qué llevar y qué ocurre después de la primera reunión. No se copió texto.
- Velas de soya (Falabella, Easy, Paris) y plantas de interior (Sodimac, Lider): fichas de producto sin ayuda de uso. Ideas aplicadas: duración de la vela en noches y diagnóstico de plantas por síntoma.

### Currículum
Sin cambios hoy: ya tiene barra de avance, línea de tiempo y navegación activa; prioricé las demos.

### Portafolio
- Insignia «Mejorada hoy» ahora en Aire Sur, Lenga, Luz de Cera y Raíz Verde (se quitó de las cuatro de ayer) y descripciones actualizadas.

### Demos tocadas (4)
- `yoga/` (Aire Sur): sección «Arma tu semana de práctica» (objetivo × veces por semana × horario → clases reales del horario repartidas en la semana, minutos totales y mensaje por WhatsApp); enlace «Tu semana».
- `contable/` (Lenga): sección «Llega con esto» con lista de 6 papeles para la primera reunión, barra de avance, qué pasa después y aviso por WhatsApp que dice lo que ya tienes y lo que falta; enlace «Reunión».
- `velas/` (Luz de Cera): calculadora «¿Cuántas noches te dura una vela?» (horas por noche → noches, fecha estimada y barra de llamas) con foto nueva; enlace «Duración».
- `plantas/` (Raíz Verde): sección «Mi planta se ve mal» con 5 síntomas, causa probable, tres pasos y mensaje por WhatsApp para enviar una foto; foto nueva; enlace «SOS».
- Fotos nuevas (velas y plantas) registradas en `demos/CREDITOS.md`. No regeneré capturas `demos/img/*.jpg`.

### Validación
27 páginas a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, desplazamiento horizontal ni anclas rotas; una sola etiqueta `<main>` y aviso de datos ficticios en cada demo. Probé con clics las cuatro funciones y vi capturas (con la foto reemplazada por una de prueba).

### Sugerencias para René
- Las fotos nuevas van enlazadas (descarga bloqueada aquí) y se ocultan si fallan; revisa en el navegador que carguen.
- Los plazos de la primera reunión, las rutinas de cuidado de plantas y la duración de las velas son ejemplos ficticios; con un cliente real hay que ajustarlos.
- Próxima rotación: mascotas, cabañas, kayak, centro cultural, navidad y las de más tiempo sin tocar. Currículum: sigue pendiente teléfono o LinkedIn y logros medibles (no se inventaron datos).

## 2026-11-25 (mejora diaria)

Parte desde `main` (no había solicitudes abiertas; la #52 ya está fusionada).

### Referencias de competencia
- Gimnasios de Valdivia (Wellhub, ClassPass, AgendaPro): solo fichas de agregadores; destacan la clase de prueba y el horario visible. Idea aplicada en Forja: contar qué pasa en la primera visita, que es la duda de quien nunca ha entrenado.
- Sushi de Valdivia (Uber Eats, Wanderlog) y carpinterías de Los Ríos (2x3, Yapo, notas de La Tercera y DF sobre el auge de la carpintería): no abrí sitios propios de negocios; el aporte fue la idea de explicar el oficio y el cuidado de las piezas, no solo venderlas. No se copió texto ni imágenes.

### Currículum
Sin cambios hoy: priorizo las demos más antiguas de la rotación.

### Portafolio
- Insignia «Mejorada hoy» ahora en Kaiyō, Mañío, Forja y Horno Pellín (se quitó de las cuatro de ayer) y descripciones actualizadas. Pesa 62 KB (límite 90 KB).

### Demos tocadas (4)
- `sushi/` (Kaiyō): sección «Cómo se come» (nigiri con la mano, soya solo por el pescado, wasabi, jengibre) con foto de un chef armando sushi; enlace en el menú.
- `madera/` (Mañío): sección «¿Cada cuánto hay que aceitar tu pieza?» (pieza × ubicación → frecuencia, producto y calendario de 12 meses); enlace «Cuidados».
- `panaderia/` (Horno Pellín): tercera foto en la franja (manos amasando) y sección «¿Cómo guardo mi pan para mañana?» (campo, marraqueta, kuchen, empanadas); enlace «Guardar».
- `gimnasio/` (Forja): sección «Qué pasa cuando llegas» (4 pasos de la primera visita) con foto de barra en un rack; enlace «Primera visita».
- Fotos nuevas registradas en `demos/CREDITOS.md`. No regeneré capturas `demos/img/*.jpg`.

### Validación
27 páginas a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, desplazamiento horizontal ni anclas rotas; una sola etiqueta `<main>` y aviso de datos ficticios en cada demo. Probé con clics las funciones de madera y panadería (encontré y corregí un choque de selectores en madera). Demos bajo 60 KB (sushi 32 KB, madera 43 KB, panadería 45 KB, gimnasio 35 KB).

### Sugerencias para René
- Las descargas de Unsplash siguen bloqueadas aquí: las 3 fotos nuevas van enlazadas y se ocultan si fallan. Revisa en el navegador que carguen.
- Frecuencias de aceitado, duración del pan y pasos de la visita son orientativos y ficticios; con un cliente real hay que ajustarlos.
- Próxima rotación: yoga, contable, velas, plantas, mascotas, cabañas y kayak. Currículum: sigue pendiente teléfono o LinkedIn y logros medibles (no se inventaron datos).

## 2026-11-24 (mejora diaria)

Parte desde la rama de la solicitud abierta #51 (`claude/mejora-2026-11-23`), que incluye las #49 y #50; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Cafeterías de Valdivia: la búsqueda solo devolvió agregadores (Wanderlog, Foursquare, ClassPass), no sitios propios; poca profundidad hoy. Idea aplicada: pedido para retirar, que ahorra la fila.
- Shopify, "21 portafolios de diseño web memorables" y Seahawk, tendencias de portafolios: movimiento sutil, tarjetas con respuesta al cursor y señales claras de qué es nuevo. Idea aplicada en el portafolio. No se copió texto ni código.
- Taller, termas y ferretería: sin referencias de negocios reales hoy.

### Currículum
Sin cambios hoy: ya tiene barra de avance, línea de tiempo y navegación que marca la sección activa; priorizé las demos.

### Portafolio
- Barra de avance de color arriba de la página, inclinación 3D de las tarjetas al pasar el cursor (solo con mouse y sin `prefers-reduced-motion`) e insignia «Mejorada hoy» en las cuatro demos tocadas.
- Descripciones actualizadas de Grano & Calma, Newen, Vapor Sur y Lleuque. Pesa 62 KB (límite 90 KB).

### Demos tocadas (4)
- `cafeteria/` (Grano & Calma): ahora está en Valdivia (antes decía Barrio Italia, que es de Santiago); quité la cifra inventada de reseñas; sección «Pide y retira» con cantidades, total, nombre y hora, y mensaje de WhatsApp armado; foto nueva; 3 preguntas nuevas.
- `taller/` (Newen): sección «¿Qué le toca a mi auto?» (kilometraje con deslizador × bencina o diésel → revisiones que vienen, cuáles tocan ya y total referencial; pide hora por WhatsApp); enlace «Mantención» en el menú.
- `termas/` (Vapor Sur): sección «¿Cuándo hay menos gente?» (día de la semana → barras de ocupación por turno y consejo; abre en el día de hoy); enlace «Cuándo ir».
- `ferreteria/` (Lleuque): «La lista de mayo» para preparar la casa para el invierno (7 tareas con casillas, barra de avance, total de lo que falta y pedido por WhatsApp); enlace «Invierno».
- Foto nueva registrada en `demos/CREDITOS.md` (cafetería). No regeneré capturas `demos/img/*.jpg`.

### Validación
25 páginas a 320, 390 y 1440 px con recursos externos bloqueados: sin errores de JavaScript, 404 locales ni anclas rotas; una sola etiqueta `<main>` y aviso de datos ficticios en cada demo. Corregí un desborde horizontal a 320 px en termas. Probé con clics las cuatro funciones nuevas y vi capturas. Demos bajo 60 KB (cafetería 34 KB, taller 42 KB, termas 45 KB, ferretería 54 KB); currículum 53 KB y portafolio 62 KB.

### Sugerencias para René
- Intervalos de mantención, ocupación de las termas, precios y lista de invierno son ejemplos ficticios; con un cliente real hay que ajustarlos.
- Revisa en el navegador que la foto nueva de la cafetería cargue (aquí estaba bloqueada; sin ella se ve un degradado café).
- Pendiente: más fotos de contexto para demos que aún usan ilustraciones; próxima rotación: centro cultural, navidad, cabañas, kayak, yoga y las que llevan más tiempo sin cambios.
- Currículum: sigue pendiente agregar teléfono o LinkedIn y logros medibles (no se inventaron datos).

## 2026-11-23 (mejora diaria)

Parte desde la rama de la solicitud abierta #50 (`claude/mejora-2026-11-22`), que a su vez incluye la #49; esta solicitud depende de ellas hasta que se fusionen.

### Referencias de competencia
- Barberías de Valdivia (Fresha, AgendaPro): solo vi agregadores de reservas; muestran servicios con duración y precio y piden elegir profesional antes de la hora. Ya lo teníamos; idea aplicada en Tricahue: decirle al cliente cada cuántas semanas conviene volver. No se copió texto.
- Hostales de Valdivia (Kayak, Expedia, Hotels.com): fichas con precio por noche sin contexto de temporada. Idea aplicada en Radal: guía mes a mes de clima, qué hacer y anticipación para reservar. No abrí sitios propios de hostales; poca profundidad hoy.
- Heladerías y estudios fotográficos: sin referencias nuevas hoy.

### Currículum
- Nueva "línea de tiempo" visual (2007 a hoy) al inicio de Trayectoria: ocho barras con los cargos y períodos que ya figuran en el currículum, que crecen al hacer scroll. Se oculta al imprimir (A4 intacta), respeta `prefers-reduced-motion` y es decorativa (`aria-hidden`); el contenido textual no cambió. Un cargo termina "2025" sin mes en el currículum: lo dibujé hasta marzo 2025, cuando empieza el actual.

### Portafolio
- Actualicé las descripciones de las tarjetas de Radal, Cuarto Claro, Tricahue y Maqui (incluida la diapositiva del carrusel). Sin cambios de diseño hoy.

### Demos tocadas (4)
- `barberia/` (Tricahue): sección "¿Cada cuánto volver?" (6 estilos → semanas, semana sugerida con fecha calculada y barra); 2 preguntas nuevas (que dure el degradado, foto de referencia).
- `fotografia/` (Cuarto Claro): sección "Cuántas fotos te hacen falta" (5 usos → sesión, horas, fotos y valor referencial calculado con la misma lista de precios del armador); nueva sección de preguntas (ropa, fotos que no gustan, uso comercial, lluvia).
- `heladeria/` (Maqui): calculadora "¿Cuántos potes para tu once o cumpleaños?" (personas × bolitas → litros, potes, sabores y total con los precios de la carta; pedido por WhatsApp); 2 preguntas nuevas.
- `hostal/` (Radal): guía "Cómo es Valdivia mes a mes" (12 meses, abre en el mes actual: temporada, clima, qué hacer, anticipación); 2 preguntas nuevas (mes sin lluvia, equipaje).
- No agregué fotos nuevas (no pude verificar identificadores de Unsplash hoy), así que `demos/CREDITOS.md` no cambia. No regeneré capturas `demos/img/*.jpg`.

### Validación
25 páginas a 320, 390 y 1440 px con recursos externos bloqueados: sin desplazamiento horizontal, errores de JavaScript, 404 locales ni anclas rotas; una sola etiqueta `<main>` y aviso de datos ficticios en cada demo. Probé con clics las cuatro funciones y vi capturas, y vi la línea de tiempo a 390 y 1200 px. Demos bajo 60 KB (barbería 41 KB, fotografía 48 KB, heladería 36 KB, hostal 45 KB); currículum 53 KB y portafolio 61 KB (límite 90 KB).

### Sugerencias para René
- Los plazos de recorte, cantidades de helado, clima y temporadas son referenciales y ficticios; si se usan con un cliente real hay que ajustarlos a su negocio.
- Pendiente: el portafolio necesita un rediseño visual más notorio (hoy solo se mantiene); próxima rotación de demos: cafetería, taller, termas, ferretería y las que llevan más tiempo sin cambios.
- Fotos de contexto: sigo sin poder verificar identificadores de Unsplash; conviene revisar a mano cuáles demos aún usan ilustraciones.
- Currículum: sigue pendiente agregar teléfono o LinkedIn y logros medibles (no se inventaron datos); confirma el mes de término del cargo en Cecrea.

## 2026-11-22 (mejora diaria)

Parte desde la rama de la solicitud abierta #49 (`claude/mejora-2026-11-21`), porque aún no se fusiona; esta solicitud depende de ella.

### Referencias de competencia
- Meteored, "Pasaporte Cervecero de Valdivia": las cervecerías locales se presentan por ruta y sellos; ya teníamos el pasaporte en Hualle. Idea aplicada: guía de maridaje de mesón. No se copió texto.
- Veterinarias de Valdivia (AgendaPro, directorios 2x3 y Cronoshare): destacan visitas a domicilio, precios de consulta y reserva en línea. Idea aplicada en Weñi: precio de consulta y lista de qué llevar. Solo vi agregadores, no sitios de negocios; poca profundidad hoy.
- Centro cultural y navidad: sin referencias nuevas hoy.

### Currículum
Sin cambios hoy (priorizé las demos).

### Portafolio
- Actualicé las descripciones de las tarjetas de Hualle, Weñi, Ribera y Estrella Austral.

### Demos tocadas (4)
- `cerveceria/` (Hualle): sección "¿Qué tomo con lo que voy a comer?" (6 comidas → cerveza, estilo, precio y por qué) con foto de estanque; 3 preguntas nuevas (sin alcohol, growler, pago); enlace "Maridaje".
- `centro-cultural/` (Ribera): sección "¿Dónde me siento?" (4 prioridades → zona de la sala y valor) con foto de butacas; 3 preguntas nuevas (cafetería, llegar tarde, guardarropa); enlace "Butacas".
- `navidad/` (Estrella Austral): calendario "¿Para cuándo lo quieres encendido?" (tipo de trabajo × fecha → fechas para confirmar, visita, instalación); 2 preguntas nuevas (lluvia, retiro); enlace "Fechas".
- `veterinaria/` (Weñi): lista marcable "¿Qué llevo a la consulta?" (perro, gato, conejo o ave) con avance; 2 preguntas nuevas (precio de consulta, domicilio); enlace "Qué llevar".
- Fotos nuevas: 2, registradas en `demos/CREDITOS.md`. No regeneré capturas `demos/img/*.jpg`.

### Validación
Las 4 demos tocadas a 320, 390 y 1440 px con recursos externos bloqueados: sin desplazamiento horizontal, errores de JavaScript ni anclas rotas; una sola etiqueta `<main>`. Probé con clics las cuatro funciones y vi capturas. Todas bajo 60 KB (cervecería 39 KB, centro cultural 43 KB, navidad 49 KB, veterinaria 51 KB). No volví a renderizar las demás páginas.

### Sugerencias para René
- Las fotos nuevas no las pude ver; revisa que carguen y que no muestren personas ni un recinto reconocible (la de butacas es de un teatro sin identificar).
- Precios, plazos, butacas y recomendaciones son ejemplos ficticios.
- Pendiente: el currículum y el portafolio llevan varios días sin cambios visuales grandes; próxima rotación: barbería, fotografía, heladería, hostal. Falta teléfono o LinkedIn y logros medibles en el currículum (no se inventaron datos).

## 2026-11-21 (mejora diaria)

Parte desde `main` (no había solicitudes abiertas hacia `main`).

### Referencias de competencia
- 2x3.cl (directorio de contadores y asesorías en Valdivia y otras ciudades) y contable.app: las asesorías contables explican en lenguaje simple qué incluye cada servicio, muestran precios o rangos y avisan fechas de vencimiento. Idea aplicada en Lenga: lista interactiva de papeles para la primera reunión y preguntas sobre atrasos y cambio de contador. No se copió texto.
- Fichas de cabañas en Lago Ranco y Futrono (interpatagonia.com, Airbnb): destacan tipo de cama, tinaja, distancia al lago y cómo llegar; los alojamientos se eligen por quién viaja. Idea aplicada en Alerce Dormido: test «¿cuál cabaña te conviene?» y recorrido de un día. No abrí sitios de negocios individuales; poca profundidad hoy.
- Yoga y kayak: sin referencias nuevas hoy.

### Currículum
Sin cambios hoy (priorizé las demos). Sigue con barra de progreso, chips en cascada y versión A4.

### Portafolio
- Actualicé las descripciones de las tarjetas de cabañas, kayak, yoga y contable con las funciones nuevas. Pesa 60 KB (límite 90 KB). Sin cambios visuales mayores hoy.

### Demos tocadas (4)
- `cabanas/` (Alerce Dormido): test «¿Cuál cabaña te conviene?» (con quién vienes × qué buscas → recomendación con foto y botón que preselecciona la calculadora); sección «Así se pasa un sábado» con horarios y foto en banda; 3 preguntas nuevas (leña y desayuno, llegada tardía, niños); enlace en el menú.
- `kayak/` (Mawün Kayak): «¿Qué me pongo para remar?» (época × clima → lista de ropa y nota sobre la temperatura del agua); 2 preguntas nuevas (baño y cambiador, ir solo); enlace «Qué llevar».
- `yoga/` (Aire Sur): «¿Por dónde empiezo?» (cómo llegas × experiencia → clase sugerida y horario de ejemplo); sección de 6 preguntas frecuentes (mat, ropa, flexibilidad, cancelación, embarazo y lesiones); enlace «Empieza».
- `contable/` (Lenga): «¿Qué papeles traigo?» (tipo de negocio → checklist marcable con barra de avance); sección de 6 preguntas frecuentes (cambio de contador, atrasos de IVA, plan, entrega de información, plazo del IVA); enlace «Papeles».
- Fotos: 3 de cabañas en `demos/CREDITOS.md`. No regeneré capturas `demos/img/*.jpg`.

### Validación
Las 4 demos tocadas a 320, 390 y 1440 px con recursos externos bloqueados: sin desplazamiento horizontal, errores de JavaScript ni anclas rotas; una sola etiqueta `<main>` y aviso de datos ficticios. Corregí un desborde propio en yoga (los radios ocultos heredaban el ancho global de `input`). Probé con clics las cuatro funciones nuevas y vi capturas de yoga y contable. Todas bajo 60 KB (cabañas 46 KB, kayak 40 KB, yoga 44 KB, contable 44 KB). No volví a renderizar las otras 21 páginas, que no cambiaron.

### Sugerencias para René
- Revisa en el navegador que las 3 fotos nuevas de cabañas carguen y que se vean del sur de Chile; no pude verlas, así que no sé si hay personas ni dónde fueron tomadas.
- Horarios, plazos de cancelación, fechas de IVA y recomendaciones de ropa son ejemplos; con un cliente real hay que validarlos. Las preguntas de embarazo/lesiones en yoga deben revisarlas la instructora.
- Pendiente: currículum y portafolio llevan varios días sin cambios visibles grandes; próxima rotación: centro-cultural, navidad, cerveceria, veterinaria. Falta agregar teléfono o LinkedIn y logros medibles al currículum (no se inventaron datos).

## 2026-11-20 (mejora diaria)

Parte desde `main` (no había solicitudes abiertas desde ramas `claude/...`; la #47 ya está fusionada).

### Referencias de competencia
- Artículo de Shopify sobre portafolios de diseño web memorables: los mejores abren con un mensaje directo, muestran el trabajo a todo color, usan acentos de color sobre fondo neutro y ponen el contacto a pocos pasos; el movimiento aparece en tarjetas y al pasar el cursor, con moderación. Ya lo cumplimos en gran parte; idea aplicada: describir en cada tarjeta la función concreta de la demo.
- Gimnasios de Valdivia: la búsqueda solo devolvió agregadores (Wellhub, AgendaPro, ClassPass); no abrí sitios de negocios. Idea propia: ayudar a decidir cuántos días entrenar antes de elegir plan.
- Poca investigación hoy en velas, plantas y mascotas (sin referencias nuevas).

### Currículum
- Los chips de competencias aparecen en cascada al hacer scroll (desactivado con `prefers-reduced-motion` y al imprimir). Contenido y versión A4 sin cambios.

### Portafolio
- Las tarjetas de gimnasio, velas, plantas y mascotas describen ahora las funciones nuevas. Pesa 60 KB (límite 90 KB).

### Demos tocadas (4)
- `gimnasio/` (Forja): sección "¿Cuántos días te sirven?" (días por semana × objetivo → semana de ejemplo y plan sugerido); 3 preguntas nuevas; enlace "Tu rutina" en el menú.
- `velas/` (Luz de Cera): test "¿Qué aroma te toca?" (dónde la prendes × olores que te gustan → vela recomendada con precio); 2 preguntas nuevas sobre duración y vaso ennegrecido.
- `plantas/` (Raíz Verde): guía "¿Cada cuánto la riego?" (planta × estación → frecuencia); enlace "Riego" en el menú.
- `mascotas/`: sección "Se hornea el mismo día" (tres pasos de producción) y 3 preguntas nuevas (porciones, congelar, alergia al pollo).
- No agregué fotos nuevas (estas demos ya tenían las suyas), así que `demos/CREDITOS.md` no cambia. No regeneré capturas.

### Validación
25 páginas a 320, 390 y 1440 px con recursos externos bloqueados: sin desplazamiento horizontal, errores de JavaScript, 404 locales ni anclas rotas; una sola etiqueta `<main>` y aviso de datos ficticios en cada demo. Probé con clics las tres funciones nuevas. Todas las demos bajo 60 KB; currículum 50 KB.

### Sugerencias para René
- Precios, frecuencias de riego, porciones y descuentos nuevos son ejemplos ficticios; las pautas de riego y de porciones para mascotas deberían validarlas especialistas si se usan con un cliente real.
- Pendiente: portafolio con carrusel y filtros ya completo; falta fotos de contexto para las demos que aún usan ilustraciones (no pude verificar identificadores de Unsplash hoy).
- Próxima rotación de demos: cabañas, kayak, yoga, contable.
- Currículum: sigue pendiente agregar teléfono o LinkedIn y logros medibles; no se inventaron datos.

## 2026-11-19 (mejora diaria)

Parte desde `main` (no había solicitudes abiertas desde ramas `claude/...`; la #46 ya está fusionada).

### Referencias de competencia
- Meteored, "Dónde encontrar pan de masa madre en Santiago": las panaderías destacan fermentación lenta, horarios visibles y pedido anticipado. Idea aplicada: en Pan de Paillaco, un calculador de encargo para la once y más preguntas sobre pedidos. No se copió texto.
- Búsquedas de ferretería, carpintería y sushi: solo devolvieron páginas de fotos y agregadores; no abrí sitios de negocios. Poca investigación en esos rubros hoy.

### Portafolio y currículum
Sin cambios hoy: priorizé las demos pendientes de la rotación.

### Demos tocadas (4)
- `sushi/` (Kaiyō): sección "¿Cuánto pido?" (personas × apetito → propuesta y precio referencial) con foto de tabla de sushi; 2 preguntas nuevas (duración del omakase, estacionamiento); corregí el pie de página, que decía Viña del Mar en vez de Valdivia; nuevo enlace en el menú.
- `ferreteria/` (Lleuque): sección "El consejo del mesón" (qué tornillo para madera, hormigón, zinc o yeso-cartón) con foto; 3 preguntas nuevas (ayuda para calcular, despacho, arriendo de herramientas); enlace "Consejos" en el menú.
- `madera/` (Mañío): sección "Qué madera elegir" (raulí, roble, lenga y pino seco: para qué sirve y qué cuidar) con foto de taller; 2 preguntas nuevas (plazo de una mesa, uso en exterior); enlace "Maderas" en el menú.
- `panaderia/` (Pan de Paillaco): calculador "¿Cuánto pan para la once?" con deslizador (2 a 30 personas) y total referencial; 3 preguntas nuevas (tortas, pago, cantidad para 6 personas).
- Fotos nuevas registradas en `demos/CREDITOS.md`. No regeneré capturas `demos/img/*.jpg`.

### Validación
27 páginas a 320, 390 y 1440 px con las fotos externas bloqueadas: sin desplazamiento horizontal, errores de JavaScript ni anclas rotas; una sola etiqueta `<main>` en cada demo. Probé las cuatro funciones nuevas con clics y vi capturas de sushi y madera con imagen de prueba. Todas las demos pesan menos de 60 KB; portafolio 60 KB y currículum 50 KB.

### Sugerencias para René
- Revisa en el navegador que las 3 fotos nuevas carguen (Unsplash; no pude verificar dónde fueron tomadas).
- Precios, cantidades y plazos nuevos son ejemplos ficticios.
- Pendiente: portafolio y currículum llevan dos jornadas sin cambios visibles; próxima rotación de demos: yoga, contable, gimnasio, velas, plantas, mascotas, cabañas, kayak.
- Currículum: sigue pendiente agregar teléfono o LinkedIn y logros medibles; no se inventaron datos.

## 2026-11-18 (mejora diaria)

Esta rama parte desde la del 17 de noviembre (solicitud #45, aún abierta), para no duplicar trabajo ni generar conflictos.

### Referencias de competencia
- Pasaporte Cervecero de Valdivia (nota de Meteored): pasaporte gratuito con mapa de 24 locales que se timbra en cada visita. Idea aplicada: en Hualle, un pasaporte de seis sellos (uno por cerveza) que se puede probar en la página. No se copió texto.
- Centro cultural: la búsqueda solo devolvió PDFs de revistas mensuales y notas de prensa; no abrí ninguna. Idea propia: recorrido sugerido según el tiempo disponible, útil para quien llega por primera vez.
- Poca investigación hoy en navidad y veterinaria (sin referencias nuevas).

### Portafolio y currículum
Sin cambios hoy: ya tienen carrusel, filtros, buscador, selector de color, barra de progreso y cinta animada. Prioricé las demos pendientes de la rotación.

### Demos tocadas (4)
- `cerveceria/` (Hualle): sección "Pasaporte Hualle" con foto de tanques de acero y seis sellos que se marcan al tocar; preguntas del mostrador (reserva, niños, tours, duración de la lata, venta a locales); nuevo enlace "Pasaporte" en el menú.
- `centro-cultural/`: sección "¿Cuánto tiempo tienes?" que arma un recorrido de 30 minutos, 1 hora o 2 horas.
- `navidad/`: cotizador rápido (tipo de espacio, metros, árbol opcional) con rango de precio referencial.
- `veterinaria/`: calendario de referencia por edad (cachorro, adulto, senior).
- Foto nueva registrada en `demos/CREDITOS.md`. No regeneré capturas `demos/img/*.jpg`.

### Validación
25 páginas a 320, 390 y 1440 px con las fotos externas bloqueadas: sin desplazamiento horizontal, errores de JavaScript, 404 locales ni anclas rotas; una sola etiqueta `<main>` y aviso de datos ficticios en cada demo. Probé las cuatro funciones nuevas con clics. Todas las demos pesan menos de 60 KB; portafolio 60 KB y currículum 50 KB (límite 90 KB).

### Sugerencias para René
- Revisa en el navegador que la foto de tanques de Hualle cargue. Es de Unsplash; no pude verificar dónde fue tomada.
- Los precios del cotizador de navidad, el premio del pasaporte y el calendario de vacunas son ejemplos ficticios; ajústalos si usas la demo con un cliente real (el de vacunas debe validarlo un veterinario).
- Próximas demos: panadería, sushi, ferretería, madera, yoga, contable.
- Currículum: sigue pendiente agregar teléfono o LinkedIn y logros medibles; no se inventaron datos.

## 2026-11-17 (mejora diaria)

Parte desde `main` (no había solicitudes abiertas desde ramas `claude/...`; la #43 y la #44 ya están fusionadas).

### Referencias de competencia
- chile.travel, "Termas de Los Ríos": estructura "Planifica tu viaje" con cómo llegar por aire y tierra y lista de qué llevar. Idea aplicada: en Vapor Sur, sección "Un turno, paso a paso" y preguntas sobre llegar sin auto y llevar comida. No se copió texto.
- Búsquedas de hostales en Valdivia: solo aparecieron agregadores (Kayak, Atrápalo, Hotels.com); no abrí ninguno. Poca investigación hoy, sin referencias de talleres ni heladerías.

### Portafolio y currículum
Sin cambios hoy (jornada acotada). Intenté agregar un botón "volver arriba" al currículum, pero ya existía; lo revertí.

### Demos tocadas (4)
- `hostal/` (Radal): sección "El desayuno" con foto y 2 preguntas nuevas (llegada tarde, wifi).
- `termas/` (Vapor Sur): sección "Un turno, paso a paso" con foto y 2 preguntas nuevas (sin auto, comida).
- `taller/`: sección "Antes de sacar la billetera, te mostramos la pieza" con foto y 2 preguntas nuevas (sin hora, auto de reemplazo).
- `heladeria/` (Maqui): sección "La fruta manda" (sabores por mes) con foto y sección de preguntas de mostrador (antes no tenía).
- Fotos registradas en `demos/CREDITOS.md`. No regeneré capturas `demos/img/*.jpg`.

### Validación
25 páginas a 320, 390 y 1440 px, con las fotos externas bloqueadas: sin desplazamiento horizontal ni errores de JavaScript. Todas las demos pesan menos de 60 KB.

### Sugerencias para René
- Revisa en el navegador que las 4 fotos nuevas carguen. La del sauna fue tomada en EE. UU. y se usa solo como ambiente; si prefieres una del sur de Chile, cámbiala.
- Los horarios y datos nuevos son ejemplos ficticios.
- Pendiente: más rotación de demos (centro-cultural, navidad, cerveceria, veterinaria, panaderia), y rediseño del portafolio y del currículum.

## 2026-11-16 (mejora diaria)

Esta rama parte desde la del 15 de noviembre (solicitud #43, aún abierta; incluye la #42), para no duplicar trabajo ni generar conflictos.

### Referencias de competencia
- Lofwork (lofwork.cl): consultora chilena para pymes. Tono tuteado y práctico, titulares que nombran el problema ("Página web para pyme: costos y decisión") y varios botones de WhatsApp con mensaje precargado. Idea aplicada: el formulario de "primera semana gratis" del gimnasio abre WhatsApp con el mensaje ya escrito.
- Ficha de un centro de entrenamiento de Valdivia en AgendaPro: lista 15 servicios sin precio, sin horario confiable y sin descripción del espacio. Idea aplicada: en Forja Gym los planes llevan precio, horarios y una explicación de cómo parte la primera semana, que es lo que esa ficha no entrega.
- Restaurantes de sushi de Valdivia: solo aparecieron fichas de Uber Eats y Wanderlog; no abrí ninguna. Poca investigación de sushi y cafetería hoy; siguen pendientes sitios propios de esos rubros.

### Portafolio (`demos/index.html`)
- Selector de color del portafolio (4 paletas: fuego, bosque, lago, frambuesa) en la barra superior; recuerda la elección. Se oculta bajo 400 px de ancho.
- Descripciones nuevas de las tarjetas de sushi y gimnasio. Peso: 60 KB (límite 90 KB).

### Currículum (`index.html`)
Dos mejoras visibles, sin tocar texto ni secciones: (1) selector de color de acento (azul, verde, violeta, terracota; todos con contraste AA sobre blanco), que recuerda la elección y no aparece al imprimir; (2) botón "Copiar correo" junto al correo en el contacto. Peso: 50 KB.

### Demos tocadas (4)
- `sushi/` (Kaiyō): ubicada en Valdivia, teléfono con código 63, textos más concretos (caleta en vez de "terminal pesquero", sin frases de folleto) y sección de preguntas (reserva, no como pescado crudo, alergias, delivery, niños, propina).
- `gimnasio/` (Forja): textos más directos (calefacción para la lluvia, coach que corrige la técnica), sección "Así parte tu semana" con formulario que abre WhatsApp, los botones de plan ahora llevan a ese formulario y preguntas frecuentes (congelar plan, estacionamiento, horario de noche).
- `cafeteria/` (Grano & Calma): titular y textos nuevos, sección "Pastel del día" que resalta el de hoy según el día de la semana (con foto de arte latte), preguntas frecuentes y dirección consistente (Barrio Italia).
- `mascotas/` (Pata Feliz): titular y textos más concretos, calculadora de porciones por tamaño del perro (con foto de perro en sendero) y preguntas frecuentes (edad, alergias, duración, despacho, pupcakes con nombre).
- No regeneré capturas `demos/img/*.jpg`: las portadas no cambiaron.

### Validación
25 páginas a 320, 390 y 1440 px: sin desplazamiento horizontal, errores de JavaScript, 404 locales ni anclas rotas; una sola etiqueta `<main>` y aviso de datos ficticios en cada demo. Las fotos externas no cargan desde el entorno (403); los cuadros de las fotos nuevas quedan con degradado y se ocultan si fallan. Todas las demos pesan menos de 60 KB.

### Sugerencias para René
- Revisa en el navegador que las dos fotos nuevas (café y perro) carguen y se vean bien.
- Los precios, horarios y condiciones nuevos (propina 10 %, bolsas de café $8.900, congelar plan 60 días) son ejemplos; ajústalos si usas la demo con un cliente real.
- Próximas demos: hostal, termas, taller, heladería.
- Currículum: sigue pendiente agregar teléfono o LinkedIn y logros medibles; no se inventaron datos.

## 2026-11-15 (mejora diaria)

Esta rama parte desde la del 14 de noviembre (solicitud #42, aún abierta), para no duplicar trabajo ni generar conflictos.

### Referencias de competencia
- LAB NAVE (labnave.com/portafolio): portafolio de agencia con filtros por industria y por capacidad, buscador por marca y contador de proyectos; cada tarjeta lleva una frase de objetivo, no una descripción larga. Idea aplicada: buscador por texto y contador "Mostrando X de 23" en el portafolio. No se copió texto ni código.
- Búsqueda de cabañas en Futrono, Panguipulli y Pucón: solo aparecieron fichas de Airbnb, Booking y Hotels.com; no abrí ninguna. Idea tomada de esas fichas: responder en preguntas concretas cuándo conviene ir y cómo se calefaccionan las cabañas. Poca investigación hoy; pendiente revisar sitios propios de cabañas.

### Portafolio (`demos/index.html`)
- Buscador por nombre, rubro o comuna (ignora tildes), combinado con los filtros por rubro.
- Contador "Mostrando X de 23 diseños".
- Botón "Sorpréndeme": abre una demo al azar entre las visibles.
- Peso: 59 KB (límite 90 KB).

### Currículum (`index.html`)
Cuatro mejoras visibles, sin tocar el contenido: (1) anillos de color que flotan en la portada; (2) cinta oscura en movimiento con las áreas de trabajo (se pausa con el cursor); (3) números de sección grandes, con contorno; (4) la ficha del cargo actual se inclina suavemente con el cursor. Todo respeta `prefers-reduced-motion` y se oculta al imprimir (la impresión A4 usa de nuevo el número pequeño). Peso: 47 KB.

### Demos tocadas (4)
- `kayak/` (Mawün): sección "Un sábado en el muelle, paso a paso" con horarios y foto real de un muelle en Llifén, Lago Ranco; 3 preguntas nuevas (agua fría, celular, forma de pago).
- `cabanas/` (Alerce Dormido): sección "El bosque cambia cada estación" (cuándo venir, según el mes) y 2 preguntas nuevas (calefacción, desayuno de campo).
- `velas/` (Luz de Cera): sección "Tres gestos para cuidar tu vela" y preguntas frecuentes (despacho, regalo, mascotas, reciclaje del vaso, pedidos para empresas).
- `plantas/` (Raíz Verde): sección "¿Cuánta luz tiene tu casa?" con tres tarjetas de color y 2 preguntas nuevas (riego y trasplante).
- No regeneré capturas `demos/img/*.jpg`: son secciones nuevas, no cambian la portada.

### Validación
25 páginas a 320, 390 y 1440 px: sin desplazamiento horizontal, errores de JavaScript ni anclas rotas; una sola etiqueta `<main>` y aviso de datos ficticios en cada demo. Las fotos externas no cargan desde el entorno; el cuadro de la foto nueva de kayak queda de color azul si no carga. Todas las demos pesan menos de 60 KB.

### Sugerencias para René
- Revisa en el navegador que la foto del muelle de Llifén cargue y se vea bien (kayak).
- Los horarios, precios (saco de leña $6.000) y condiciones nuevos (pago al llegar, pedidos desde 20 unidades) son ejemplos; ajústalos si los usas con un cliente real.
- Próximas demos: sushi, gimnasio, cafetería, mascotas, hostal, termas, taller.
- Currículum: sigue pendiente agregar teléfono o LinkedIn y logros medibles; no se inventaron datos.

## 2026-11-14 (mejora diaria)

Esta rama parte desde `main` (no había solicitudes abiertas).

### Referencias de competencia
- Reportaje de Diario Estrategia sobre una panadería de masa madre en Valdivia (Casa Moulin): destaca el origen concreto (vender primero a vecinos), productos con nombre propio y respaldo real. Idea aplicada a Horno Pellín: preguntas concretas (anticipación, duración, despacho, opciones sin lácteos). Los directorios de veterinarias de Los Ríos (mercantil.com, AgendaPro) son solo fichas; no aportaron estructura. No se copió texto ni imágenes.
- Poca investigación de agencias hoy; sigue pendiente revisar 2 o 3 portafolios de agencias para el portafolio.

### Portafolio (`demos/index.html`)
- Nueva sección "Preguntas antes de escribirme" (6 respuestas, sin inventar precios: el valor se informa por WhatsApp antes de empezar).
- Botón flotante "Escríbeme →" que aparece al bajar y se oculta cuando ya estás en el formulario.
- Peso: 57 KB (límite 90 KB).

### Currículum (`index.html`)
Cuatro mejoras visibles, sin tocar texto ni secciones: (1) cifras de la portada que cuentan hasta su valor; (2) brillo que sigue al cursor en la ficha del cargo actual; (3) subrayado de color que se dibuja bajo cada título de sección; (4) botón "volver arriba". Todo respeta `prefers-reduced-motion` y se oculta al imprimir. Peso: 44 KB.

### Demos tocadas (4)
- `panaderia/` (Horno Pellín): foto real de panes de masa madre en la portada y una franja de galería con dos fotos; sección de preguntas frecuentes.
- `veterinaria/` (Weñi): sección "Cómo es la consulta" con foto real de revisión veterinaria y tres pasos concretos.
- `centro-cultural/` (Ribera): preguntas frecuentes (entrada, accesibilidad, niños, fotos, estacionamiento).
- `navidad/`: titular de portada más concreto (comunas, visita sin costo, montaje en una tarde).
- No regeneré capturas `demos/img/*.jpg`: los cambios son secciones nuevas, no la portada.

### Validación
25 páginas a 320, 390 y 1440 px: sin desplazamiento horizontal, errores de JavaScript, 404 locales ni anclas rotas; una sola etiqueta `<main>` y aviso de datos ficticios en cada demo. Las fotos de Unsplash no se pueden descargar desde el entorno (403): se enlazan directo y se ocultan si no cargan; las probé con una imagen de reemplazo.

### Sugerencias para René
- Revisa en el navegador que las 3 fotos nuevas carguen y calcen con el rubro.
- Próximas demos a trabajar: sushi, gimnasio, cafetería, velas, plantas, mascotas, cabañas, kayak.
- Currículum: sigue pendiente agregar teléfono o LinkedIn y logros medibles; no se inventaron datos.

## 2026-11-13 (segunda pasada: portafolio vistoso)

Esta rama parte desde `main` (no había solicitudes abiertas).

### Referencias de competencia
- La búsqueda de portafolios de diseñadores chilenos devolvió sobre todo directorios (2x3.cl, Behance) y artículos de tendencias de portafolios; no abrí ninguno a fondo. Idea tomada de esa lectura: mostrar pocos proyectos destacados primero y el resto después con filtros, y un llamado a contacto repetido. No se copió texto, imágenes ni código. (Esta pasada tuvo poca investigación; conviene reforzarla mañana con 2 o 3 sitios de agencias concretos.)

### Portafolio (`demos/index.html`) — rediseño completo
- Portada con degradados animados, titular con color y cinta amarilla de rubros en movimiento.
- Cifras animadas (23 diseños, 6 rubros, 100 % celular, menos de 24 h).
- Carrusel de 6 proyectos destacados (Cabañas Alerce Dormido, Vapor Sur, Mawün Kayak, Kaiyō Sushi, Maqui, Ribera): botones, puntos, teclado (flechas), deslizar en móvil, autoavance que se pausa con cursor, foco o `prefers-reduced-motion`.
- Filtros por rubro (turismo, comida, tiendas, servicios, bienestar, cultura) sobre las 23 tarjetas, con brillo que sigue al cursor y color propio por proyecto.
- Nueva sección "Cómo trabajo" (4 pasos); se mantienen soporte técnico, "Qué incluye", formulario de WhatsApp y enlace al currículum.
- Peso: 53 KB (límite 90 KB).

### Currículum (`index.html`)
Cuatro mejoras visibles, sin tocar texto ni secciones: (1) portada con luces de color y nombre con degradado; (2) barra de progreso de lectura; (3) línea de tiempo con punto pulsante en el cargo actual y efecto al pasar el cursor; (4) tarjetas de servicios, competencias y estudios con color y microinteracciones. Impresión A4 sin cambios (los adornos se ocultan). Todo respeta `prefers-reduced-motion`.

### Demos tocadas
- `cerveceria/`: la portada y una foto de la galería eran de una cabaña; ahora son cerveza tirada y un vaso recién servido.
- `kayak/`: una foto de la galería cambia por un muelle en un lago de la Patagonia chilena al amanecer. Créditos en `CREDITOS.md`.
- No alcancé a reescribir textos ni regenerar capturas de otras demos en esta pasada.

### Validación
25 páginas a 320, 390 y 1440 px: sin desplazamiento horizontal, errores de JavaScript, 404 locales ni anclas rotas. Las fotos externas no se pudieron ver desde el entorno (bloqueadas).

### Sugerencias para René
- Revisa en el navegador el carrusel y los filtros del portafolio, y que las fuentes de Google carguen bien.
- Pendiente: textos más reales y fotos nuevas en veterinaria, panadería y las demás demos; hay otras demos con fotos que quizá no calzan con el rubro (revisar).
- Currículum: sigue pendiente agregar teléfono o LinkedIn y logros medibles si quieres; no se inventaron datos.

## 2026-11-13 (a pedido de René: fotos reales en las demos)

Esta rama parte desde `main` (ya no hay solicitudes abiertas).

- Nueva instrucción de René: no crear páginas nuevas y concentrarse en las existentes, reemplazando ilustraciones por fotos reales gratuitas.
- Se agregaron fotos de Unsplash (licencia libre, uso comercial) a 10 demos que no tenían: termas, hostal, heladería, taller, ferretería, madera, yoga, contable, barbería y fotografía. Cada una tiene portada con foto de fondo (excepto yoga, que solo recibe la galería para no alterar su portada) y una franja de galería con 2 o 3 imágenes. Créditos en `demos/CREDITOS.md`.
- Las fotos se enlazan directo desde `images.unsplash.com` porque el entorno automático no puede descargarlas (error 403) ni abrirlas; si una no carga, se oculta sola y la página queda con sus ilustraciones.
- Validación: 25 páginas sin desplazamiento horizontal, errores de JavaScript ni 404 locales.

### Sugerencias pendientes para René
- Revisa en el navegador que todas las fotos carguen y se vean bien; no pude verlas desde aquí. Si alguna no te gusta, dime cuál y la cambio.
- La portada de Vapor Sur usa una foto de aguas termales de EE. UU. y la de Radal una casa de madera de Finlandia; son ilustrativas, conviene cambiarlas por fotos del sur de Chile cuando tengas las tuyas.
- Cuando tengas acceso a Unsplash desde un navegador, conviene descargar las fotos a cada demo para que la página no dependa de un sitio externo.
- Quedan sin foto real: centro cultural y navidad usan imágenes propias o antiguas; el portafolio sigue pendiente de rediseño (carrusel).

## 2026-11-12 (mejora diaria: demo de termas y spa)

Esta rama parte desde la del 11 de noviembre (solicitud #38, aún abierta, que a su vez incluye las #37, #36, #35, #34, #33, #32 y #31), para no duplicar trabajo ni generar conflictos.

### Currículum (`index.html`)
- Robustez: si JavaScript está desactivado o el navegador no soporta `IntersectionObserver`, las secciones con animación de entrada ya no quedan invisibles (`<noscript>` y respaldo en el script).
- Accesibilidad: con la preferencia del sistema "mayor contraste" (`prefers-contrast: more`), los textos grises y tenues se oscurecen.
- No se modificó texto, secciones, datos de contacto ni identidad visual.

### Revisión de demos y portafolio
- Se revisaron las 25 páginas (currículum, portafolio y 23 demos) a 320, 390 y 1440 px: sin desplazamiento horizontal, sin errores de JavaScript, sin 404, sin anclas rotas, aviso de datos ficticios en todas y páginas bajo 60 KB.
- Accesibilidad: cafetería, gimnasio, mascotas, plantas, sushi y velas no tenían la etiqueta `<main>`; se agregó (una por página, sin cambios visuales).

### Demo nueva
- `termas/`: Vapor Sur, termas ficticias en Futrono (noche volcánica, agua turquesa y cobre; tipografías Bodoni Moda y Mulish).
- Funciones: filtro de pozas por temperatura; armador de visita (fecha, turno, paquete, personas y extras) con recargos de fin de semana y noche, cupo simulado por turno, martes cerrado y pedido por WhatsApp que se bloquea si no hay cupo; estado abierto/cerrado y día resaltado según hora de Chile; preguntas frecuentes.
- Sin fotografías: ilustraciones SVG propias, porque `images.unsplash.com` sigue respondiendo 403 desde el entorno. Registrado en `CREDITOS.md`.
- Tarjeta en el portafolio (23 diseños) y captura `img/termas.jpg` (1200×800, 53 KB).

### Sugerencias pendientes para René
- Los cupos de Vapor Sur son una simulación determinista; un cliente real necesitaría un calendario conectado. Conviene decírselo al mostrar la demo.
- Verificar que el nombre "Vapor Sur" no coincida con un negocio real antes de usarlo con un cliente; los datos de salud de las preguntas frecuentes son genéricos y un cliente real debe validarlos.
- Agregar fotos de Unsplash verificadas (portada y pozas) cuando haya acceso al dominio.
- La captura se generó sin las tipografías de Google Fonts (bloqueadas) y muestra el aviso de demo; conviene regenerarla desde un navegador con acceso total.
- Currículum: agregar teléfono o LinkedIn y logros medibles si quieres; no se inventaron datos.
- Las solicitudes #31 a #38 siguen abiertas y encadenadas: conviene revisarlas y fusionarlas en orden.

## 2026-11-11 (mejora diaria: demo de hostal)

Esta rama parte desde la del 10 de noviembre (solicitud #37, aún abierta, que a su vez incluye la #36, la #35, la #34, la #33, la #32 y la #31), para no duplicar trabajo ni generar conflictos.

### Currículum (`index.html`)
- Formularios: `accent-color` con el azul del currículum, para que los controles nativos del formulario de WhatsApp (selectores, casillas) combinen con la identidad visual.
- No se modificó texto, secciones, datos de contacto ni identidad visual.

### Revisión de demos y portafolio
- Se revisaron las 24 páginas (currículum, portafolio y 22 demos) a 320, 390 y 1440 px: sin desplazamiento horizontal, sin errores de JavaScript, sin respuestas 404, sin anclas rotas, aviso de datos ficticios en todas las demos, páginas bajo 60 KB e imágenes bajo 300 KB. No hubo correcciones necesarias en las demos existentes.

### Demo nueva
- `hostal/`: Radal, hostal familiar ficticio en Valdivia (oliva, mostaza y teja; tipografías Caprasimo y Lexend).
- Funciones: armador de reserva (llegada, noches, personas, habitación y extras, con total en CLP, cupo por noche y solicitud por WhatsApp que se bloquea si no hay cupo); tira de cupos de 7 días; filtro de "qué hacer cerca" según cómo te muevas; preguntas frecuentes; estado de recepción abierta/cerrada y día resaltado según hora de Chile.
- Sin fotografías: ilustraciones SVG propias, porque `images.unsplash.com` sigue respondiendo 403 desde el entorno y no se podían verificar identificadores nuevos. No hay fotos nuevas que registrar en `CREDITOS.md`.
- Tarjeta en el portafolio (22 diseños) y captura `img/hostal.jpg` (1200×800, 69 KB).

### Sugerencias pendientes para René
- Los cupos de Radal son una simulación determinista (no hay base de datos); un cliente real necesitaría un calendario conectado o actualizado a mano. Conviene decírselo al mostrar la demo.
- Reemplazar las ilustraciones SVG de las demos sin fotos por fotos de Unsplash verificadas cuando haya acceso; en Radal bastaría una foto de fachada o de patio en portada.
- El nombre "Radal" es ficticio, pero es un árbol nativo y podría coincidir con algún negocio real; si lo usas con un cliente, verifica que no haya conflicto.
- Las capturas se generan sin las tipografías de Google Fonts (bloqueadas en el entorno); conviene regenerarlas desde un navegador con acceso total.
- Currículum: agregar teléfono o LinkedIn y logros medibles si quieres; no se inventaron datos.
- Las solicitudes #31 a #37 siguen abiertas y encadenadas: conviene revisarlas y fusionarlas en orden para que esta no crezca más.

## 2026-11-10 (mejora diaria: demo de heladería artesanal)

Esta rama parte desde la del 9 de noviembre (solicitud #36, aún abierta, que a su vez incluye la #35, la #34, la #33, la #32 y la #31), para no duplicar trabajo ni generar conflictos.

### Currículum (`index.html`)
- Estabilidad visual: `scrollbar-gutter: stable` evita que el contenido "salte" cuando aparece o desaparece la barra de desplazamiento.
- Móvil: color de resaltado al tocar enlaces y botones (`-webkit-tap-highlight-color`) acorde al azul del currículum, en vez del gris por defecto.
- No se modificó texto, secciones, datos de contacto ni identidad visual.

### Revisión de demos y portafolio
- Se revisaron las 23 páginas (currículum, portafolio y 21 demos) a 320, 390 y 1440 px: sin desplazamiento horizontal, sin errores de JavaScript, sin respuestas 404, sin anclas rotas, aviso de datos ficticios en todas las demos y páginas bajo 60 KB. No hubo correcciones necesarias en las demos existentes.

### Demo nueva
- `heladeria/`: Maqui, heladería artesanal ficticia en Panguipulli (ciruela, maqui, rosa y limón; tipografías Bagel Fat One y Nunito Sans).
- Funciones: armador de helado (formato, sabores según el formato y toppings, con vista previa, total en CLP y pedido por WhatsApp); carta de 14 sabores filtrable (cremas / sorbetes sin lácteos); estado abierto/cerrado y día resaltado según hora de Chile.
- Sin fotografías: ilustraciones SVG propias, porque `images.unsplash.com` sigue respondiendo 403 desde el entorno y no se podían verificar identificadores nuevos. No hay fotos nuevas que registrar en `CREDITOS.md`.
- Tarjeta en el portafolio (21 diseños) y captura `img/heladeria.jpg` (1200×800, 61 KB).

### Sugerencias pendientes para René
- Reemplazar las ilustraciones de las demos sin fotos (Maqui, Cuarto Claro, Lenga, Lleuque, taller, barbería, Mañío, Aire Sur) por fotos de Unsplash verificadas cuando haya acceso; en Maqui conviene una foto de portada de helados reales.
- Los precios y sabores de Maqui son de ejemplo; un cliente real debería ajustar el aviso de alérgenos (frutos secos, lácteos) con su propia información.
- Las capturas se generan sin las tipografías de Google Fonts (bloqueadas en el entorno); conviene regenerarlas desde un navegador con acceso total.
- Currículum: agregar teléfono o LinkedIn y logros medibles si quieres; no se inventaron datos.
- Las solicitudes #31 a #36 siguen abiertas y encadenadas: conviene revisarlas y fusionarlas en orden para que esta no crezca más.

## 2026-11-09 (mejora diaria: demo de estudio fotográfico)

Esta rama parte desde la del 8 de noviembre (solicitud #35, aún abierta, que a su vez incluye la #34, la #33, la #32 y la #31), para no duplicar trabajo ni generar conflictos.

### Currículum (`index.html`)
- Metaetiquetas: se agrega `og:site_name` para que al compartir el enlace se muestre el nombre.
- Robustez en móvil: `overflow-wrap: break-word` en el cuerpo, para que correos o textos largos no provoquen desplazamiento horizontal a 320 px.
- No se modificó texto, secciones, datos de contacto ni identidad visual.

### Revisión de demos y portafolio
- Se revisaron las 22 páginas a 320, 390 y 1440 px: sin desplazamiento horizontal, sin errores de JavaScript, sin enlaces, anclas ni imágenes locales rotas, aviso de datos ficticios en todas las demos y páginas bajo 60 KB. No hubo correcciones necesarias en las demos existentes.

### Demo nueva
- `fotografia/`: Cuarto Claro, estudio fotográfico ficticio en Valdivia (negro, cobalto y hueso; tipografías Syne y Albert Sans).
- Funciones: armador de sesión (tipo, horas, fotos editadas y extras, con total en CLP y envío por WhatsApp); comparador deslizable de foto sin editar / editada; galería filtrable por categoría; calendario de reserva con días y horas libres; estado abierto/cerrado según hora de Chile.
- Sin fotografías: ilustraciones SVG propias, porque `images.unsplash.com` sigue respondiendo 403 desde el entorno y no se podían verificar identificadores nuevos.
- Tarjeta en el portafolio (20 diseños) y captura `img/fotografia.jpg` (1200×800, 73 KB).

### Sugerencias pendientes para René
- Reemplazar las ilustraciones de las demos sin fotos (Cuarto Claro, Lenga, Lleuque, taller, barbería, Mañío, Aire Sur) por fotos de Unsplash verificadas cuando haya acceso; en esta demo bastaría cambiar los `<use>` de la galería por `<img>`.
- Los nombres de las personas del equipo de Cuarto Claro son ficticios y están rotulados así.
- Currículum: agregar teléfono o LinkedIn y logros medibles si quieres; no se inventaron datos.
- Las capturas se generan sin las tipografías de Google Fonts (bloqueadas en el entorno); conviene regenerarlas desde un navegador con acceso total.

## 2026-11-08 (mejora diaria: demo de estudio contable)

Esta rama parte desde la del 7 de noviembre (solicitud #34, aún abierta, que a su vez incluye la #33, la #32 y la #31), para no duplicar trabajo ni generar conflictos.

### Currículum (`index.html`)
- Accesibilidad: los separadores "·" de la línea de títulos se marcan como decorativos (`aria-hidden`), para que los lectores de pantalla no los lean.
- No se modificó texto, secciones, datos de contacto ni identidad visual.

### Revisión de demos y portafolio
- Se revisaron las 21 páginas a 320, 390 y 1440 px: sin desplazamiento horizontal, sin errores de JavaScript, sin enlaces, anclas ni imágenes locales rotas, aviso de datos ficticios en todas las demos y páginas bajo 60 KB. No hubo correcciones necesarias en las demos existentes.

### Demo nueva
- `contable/`: Lenga Asesorías, estudio contable y tributario ficticio en Paillaco (burdeos, latón y papel; tipografías Newsreader y Schibsted Grotesk).
- Funciones: cotizador de plan mensual (tipo de contribuyente, documentos, trabajadores y agregados, con neto y total con IVA) y envío por WhatsApp; calculadora de IVA neto/bruto; lista de documentos con avance y aviso por WhatsApp; reserva de reunión con días y horas disponibles; estado abierto/cerrado según hora de Chile.
- Sin fotografías: ilustraciones SVG/CSS propias, porque `images.unsplash.com` sigue respondiendo 403 desde el entorno.
- Tarjeta en el portafolio (19 diseños) y captura `img/contable.jpg` (1200×800, 81 KB).

### Sugerencias pendientes para René
- Reemplazar las ilustraciones de las demos sin fotos (Lenga, Lleuque, taller, barbería, Mañío, Aire Sur) por fotos de Unsplash verificadas cuando haya acceso.
- Las fechas del calendario tributario de Lenga (día 12, día 20 en línea, abril) son referenciales; un cliente real debe confirmarlas cada año.
- Currículum: agregar teléfono o LinkedIn y logros medibles si quieres; no se inventaron datos.
- Las capturas se generan sin las tipografías de Google Fonts (bloqueadas en el entorno); conviene regenerarlas desde un navegador con acceso total.

## 2026-11-07 (mejora diaria: demo de ferretería)

Esta rama parte desde la del 6 de noviembre (solicitud #33, aún abierta, que a su vez incluye la #32 y la #31), para no duplicar trabajo ni generar conflictos.

### Currículum (`index.html`)
- Impresión: los títulos de sección y de cargo ya no quedan solos al final de una página (`break-after: avoid`) y se evitan líneas sueltas (huérfanas y viudas).
- Accesibilidad: en modo de alto contraste de Windows, el anillo de foco usa el color del sistema.
- No se modificó texto, secciones, datos de contacto ni identidad visual.

### Revisión de demos y portafolio
- Se revisaron las 20 páginas a 320, 390 y 1440 px: sin desplazamiento horizontal, sin errores de JavaScript, sin enlaces, anclas ni imágenes locales rotas, aviso de datos ficticios en todas las demos y páginas bajo 60 KB. No hubo correcciones necesarias en las demos existentes.

### Demo nueva
- `ferreteria/`: Lleuque, ferretería ficticia en Río Bueno (azul petróleo, rojo óxido y papel; tipografías Bricolage Grotesque, Public Sans y DM Mono).
- Funciones: calculadora de materiales (cerco, radier, pintura de muros, cajones de huerto) con holgura opcional y total en CLP; catálogo de 29 productos con filtros y búsqueda; pedido con cantidades, entrega (despacho urbano gratis desde $60.000) y envío por WhatsApp sin número fijo; estado abierto/cerrado según hora de Chile.
- Sin fotografías: ilustraciones SVG propias, porque `images.unsplash.com` sigue respondiendo 403 desde el entorno y no se podían verificar identificadores nuevos.
- Tarjeta en el portafolio (18 diseños) y captura `img/ferreteria.jpg` (1200×800, 103 KB).

### Sugerencias pendientes para René
- Reemplazar las ilustraciones de Lleuque (y de taller, barbería, Mañío y Aire Sur) por fotos reales o de Unsplash verificadas cuando haya acceso a `images.unsplash.com`.
- Currículum: agregar teléfono o LinkedIn y logros medibles si quieres; no se inventaron datos.
- Las capturas del portafolio se generan sin las tipografías de Google Fonts (bloqueadas en el entorno); conviene regenerarlas desde un navegador con acceso total.
- Las cantidades de la calculadora de Lleuque son aproximadas; un cliente real debería validarlas con su propio maestro.

## 2026-11-06 (mejora diaria: demo de yoga y pilates)

Esta rama parte desde la del 5 de noviembre (solicitud #32, aún abierta, que a su vez incluye la #31), para no duplicar trabajo ni generar conflictos.

### Currículum (`index.html`)
- Accesibilidad del formulario de contacto: anillo de foco visible (3 px) en los campos y alto mínimo de 44 px en cada campo.
- No se modificó texto, secciones, datos de contacto ni identidad visual.

### Revisión de demos y portafolio
- Se revisaron las 19 páginas a 320, 390 y 1440 px: sin desplazamiento horizontal, sin errores de JavaScript, sin enlaces, anclas ni imágenes locales rotas, aviso de datos ficticios en todas las demos y páginas bajo 60 KB. No hubo correcciones necesarias en las demos existentes.

### Demo nueva
- `yoga/`: Aire Sur, estudio ficticio de yoga y pilates en Futrono (verde bosque, arcilla y salvia; tipografías Gloock y Figtree).
- Funciones: horario semanal con pestañas de día y filtros por disciplina, nivel y momento del día; cupos que bajan al reservar (lista de espera al llenarse); reserva por WhatsApp sin número fijo; pausa guiada de respiración (inhala 4 s, exhala 6 s) que respeta la reducción de movimiento; próxima clase y estado abierto/cerrado según hora de Chile; planes en CLP.
- Sin fotografías: ilustraciones SVG/CSS propias (paisaje del lago, mapa), porque `images.unsplash.com` responde 403 desde el entorno y no se podían verificar identificadores nuevos.
- Tarjeta en el portafolio (17 diseños) y captura `img/yoga.jpg` (1200×800, 58 KB).

### Sugerencias pendientes para René
- Reemplazar las ilustraciones de Aire Sur (y de taller, barbería y Mañío) por fotos reales o de Unsplash verificadas cuando haya acceso a `images.unsplash.com`.
- Currículum: agregar teléfono o LinkedIn y logros medibles si quieres; no se inventaron datos.
- Las capturas del portafolio se generan sin las tipografías de Google Fonts (bloqueadas en el entorno); conviene regenerarlas desde un navegador con acceso total.
- Aire Sur podría ofrecerse a estudios de yoga, pilates, danza o terapias de Los Ríos; evaluar sumar pago en línea si el cliente lo pide.

## 2026-11-05 (mejora diaria: demo de artesanía en madera)

Esta rama parte desde la del 4 de noviembre (solicitud #31, aún abierta), para no duplicar trabajo ni generar conflictos.

### Currículum (`index.html`)
- Áreas táctiles: los enlaces "Ver servicios de soporte" y "Ver portafolio de páginas", el nombre de la barra superior y el botón PDF pasan a tener al menos 44 px de alto (mejor uso en celular, WCAG 2.5.8).
- No se modificó texto, secciones, datos de contacto ni identidad visual.

### Revisión de demos y portafolio
- Se revisaron las 18 páginas a 320, 390 y 1440 px: sin desplazamiento horizontal, sin errores de JavaScript, sin imágenes ni enlaces locales rotos, aviso de datos ficticios en todas las demos, ninguna foto sobre 300 KB y todas las páginas bajo 60 KB. No hubo correcciones necesarias en las demos existentes.

### Demo nueva
- `madera/`: Mañío, taller ficticio de artesanía en madera nativa en Panguipulli (nogal oscuro, cobre y musgo; tipografías Fraunces y Karla).
- Funciones: armador de piezas (tipo, madera, medidas con deslizadores, acabado, grabado y entrega) con vista previa dibujada y precio estimado en CLP, catálogo filtrable que precarga el armador, envío del diseño por WhatsApp sin número fijo, estado abierto/cerrado según horario de Chile y preguntas frecuentes.
- Sin fotografías: ilustraciones SVG/CSS propias, porque `images.unsplash.com` no es accesible desde el entorno y no se podían verificar identificadores nuevos.
- Tarjeta en el portafolio (16 diseños) y captura `img/madera.jpg` (1200×800, 73 KB).

### Sugerencias pendientes para René
- Reemplazar las ilustraciones de Mañío (y de taller y barbería) por fotos reales o de Unsplash verificadas cuando haya acceso a `images.unsplash.com`.
- Currículum: agregar teléfono o LinkedIn y logros medibles si quieres; no se inventaron datos.
- Las capturas del portafolio se generan sin las tipografías de Google Fonts (bloqueadas en el entorno); conviene regenerarlas desde un navegador con acceso total.
- Revisar si quieres que el armador de Mañío calcule también plazos según la carga del taller.

## 2026-11-04 (mejora diaria: demo de taller mecánico)

### Currículum (`index.html`)
- Anclas del menú: el margen de desplazamiento sube de 16 a 80 px para que los títulos de sección no queden tapados por la barra fija (64 px).
- Contraste: marcadores de la línea de experiencia pasan de #8A93A3 a #7A8497 (mejor contraste para elementos gráficos, WCAG 1.4.11).
- No se modificó texto, secciones, datos de contacto ni identidad visual.

### Revisión de demos y portafolio
- Se revisaron las 15 páginas a 320, 390 y 1440 px: sin desplazamiento horizontal, sin errores de JavaScript, sin enlaces ni imágenes locales rotas, aviso de datos ficticios presente en todas, ninguna foto sobre 300 KB y todas las páginas bajo 60 KB. No hubo correcciones necesarias.

### Demo nueva
- `taller/`: Newen, taller mecánico ficticio en La Unión (grafito, amarillo seguridad y hueso; tipografías Big Shoulders Display e IBM Plex Sans).
- Funciones: cotizador por tipo de vehículo y servicio, agenda de día y hora con horario real de Chile, envío por WhatsApp sin número fijo, guía interactiva de luces del tablero, estado abierto/cerrado en vivo.
- Sin fotografías: ilustraciones SVG/CSS propias, porque `images.unsplash.com` no es accesible desde el entorno y no se podían verificar identificadores nuevos.
- Tarjeta en el portafolio (15 diseños) y captura `img/taller.jpg`.

### Sugerencias pendientes para René
- Reemplazar las ilustraciones del taller por fotos reales (propias o de Unsplash verificadas) cuando se habilite `images.unsplash.com`.
- Currículum: considerar agregar teléfono o LinkedIn y logros medibles (no se inventaron datos).
- Las capturas del portafolio se generan sin las tipografías de Google Fonts (bloqueadas en el entorno); regenerarlas desde un navegador con acceso total para fidelidad exacta.

## 2026-11-03 (propuesta Celeste: sin cursiva, contraste y panel de fotos)

- Se reemplazan las tipografías cursivas e itálicas por Dosis (la del logo) y Cormorant recta.
- Paletas Bosque, Laguna, Océano y Roca: franjas más oscuras con texto blanco para que se lea bien.
- Aros y prendedores se leen desde `piezas.json`; nuevo panel `admin/` (Sveltia CMS) para que Celeste suba fotos, cambie nombres y ordene las piezas desde el celular.
- Fotos de aros movidas a `img/piezas/`.

## 2026-10-29 (Estrella Austral: paleta roja, sin packs y con SEO)

- `navidad/`: nueva paleta navideña (rojos, dorado, acento verde pino y nieve), reemplazando el verde y crema.
- Se eliminan los packs; se agrega la sección "Nosotros" (presentación de la empresa) y botones "Cotizar" en cada servicio que preseleccionan el formulario.
- Formulario con servicio de interés y comuna; nieve animada en la portada (se desactiva con reducción de movimiento).
- SEO: título y descripción orientados a búsquedas locales, URL canónica, Open Graph, datos estructurados LocalBusiness y espacios comentados para Google Analytics 4 y Search Console.
- Tarjeta del portafolio y captura actualizadas.

## 2026-10-29 (demo nueva: decoración navideña, prioritaria)

### Portafolio de demos
- Demo nueva `navidad/`: Estrella Austral, decoración navideña ficticia en Valdivia y alrededores, pensada para replicarse en WordPress con Astra y Elementor (incluye comentario guía en el HTML).
- Secciones: encabezado transparente, portada con luces titilantes y guirnalda, cinta animada, servicios, cómo trabajamos, galería con filtros y visor, packs que se preseleccionan en el formulario, opiniones de ejemplo, preguntas frecuentes, contacto con formulario a WhatsApp (número de ejemplo) y pie.
- Fotos de Unsplash gratuitas, enlazadas desde images.unsplash.com: las 8 indicadas originalmente no se pudieron abrir desde el entorno, por lo que se usaron equivalentes verificadas.
- Tarjeta en primer lugar del portafolio, cifra de diseños actualizada y créditos registrados.

### Sugerencias pendientes para René
- Regenerar la captura `demos/img/navidad.jpg` con fotos cuando se habilite `images.unsplash.com` (hoy muestra el arco sin la foto).
- Si prefieres exactamente las fotos que elegiste, envíame sus enlaces de imagen o habilita el dominio para reemplazarlas.

## 2026-10-29 (contacto por WhatsApp, a pedido de René)

- Currículum y portafolio: botón flotante de WhatsApp (+56 9 7798 7960) y formulario de consulta (nombre, negocio, qué necesita, plazo y detalle) que abre WhatsApp con el mensaje listo.
- Currículum: la sección de contacto muestra correo y WhatsApp; el formulario y el botón flotante no aparecen en la versión PDF.

## 2026-10-29 (centro cultural rediseñado como sitio informativo, a pedido de René)

### Portafolio de demos
- `centro-cultural/` pasa de escuela de talleres (Casa Vertiente) a sitio institucional e informativo: Ribera, Centro Cultural de Valdivia (ficticio).
- Estilo sobrio: negro, blanco y carmín; tipografías Archivo y Newsreader.
- Contenido: exposiciones destacadas en carrusel, "Hoy en Ribera", exposiciones en exhibición y próximas, agenda con filtros por tipo y descarga al calendario, visita (horario con estado abierto/cerrado, entrada, cómo llegar, accesibilidad), educación y mediación, salas, noticias y boletín.
- Se actualizan la tarjeta del portafolio y los créditos.

## 2026-10-29 (demo nueva: centro cultural, a pedido de René)

### Portafolio de demos
- Demo nueva `centro-cultural/`: Casa Vertiente, centro de artes ficticio en Valdivia (cobalto, magenta y amarillo; tipografías Syne y Work Sans).
- Funciones: cartelera con filtros por disciplina, público y gratuidad, descarga de eventos al calendario (.ics), talleres con cupos y lista de espera, ficha de inscripción con validación de edad, programa de visitas mediadas para escuelas, convocatorias con cuenta regresiva y horario que marca el día actual.
- Se agrega su tarjeta al portafolio (8 diseños) y los créditos de fotos.

### Sugerencias pendientes para René
- Esta demo sirve como pieza para ofrecer sitios a centros culturales, municipios, escuelas de arte y agrupaciones; evaluar una versión más simple para agrupaciones pequeñas.
- Regenerar la miniatura con fotos cuando se habilite `images.unsplash.com`.

## 2026-10-29 (rediseño de currículum y demo de cabañas, a pedido de René)

### Currículum (`index.html`)
- Rediseño completo con identidad más sobria: azul marino y azul institucional, tipografías Inter e Instrument Serif; se eliminan las manchas de color y la cinta animada.
- Nuevas secciones: ficha de cargo actual, cifras de trayectoria, perfil profesional y competencias agrupadas (gestión pública y cultural, tecnología, formación y comunicación).
- Experiencia en viñetas; el cargo actual se complementa con funciones informadas por René (FAE, SLEP y municipios, compras públicas, convenios, presupuesto, ACCIONA/SIRAC y Revista Acciona Los Ríos 2026). El trabajo freelance suma sitios en GitHub Pages y reparación de notebooks.
- Botón para descargar el CV en PDF; la versión impresa queda en 3 páginas A4.

### Demo de cabañas
- Rediseño completo "Alerce Dormido": paleta azul petróleo, verde río y latón (reemplaza crema y terracota), tipografías DM Serif Display y Manrope.
- Fotografías de Unsplash enlazadas directamente, buscador en portada, calculadora de estadía con extras y descuentos, envío de la solicitud por WhatsApp sin número fijo, preguntas frecuentes y mapa ilustrativo.
- Nueva miniatura en el portafolio (generada sin fotos, porque el entorno no puede descargarlas).

### Sugerencias pendientes para René
- Revisar que las funciones del cargo actual estén redactadas como te acomoda.
- Agregar teléfono o LinkedIn al currículum si quieres que aparezcan.
- Regenerar la miniatura de cabañas con fotos cuando se habilite `images.unsplash.com`.

## 2026-10-29 (integración manual: demos con fotografías)

### Portafolio de demos
- Se integran las 6 demos originales con fotografías (antes en `~/proyectos/portafolio`, servidas con Docker): Kaiyō Sushi Bar, Forja Gym, Grano & Calma (cafetería), Luz de Cera (velas), Raíz Verde (plantas) y Pata Feliz (mascotas).
- La demo simple de cafetería (Café Lluvia Tibia) se reemplaza por Grano & Calma. Se mantiene Cabañas Alerce Dormido.
- `/demos/index.html` pasa a ser el portafolio "Werex Studio", con tarjeta nueva para cabañas (7 en total), aviso de datos ficticios, correo real de contacto, enlace al currículum y créditos de fotos.
- Barras de navegador de las tarjetas: se quitan dominios `.cl` que podrían corresponder a negocios reales.
- Cada demo nueva lleva un aviso fijo "Propuesta de diseño de ejemplo; datos ficticios" con enlace de vuelta al portafolio.
- 7 fotos de más de 300 KB recomprimidas; se corrige desplazamiento horizontal en móvil de gimnasio y mascotas.
- Créditos de fotografías (Unsplash) en `/demos/CREDITOS.md`.

### Sugerencias pendientes para René
- Las direcciones de ejemplo están en Santiago (Providencia, etc.); evaluar cambiarlas a Valdivia u otras comunas de Los Ríos para el nicho local.
- El número de WhatsApp de Pata Feliz (+56 9 5555 1234) podría pertenecer a alguien real; conviene reemplazarlo por un enlace sin número antes de mostrarlo a clientes.

## 2026-10-29

### Currículum (`index.html`)
1. Metaetiquetas: descripción, Open Graph, `theme-color` y favicon propio (monograma "RC" en SVG).
2. Accesibilidad y estilos: foco visible en enlaces, mayor contraste en la etiqueta "Desde noviembre 2017" (coral oscurecido para WCAG AA), cinta animada marcada como decorativa (`aria-hidden`) y hoja de estilos para imprimir o guardar en PDF.
3. Enlace discreto "Portafolio de páginas web" hacia `/demos/` (botón secundario en la portada y enlace en el pie).

No se modificó ningún texto, sección, dato de contacto ni tipografía/color de la identidad.

### Portafolio de demos
- Se crea `/demos/` con `index.html` (una tarjeta por demo).
- Demo 1: `cabanas/` — Cabañas Alerce Dormido (cabañas y turismo; verde bosque y terracota), con testimonios rotulados como ejemplo y WhatsApp ficticio.
- Demo nueva: `cafeteria/` — Café Lluvia Tibia (gastronomía y cafetería; espresso, ámbar y crema), con carta por pestañas accesibles.
- No hubo demos previas que revisar.

### Sugerencias pendientes para René
- Agregar un resumen profesional corto y logros medibles en el currículum (no se inventaron).
- Evaluar un enlace "Portafolio" también en la barra de navegación (en móvil no cabe sin recargar la barra).
- Reemplazar el número ficticio de WhatsApp si alguna demo se usa con un cliente real.
- Considerar subir fotos propias de proyectos reales (con permiso) a las demos.
