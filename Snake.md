Documento de diseño del juego
Un documento de diseño del juego (GDD) sirve como modelo o plan maestro para crear un juego. Describe la visión general de un juego, así como los detalles. También se incluyen aspectos prácticos, como un cronograma que enumera cuándo se completarán ciertas características, una lista de miembros y responsabilidades del equipo, y planes para probar y lanzar el juego. Un GDD puede proporcionar claridad y enfoque, además sirve como guía y referencia para la persona o personas que trabajan en el desarrollo del juego. Para ser más efectivo, el GDD debe ser lo más completo posible antes de que comience el proceso de desarrollo. Dependiendo de la flexibilidad de los desarrolladores, se puede permitir una cierta cantidad de modificaciones durante el desarrollo, y es posible que se deban hacer varios ajustes después de obtener retroalimentación de los usuarios del juego.

No hay un formato estándar para los documentos de diseño del juego; una búsqueda en Internet proporcionará muchas plantillas para una variedad de escenarios de desarrollo. Las plantillas de GDD a menudo contienen una lista con viñetas de temas o preguntas. En este documento, presentamos una lista similar de preguntas para que reflexione mientras diseña sus propio juego. El alcance de estas preguntas es particularmente bueno para equipos pequeños que trabajan en proyectos de desarrollo de juegos. Al anotar respuestas detalladas a las siguientes preguntas creará efectivamente su propio documento de diseño del juego, que servirá como base a través del proceso de desarrollo.

Preguntas sobre la documentación del diseño del juego

1.	Visión general
a)	Escriba un párrafo corto (3–6 oraciones) que explique su juego. (Esto a veces se llama “la plática de elevador” o elevator pitch: un breve resumen utilizado para describir rápida y simplemente una idea o producto durante un viaje en elevador de 30 segundos).

Snake es un juego sencillo de estilo arcade. El jugador controla a una serpiente cuyo objetivo es agarrar un item, y al momento de realizar dicha acción la serpiente crece, lo que provoca que sea más difícil de maniobrar.
b)	¿Cómo describiría el género(s)? ¿Es para un jugador o para múltiples jugadores (y, si es el último, cooperativo o competitivo)?
 
Este es un juego de estilo puzzle para un sólo jugador.

c)	¿Cuál es el público objetivo? Incluya los datos demográficos (la edad, los intereses y la experiencia de juego de los jugadores potenciales), la plataforma del juego (computadora de escritorio, consola o teléfono inteligente) y cualquier equipo especial requerido (como gamepads).

Este juego es apropiado para todas las edades y es lo suficientemente simple como para que lo disfruten los jugadores casuales. La plataforma de destino son las computadoras de escritorio, y el juego se controla con el teclado.
d)	¿Por qué la gente querrá jugar a este juego? ¿Qué características distinguen a este juego de títulos similares? ¿Cuál es el gancho que hará que la gente se interese al principio, cómo el juego mantendrá a la gente interesada y qué lo hace divertido?

Este juego es de ritmo rápido, y las sesiones de juego promedio durarán solo unos minutos, alentando a los jugadores a intentar completar el laberinto. Se utilizará una variedad de imágenes de fondo y efectos especiales para el interés visual.

2.	Mecánica
Tenga en cuenta que las preguntas que siguen se expresan en términos del personaje principal del juego, a diferencia del jugador, ya que el jugador es el foco de la sección sobre dinámica. Sin embargo, si no existe el personaje, el jugador puede ser considerado como el personaje.
a)	¿Cuáles son los objetivos del personaje? Estos pueden dividirse en objetivos a corto, mediano y largo plazo.

El objetivo a corto plazo es evitar chocar con los obstáculos(paredes). Los objetivos a mediano plazo son crecer de una manera exponencial. El objetivo a largo plazo es  completar el laberinto.
b)	¿Qué habilidades tiene el personaje? Esto debe incluir cualquier acción que el personaje sea capaz de realizar, como moverse, atacar, defender, recolectar elementos, interactuar con el entorno, etc. Describa las habilidades o acciones en detalle; por ejemplo, ¿qué tan alto puede saltar el personaje? ¿Puede el personaje caminar y correr?
 

Habilidades:

i)	La serpiente se puede mover en las cuatro direcciones (arriba, abajo, izquierda, derecha), y se detiene cuando no hay un comando de dirección.
c)	¿Qué obstáculos o dificultades enfrentará el personaje? Algunos obstáculos están activos (como enemigos, proyectiles o trampas) y deben describirse en detalle (cómo afectan al jugador, su ubicación, patrones de movimiento, etc.). Otros obstáculos son pasivos (como puertas que deben desbloquearse, laberintos que deben ser navegados, rompecabezas que deben resolverse o límites de tiempo que deben superarse). ¿Cómo puede el personaje superar estos obstáculos (objetos, armas, hechizos, reflejos rápidos)?

El único obstáculo no activo son las paredes que evitan que la serpiente se pueda mover libremente por el laberinto. Y el único obstáculo activo seria la misma serpiente ya que también evita que pase por ciertos lugares gracias al tamaño que va consiguiendo.
d)	¿Qué objetos puede obtener el personaje? ¿Cuáles son sus efectos, dónde se obtienen y con qué frecuencia aparecen?

	 
Los diferentes tipos de objetos que al interactuar con la serpiente la hacen crecer
e)	¿Qué recursos se deben administrar (como salud, dinero, energía y experiencia)?
¿Cómo se obtienen y utilizan estos recursos? ¿Son limitados?


El único recurso que el jugador debe tener en cuenta es el orden en el que se agarran los ítems. 
f)	Describa el entorno del mundo del juego. ¿Qué tan grande es el mundo (en relación con la pantalla)? ¿Hay varias habitaciones o regiones? ¿El juego es lineal o abierto? En otras palabras, ¿hay una progresión estrictamente lineal de niveles o tareas para completar, o puede el personaje seleccionar niveles, explorar el mundo y completar misiones a voluntad?

El mundo del juego es una pantalla única, un gran laberinto, seria un juego lineal en el que hay que obtener todos los ítems para ganar. Y esta conformado por 2 niveles.

3.	Dinámica
En esta sección se describe la interacción entre el jugador y la mecánica del juego

a)	¿Qué hardware requiere el juego (teclado, mouse, altavoces, gamepad, pantalla táctil)?
¿Qué teclas / botones se usan y cuáles son sus efectos? ¿Cómo se informa al jugador sobre el esquema de control (un documento manual separado, menús del juego, tutoriales o signos en el juego)?
Ejemplo:
Para jugar a este juego, se requiere una computadora de escritorio. Navegar por los menús requiere un mouse para hacer clic en varios botones. El teclado controla completamente la serpiente: las teclas de flecha izquierda / derecha rotan la serpiente.
 

b)	¿Qué tipo de competencia necesitará desarrollar el jugador para dominar el juego?
¿Hay acciones complejas que se puedan crear a partir de combinaciones de mecánicas básicas del juego? ¿La mecánica del juego o el entorno del mundo del juego animan directa o indirectamente al jugador a desarrollar o desalentar cualquier estrategia de juego en particular? ¿El rendimiento del jugador afecta la mecánica del juego ?

Para dominar este juego, el jugador deberá poder controlar con precisión el movimiento de la serpiente, además de comprender el laberinto y las rutas que debe seguir para lograr el objetivo.
c)	¿Qué datos de juego se muestran durante el juego (como puntos, salud, elementos recopilados, tiempo restante)? ¿Dónde se muestra esta información en la pantalla?
¿Cómo se transmite la información (texto, iconos, gráficos, barras de estado)?


El número de ítems restantes en el laberinto.
d)	¿Qué menús, pantallas o superposiciones habrá (pantalla de título, ayuda / instrucciones, créditos, juego terminado)? ¿Cómo cambia el jugador entre pantallas y a qué pantallas se puede acceder entre sí?
Ejemplo:
El sistema de menús se navega usando el mouse. Habrá un menú de inicio que muestra un gráfico de título, la puntuación más alta obtenida y botones que permiten al jugador ir a un menú de instrucciones o comenzar el juego de inmediato (para jugadores experimentados). El menú de instrucciones muestra la historia de fondo, enumera los controles (teclado) para el juego y tiene un botón que le permite al jugador regresar al menú principal. Cuando el jugador pierde el juego, aparece un mensaje de
 
"Juego terminado", seguido de un botón que le permite al jugador regresar al menú de inicio.
e)	¿Cómo interactúa el jugador con el juego a nivel de software (pausa, salir, reiniciar, controlar el volumen)?

No hay pausa en el juego ni funcionalidad de control de volumen. El jugador puede abandonar el juego en cualquier momento haciendo clic en los controles estándar de la ventana ubicados en la esquina superior derecha de la ventana.

4.	Estética
Los aspectos visuales, sonoros, narrativos y psicológicos del juego; estos son los elementos que afectan más directamente a la experiencia del jugador.
a)	Describe el estilo y la sensación del juego. ¿El juego tiene lugar en un mundo rural, tecnológico o mágico? ¿Se siente el mundo del juego desordenado o escaso, ordenado o caótico, geométrico u orgánico? ¿El humor es alegre o serio? ¿El ritmo es relajante o frenético? Todos los elementos estéticos discutidos aquí deberían trabajar juntos y contribuir a crear un tema coherente y cohesivo.

El juego se desarrolla en un templo y tiene muchos elementos naturales. El mundo del juego se siente cada vez más claustrofóbico debido a la cantidad de obstáculos(paredes).


b)	¿Utiliza el juego pixel art, line art o gráficos realistas? ¿Son los colores brillantes u oscuros, variados o monocromáticos, brillantes u opacos? ¿Habrá animaciones basadas en valores o imágenes? ¿Hay algún efecto especial? Crear una lista de gráficos que utilizará.

Los gráficos son coloridos y de dibujos animados. Habrá una variedad de imágenes de fondo para hacer que los niveles se sientan diferentes. Los gráficos básicos requeridos serán la serpiente, los items y las paredes. Habrá efectos especiales visuales correspondientes a las acciones del jugador y las interacciones entre los objetos del mundo del juego:
i)	aparecerá un efecto(destello) para cada tipo item cada vez que la serpiente lo recoja.
 
ii)	Al momento de que la serpiente choque con las paredes aparecerá una explosión.


c)	¿Qué estilo de música de fondo o sonidos ambientales usará el juego? ¿Qué efectos de sonido se utilizarán para las acciones de los personajes o para las interacciones con enemigos, objetos y el medio ambiente? ¿Habrá efectos de sonido correspondientes a las interacciones con la interfaz de usuario? Enumera toda la música y los sonidos que necesitarás.
Ejemplo:
Los menús contarán con una canción inquietante. Se escuchará un pequeño pitido cuando se presionen los botones de navegación. El juego en sí contará con una emocionante música de fondo para reforzar el estado de ánimo del juego. De forma análoga a los efectos visuales descritos anteriormente, habrá efectos de sonido correspondientes a las acciones e interacciones de los jugadores entre los objetos del mundo del juego:
i)	se reproducirá un sonido cuando se agarre un item, cada item contara con un sonido diferente. 
ii)	Cuando la serpiente choca con la pared, se reproducirá un sonido similar a un golpe.
iii)	Al completar el nivel reproducirá una tonada.

 




d)	¿Cuál es la historia de fondo relevante para el juego? ¿Cuál es la motivación del personaje para alcanzar su objetivo? ¿Habrá una trama o una historia que se desarrolle a medida que el jugador avance en el juego?

La historia de fondo para el juego es: “Eres una serpiente que trata de escapar del templo en el que fue encerrada”.


e)	¿Qué estado(s) emocional(es) intenta provocar el juego: felicidad, emoción, calma, sorpresa, orgullo, tristeza, tensión, miedo, frustración?

Este juego crea una sensación de tensión y frustración.

f)	¿Qué hace que el juego sea "divertido"? Algunos jugadores pueden disfrutar de los gráficos, la música, la historia o las emociones evocadas por el juego. Otras características que los jugadores pueden disfrutar incluyen la
i)	fantasía (simulando experiencias que uno no tiene en la vida real)

ii)	juego de roles (identificación con un personaje)

iii)	competencia	(contra	otros	jugadores	o	contra	registros	previamente establecidos por uno mismo)
iv)	cooperación (trabajando con otros hacia un objetivo común )

v)	compasión (proporcionar asistencia o rescatar a otros)

vi)	descubrimiento (encontrar objetos o explorar un mundo)

vii)	superar desafíos (como derrotar enemigos o resolver acertijos)

viii)	colección (incluidos elementos del juego o insignias / trofeos por logros)

ix)	aspectos sociales (tanto dentro del juego como comunidades que se forman alrededor del juego).

 
El aspecto divertido de este juego proviene de la competencia con uno mismo para completar el laberinto lo más rápido posible. (Cada jugador tendrá que hacer un seguimiento de sus tiempos).
