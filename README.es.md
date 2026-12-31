# Bóveda de memoria de la empresa

La Bóveda de memoria de la empresa responde preguntas sobre una empresa citando sus propios documentos palabra por palabra, con una cita en cada respuesta, para propietarios y equipos pequeños.

![Vista previa de la herramienta: panel de la bóveda y panel de respuesta con una línea de cita](assets/preview.svg)

**Pruébelo:** https://oviainc.github.io/firm-memory-vault/

## Lo que construimos

Construimos esta bóveda para un problema sencillo que toda pequeña empresa conoce: la respuesta existe en algún lugar de una política, una nota de precios, unas condiciones o un procedimiento, pero encontrar la redacción exacta lleva más tiempo del que la pregunta merece. La Bóveda de memoria de la empresa guarda esos documentos en un solo lugar y devuelve la redacción en segundos.

La búsqueda es extractiva y local: la herramienta encuentra y cita pasajes de sus propios documentos, no genera texto nuevo y nada sale del dispositivo.

Con esta herramienta, nosotros:

- Añadimos un **documento** con un título y texto pegado, en minutos, o cargamos un archivo de texto plano (.txt o .md) leído localmente en el dispositivo
- Damos a cada documento su **propio idioma**, español, inglés o francés, para que una política en francés y unas condiciones en español convivan en la misma bóveda
- Nombramos un **responsable del documento** para cada documento, la persona que lo mantiene al día, y definimos su fecha **revisar antes del** : el responsable y las fechas figuran en la lista de documentos, se definen o se borran desde la lista en cualquier momento, un botón **Marcar como revisado** registra el día en que el responsable lo comprobó y toma la próxima fecha de revisión, el panel cuenta los documentos por revisar, y una vista **Por revisión** reparte cada documento entre vencido, vence en 30 días, al día, o sin fecha definida, para que un documento que nadie mantiene al día se vea como tal
- Vemos una **marca de revisión vencida en la cita** cada vez que un pasaje citado viene de un documento que pasó su fecha de revisión, en la respuesta y en la respuesta impresa, porque una cita puede ser exacta y aun así estar vencida
- Hacemos una **pregunta** con palabras sencillas y recibimos los mejores pasajes coincidentes, citados palabra por palabra desde los documentos guardados
- Llevamos un **registro de preguntas con sus resultados**: cada pregunta hecha se registra como respondida desde los documentos o sin respuesta encontrada, una vista **Preguntas por resultado** reparte el registro, y una lista **Preguntas sin respuesta** agrupa cada pregunta sin respuesta según cuántas veces se hizo, con la fecha de la última vez, para que el documento que falta lo nombren las propias preguntas
- Releemos las **preguntas por mes**: una vista **Preguntas por mes** agrupa cada pregunta del registro según el mes civil en que se hizo, el mes más reciente primero, con su número de preguntas, su parte del registro, su número de respondidas y su número sin respuesta en cada mes, las preguntas que no llevan ninguna fecha utilizable quedando aparte al final, para que un mes en que las preguntas aumentaron, o en que las respuestas retrocedieron, se lea en el propio registro, mes contra mes
- Releemos las **preguntas por día de la semana**: una vista **Preguntas por día de la semana** agrupa cada pregunta del registro según el día de la semana en que se hizo, de lunes a domingo, con su número de preguntas, su parte del registro, su número de respondidas y su número sin respuesta en cada día, las preguntas que no llevan ninguna fecha utilizable quedando aparte al final, para que un día en que las preguntas se concentran, o en que las respuestas retroceden, se lea en el propio registro, día contra día
- Releemos los **documentos por idioma**: una vista **Documentos por idioma** agrupa cada documento según el idioma en el que está escrito, con su número de documentos, su parte de la bóveda, su número de palabras y su número de documentos vencidos para revisión en cada idioma, inglés, francés y español, un idioma que aún no guarda ningún documento quedando en cero, para que un idioma en el que la bóveda aún no sabe responder sea visible como exactamente eso
- Releemos los **documentos por responsable**: una vista **Documentos por responsable** agrupa cada documento según la persona que lo mantiene al día, con su número de documentos, su parte de la bóveda, su número de palabras y su número de documentos vencidos para revisión bajo cada responsable, los documentos que no llevan ningún responsable quedando aparte al final, para que un documento que nadie mantiene al día se vea como exactamente eso
- Releemos los **documentos por última revisión**: una vista **Documentos por última revisión** agrupa cada documento según cuándo se comprobó por última vez, revisado en los últimos 30 días, hace 31 a 90 días, hace 91 a 365 días, hace más de 365 días, o sin fecha de revisión todavía, con su número de documentos, su parte de la bóveda, su número de palabras y su número de documentos vencidos para revisión en cada tramo, para que un documento comprobado la semana pasada y un documento nunca comprobado se vean aparte
- Vemos una **cita en cada pasaje**, que nombra el título del documento fuente, para que cualquier respuesta se compruebe en el original de un vistazo
- Leemos un **mensaje claro cuando no hay coincidencia**, en el idioma de la interfaz, en lugar de una respuesta inventada
- Vemos la **lista de documentos y su número** en todo momento, con el recuento de palabras de la bóveda y un control para eliminar cada documento
- Abrimos con una **empresa ficticia de demostración**, Verano Studio, cuyos documentos de demostración en inglés, francés y español llevan un aviso claramente indicado, para que la primera pregunta ya tenga de dónde responder; un clic borra la demostración para siempre y empieza de vacío
- Cargamos **tres documentos de ejemplo** con un clic para probar la bóveda al momento: una política de devoluciones en inglés, horarios y servicios en francés, y condiciones de entrega en español, cada uno marcado con claridad como ejemplo
- Ponemos el **nombre del negocio** en la línea del encabezado y en las respuestas impresas, para que la bóveda se lea como el negocio al que pertenece
- Imprimimos una respuesta como página limpia desde el navegador
- Exportamos o importamos una **copia de seguridad JSON** del nombre del negocio y de cada documento, y el registro de preguntas con el resultado de cada pregunta hecha, para mover la bóveda a otro dispositivo o guardarla a salvo sin conexión

## Para quién la construimos

Para propietarios, responsables y equipos pequeños que responden una y otra vez las mismas preguntas desde sus propios documentos: devoluciones, horarios, condiciones de entrega, garantías, procedimientos y normas internas. Sobre todo para equipos que trabajan en más de un idioma y quieren la redacción exacta, no una paráfrasis, en cada ocasión.

## Idiomas, como debe ser

La interfaz lleva el conjunto completo de idiomas de OVIA: un **selector de 76 idiomas**, el inglés como fuente, los textos de interfaz en francés y español redactados a mano, y los otros 73 idiomas pasando por el mismo flujo de traducción que el sitio de OVIA. Cada documento lleva también **su propio idioma**, inglés, francés o español, elegido al añadirlo, y las respuestas, el mensaje cuando no hay coincidencia y la introducción de las respuestas están redactados en esos tres idiomas, sin pasar por una traducción automática palabra por palabra. El texto de los documentos queda tal como se pegó, en el idioma en que el documento fue escrito.

## Cómo funciona la ventaja

- **Sus documentos se acumulan aquí.** Cada política, hoja de condiciones y procedimiento añadido hace más rápida la siguiente respuesta. Ese conjunto creciente y estructurado de las propias palabras de la empresa crea un costo de cambio que ninguna carpeta vacía puede igualar.
- **La profundidad de idiomas es el nicho.** La mayoría de las herramientas documentales tratan los demás idiomas como una fina capa de traducción. Redactamos todo el flujo y los mensajes en español, inglés y francés desde el principio, cada documento conserva su propio idioma, y la interfaz lleva 76 idiomas.
- **Las citas crean confianza.** Cada pasaje nombra su documento fuente, así que la bóveda nunca pide confianza ciega. Comprobar una respuesta lleva segundos, y ese hábito mantiene la bóveda en uso diario.
- **La redacción exacta se refuerza.** Como las respuestas citan los documentos palabra por palabra, la bóveda premia mantener los documentos al día: el documento se actualiza una vez, y cada respuesta futura lo sigue.
- **La cobertura también se relee por idioma.** Cada documento se agrupa según el idioma en el que está escrito, con las palabras y el número de vencidos en cada idioma, un idioma sin documento quedando en cero, para que lo que la bóveda sabe responder, y en qué idioma, se lea en su propio registro, no en la memoria.
- **La responsabilidad también se relee, no se supone.** Cada documento se agrupa según la persona que lo mantiene al día, con las palabras y el número de vencidos bajo cada nombre, los documentos sin responsable quedando aparte, para que quién carga el trabajo vencido, y qué documentos no cargan a nadie, se lea en su propio registro, no en la memoria.
- **La frescura también se relee, no se supone.** Cada documento se agrupa según cuándo se comprobó por última vez, en los tramos que las guías de revisión prescriben, los documentos sin fecha de revisión quedando en su propio tramo, para que lo fresca que está realmente la bóveda, y qué documentos nunca se han comprobado, se lea en su propio registro, no en la memoria.
- **La semana también se relee, no se promedia.** Cada pregunta se agrupa según el día de la semana en que se hizo, con sus números de respondidas y sin respuesta en ese día, las preguntas sin fecha utilizable quedando aparte, para que qué día trae las preguntas, y qué día las deja sin respuesta, se lea en su propio registro, no en la memoria.
- **El tiempo también se relee, no se totaliza.** Cada pregunta se agrupa según el mes en que se hizo, con sus números de respondidas y sin respuesta en ese mes, las preguntas sin fecha utilizable quedando aparte, para que cómo se movieron la demanda y la cobertura, mes contra mes, se lea en su propio registro, no en la memoria.
- **Una pregunta sin respuesta también forma parte del registro.** Cada pregunta se registra con su resultado, y las preguntas sin respuesta se agrupan según cuántas veces se hicieron, para que lo que la bóveda aún no sabe responder se lea en su propio registro, no en la memoria, y el próximo documento por añadir lo nombre la demanda.
- **La fecha de revisión también forma parte del registro.** Un documento sin responsable y sin fecha de revisión es una respuesta que nadie respalda. El responsable, la fecha de última revisión y la próxima fecha están en el mismo registro que el texto, la vista Por revisión mantiene visible el grupo vencido, y la propia cita marca un pasaje cuyo documento pasó su fecha, para que la redacción vencida se nombre en lugar de creerse en silencio.
- **Se integra en el trabajo diario.** Responder preguntas de clientes y del equipo no es una tarea aislada; es el ritmo de llevar el negocio. Una herramienta situada en ese ritmo permanece.
- **La gente la ve.** Las respuestas impresas llevan el nombre del negocio y la cita de la fuente, así que la bóveda muestra su valor cada vez que una respuesta se comparte.

## Local ante todo y privada

No hay cuenta ni servidor. Todo se guarda solo en el almacenamiento local del navegador, en el dispositivo donde se usa, bajo una única clave de almacenamiento. Nada se envía a ningún lugar. La búsqueda ocurre en el dispositivo: los documentos se dividen en pasajes, los pasajes se puntúan según las palabras de la pregunta y se muestran los mejores pasajes. Exporte una copia de seguridad con regularidad e impórtela en otro dispositivo cuando lo necesite.

## Usarla

Abra la herramienta, añada el nombre del negocio, pegue el primer documento o cargue los documentos de ejemplo, y haga la primera pregunta. Ningún registro se interpone en el camino.

## La versión gestionada: The Firm Remembers

La Bóveda de memoria de la empresa es la puerta de entrada gratuita a **The Firm Remembers**, el sistema de OVIA para la memoria empresarial. La bóveda cubre a una persona, un dispositivo y un conjunto de documentos. The Firm Remembers lleva la misma idea más lejos para todo un negocio: el conjunto documental compartido por todo el equipo, mantenido al día a medida que cambian políticas y condiciones, y respuestas disponibles donde ocurre el trabajo, construidas desde los registros que ya se guardan aquí. La bóveda sigue siendo gratuita en cualquier caso; el sistema gestionado está simplemente ahí cuando un solo dispositivo y un solo par de manos ya no bastan.

## Licencia

MIT, ver `LICENSE`.
