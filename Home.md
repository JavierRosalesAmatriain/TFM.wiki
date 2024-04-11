## NanoSLAM: Enabling Fully Onboard SLAM for Tiny Robots

El artículo presenta NanoSLAM, un sistema ligero de mapeo y localización para drones autónomos pequeños. Utiliza un procesador de baja potencia para realizar los cálculos a bordo, permitiendo que drones de tamaño nano realicen el mapeo del entorno de forma autónoma. Se demostró su eficacia al mapear laberintos reales con un alto grado de precisión y bajo consumo de energía. Este avance sienta las bases para la autonomía mejorada en robots pequeños, abriendo posibilidades para soluciones avanzadas de navegación y planificación de rutas óptimas.

## Minimal navigation solution for a swarm of tiny flying robots to explore an unknown environment

El artículo presenta el algoritmo Swarm Gradient Bug Algorithm (SGBA), una solución de navegación mínima que permite a un enjambre de pequeños robots voladores explorar de manera autónoma un entorno desconocido y luego regresar al punto de partida. SGBA maximiza la cobertura al hacer que los robots viajen en diferentes direcciones desde el punto de partida, navegando por el entorno y evitando obstáculos estáticos mediante odometría visual y comportamientos de seguimiento de pared. Además, se comunican entre sí para evitar colisiones y maximizar la eficiencia de búsqueda. Para regresar al punto de partida, los robots realizan una búsqueda de gradiente hacia un faro de inicio. Se demostró que SGBA permite que un grupo de cuadricópteros comerciales de 33 g explore con éxito un entorno del mundo real. El potencial de aplicación se ilustra mediante una misión de búsqueda y rescate de prueba en la que los robots capturaron imágenes para encontrar "víctimas" en un entorno de oficina. Los algoritmos desarrollados se pueden generalizar a otros tipos de robots y sientan las bases para abordar otras misiones igualmente complejas con enjambres de robots en el futuro.

## FASTER: Fast and Safe Trajectory Planner for Flights in Unknown Environments

El artículo presenta el algoritmo FASTER (Planificador de Trayectorias Rápidas y Seguras), diseñado para planificar trayectorias de alta velocidad a través de entornos desconocidos de manera segura y eficiente. FASTER permite que el planificador local optimice tanto en el espacio libre conocido como en el desconocido, asegurando garantías de seguridad al tener siempre una trayectoria de respaldo factible y segura al inicio de cada paso de replanificación. Se utiliza una formulación de Programa Cuadrático de Enteros Mixtos en la que el solver puede elegir la asignación de intervalos de trayectoria, y se calcula una heurística de asignación de tiempo de manera eficiente utilizando el resultado de la iteración de replanificación anterior. El algoritmo se prueba tanto en simulación como en hardware real, demostrando vuelos ágiles en entornos desconocidos y abarrotados con velocidades de hasta 3.6 m/s.

## Efficient 2D Graph SLAM for Sparse Sensing

El SLAM (Simultaneous Localization and Mapping) juega un papel vital en el mapeo de espacios desconocidos y en la navegación autónoma. La mayoría de las soluciones de vanguardia para SLAM en 2D están diseñadas para sensores densos y precisos como los radares láser (LiDAR). Sin embargo, estos sensores no son adecuados para robots nano con recursos limitados, que se están volviendo cada vez más capaces y ubicuos en la actualidad. Estos robots suelen montar sensores económicos y de baja potencia que solo pueden proporcionar mediciones dispersas y ruidosas, lo que plantea un desafío llamado SLAM con sensado disperso. Este trabajo aborda el problema adoptando la forma del pipeline de SLAM basado en grafos de vanguardia con un frontend novedoso y una mejora para el cierre de bucles en el backend, ambos diseñados para trabajar con datos de rango dispersos e inciertos. Los experimentos muestran que los mapas construidos por el algoritmo tienen una calidad superior en comparación con trabajos anteriores sobre sensado disperso. Además, el método es capaz de ejecutarse en tiempo real en una PC moderna con un tiempo de procesamiento promedio de 1/100 del intervalo de tiempo de entrada.

## Hybrid Topological and 3D Dense Mapping through Autonomous Exploration for Large Indoor Environments

Los robots necesitan una comprensión detallada de la estructura tridimensional del entorno para la navegación autónoma y la planificación de rutas. Una aproximación popular es representar el entorno utilizando mapas tridimensionales métricos y densos, como las cuadrículas de ocupación en 3D. Sin embargo, en entornos grandes, el poder computacional requerido para la mayoría de los sistemas de mapeo 3D densos de vanguardia está comprometiendo la precisión y la capacidad en tiempo real. En este trabajo, proponemos un método de mapeo novedoso que es capaz de construir y mantener representaciones densas en 3D para grandes entornos interiores utilizando CPUs estándar. Se mantienen representaciones globales topológicas y submapas densos en 3D como un mapa global híbrido. Los submapas se generan para cada lugar nuevo visitado. Un lugar (habitación) se identifica como una parte aislada del entorno conectada a otras partes a través de áreas de tránsito (puertas). Esta partición semántica del entorno permite un mapeo y una planificación de rutas más eficientes. También proponemos un método de exploración autónoma que construye directamente la representación híbrida en tiempo real. Validamos el rendimiento en tiempo real de nuestro sistema híbrido en entornos simulados y reales en cuanto a mapeo y planificación de rutas. La mejora en el tiempo de ejecución y los requisitos de memoria respaldan la contribución del trabajo propuesto.

## Object-based Pose Graph for Dynamic Indoor Environments

Este trabajo propone un grafo de poses basado en objetos para resolver el problema del mapeo en entornos dinámicos en interiores. En contraste con los métodos actuales donde se utilizan clasificaciones binarias entre objetos móviles y estáticos, proponemos un nuevo método para capturar la probabilidad de diferentes objetos a lo largo del tiempo. La probabilidad de objeto representa qué tan probable es encontrar un objeto específico en su ubicación anterior y cuantifica cuán móviles son los objetos específicos. Además, agrupar las probabilidades de objetos según la clase de objeto nos permite evaluar la movilidad de diferentes clases de objetos. Validamos nuestro grafo de poses basado en objetos en entornos dinámicos del mundo real. Los resultados en mapeo y adaptación de mapas muestran un mantenimiento eficiente del mapa a través de varias sesiones de mapeo y los resultados en clasificación de objetos según su movilidad muestran una mejora en comparación con la clasificación binaria.

## Topological Frontier-Based Exploration and Map-Building Using Semantic Information

La exploración de entornos desconocidos es un problema fundamental en la robótica autónoma que aborda la complejidad de atravesar autonomamente un área desconocida mientras se adquiere la información más importante del entorno. En este trabajo se propone un algoritmo de exploración de robots móviles para entornos interiores. Combina conceptos basados en fronteras con estrategias basadas en comportamiento para construir una representación topológica del entorno. Los enfoques basados en fronteras asumen que, para obtener la mayor información de un entorno, el robot debe moverse a las regiones en el límite entre el espacio abierto y el espacio no explorado. La novedad de este trabajo radica en la clasificación semántica de fronteras y la selección de fronteras según una función de costo-utilidad. Además, se propone un algoritmo probabilístico de cierre de bucle para resolver situaciones cíclicas. El sistema genera un mapa topológico de las áreas libres del entorno para una posterior navegación. Finalmente, se realizaron experimentos simulados y en el mundo real, cuyos resultados y la comparación con otros algoritmos de vanguardia muestran la viabilidad del algoritmo de exploración propuesto y la mejora que ofrece en términos de tiempo de ejecución y distancia recorrida.

## Semantic information for Robot Navigation: A Survey

La robótica está adoptando una tendencia hacia la integración de conceptos psicológicos en los sistemas de comportamiento de robots. La introducción del conocimiento semántico ha revolucionado la navegación, permitiendo una representación más abstracta del entorno. Este artículo examina cómo estas ideas están transformando la navegación robótica, desde la adquisición de información semántica hasta la creación de sistemas de navegación de alto nivel. Se exploran técnicas para modelar el entorno, construir mapas semánticos y aprender nuevos conceptos, tanto a través de la interacción humana como de métodos autónomos. La navegación semántica emerge como un enfoque integrador que promete mejorar significativamente la capacidad de los robots para enfrentar desafíos del mundo real.

## Avances recientes en robótica y SLAM

Los avances recientes en robótica y SLAM han integrado información semántica para mejorar los procesos de cierre de bucles y fusión de mapas. 

### Cierre de Bucles con Información Semántica:

**SemanticLoop:** Es un enfoque novedoso que utiliza información semántica para mejorar la detección de cierres de bucles en entornos complejos. 

**3D Active Metric-Semantic SLAM:** Integra información métrica y semántica en sistemas SLAM para mejorar la precisión del mapeo.

### Fusión de Mapas con Información Semántica:

**UAVs para Silvicultura:** Se centra en el uso de UAVs para mapeo forestal, fusionando información métrica y semántica para mejorar la precisión.

**Fusión de Mapas Basada en Constelaciones Eficientes:** Mejora la consistencia y precisión de los mapas fusionados utilizando información semántica.

### Reviews:

**Reviews sobre Métodos de Fusión de Mapas:** Proporciona una visión general de los métodos de fusión de mapas, discutiendo sus fortalezas y limitaciones.

**Fusión de Mapas para Aplicaciones Multi-Robóticas:** Identifica tendencias y mejores prácticas en la fusión de mapas para aplicaciones multi-robóticas.

## Conclusiones y valoraciones de los artículos y reviews

En general, encuentro muy interesantes los avances recientes en robótica aérea y SLAM. Particularmente, me han llamado la atención los trabajos relacionados con SLAM, ya que estoy especialmente interesado en la planificación de trayectorias. Aunque todavía no entiendo completamente cómo funciona el SLAM semántico, su concepto me intriga.

Entre los artículos específicos, he encontrado curioso "NanoSLAM: Enabling Fully Onboard SLAM for Tiny Robots", "Efficient 2D Graph SLAM for Sparse Sensing" y "Hybrid Topological and 3D Dense Mapping through Autonomous Exploration for Large Indoor Environments". Estas investigaciones ofrecen soluciones innovadoras para desafíos particulares en el campo del SLAM, desde la habilitación del SLAM en robots de tamaño reducido hasta la mejora de la eficiencia de mapeo en entornos con sensores limitados y la exploración autónoma en interiores grandes. Podrían resultarme interesante trabajar en algun tema referente a ellos.

