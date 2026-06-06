# Conclusiones intervalos de medidas y valores anómalos Vampirism
Para la adquisición de los datos de este proyecto se ha utilizado la herramienta SourceMeter, la cual ha permitido extraer de forma automatizada las métricas de código fuente del repositorio. La experiencia con la herramienta demuestra que, aunque es muy precisa calculando métricas a nivel de método (como McCC) y clase, la exportación de los datos brutos a formato CSV ha requerido un procesamiento estadístico posterior en hoja de cálculo para poder obtener los cuartiles y la media ponderada que fundamentan este análisis

## Métricas de paquetes
Estas métricas analizan los atributos de los paquetes a nivel general.

* **TLLOC (Tamaño del paquete):** Existe una disparidad enorme en el tamaño lógico, con un Q1 de 295 y un Q3 que se dispara hasta las 3274 líneas. Esto indica una modularización muy asimétrica, un patrón arquitectónico habitual en la creación de *mods*, donde ciertos paquetes actúan como repositorios masivos de registros de contenido (bloques, ítems, entidades) mientras que otros manejan lógicas muy reducidas y específicas.

## Métricas de clases (Chidamber y Kemerer)
Estas métricas ayudan a evaluar el diseño orientado a objetos.

* **WMC (Complejidad):** Se presenta un intervalo moderado, con valores de 3 a 15 métodos por clase, lo que refleja un diseño donde las responsabilidades están relativamente distribuidas.
* **RFC y CBO:** Los valores son bajos en ambos casos (RFC de 3-12 y CBO de 1-6). Esto indica un bajo acoplamiento y una complejidad reducida en la interacción entre las distintas clases del *mod*. Además, no existe acoplamiento inverso aparente (CBOI de 0-0).
* **LCOM5 (Falta de cohesión):** Muestra un intervalo muy bajo y controlado (1-3), lo que sugiere una buena cohesión interna y que las clases no aglutinan responsabilidades inconexas.
* **DIT y NOC:** Los valores son mínimos (DIT 0-1 y NOC 0-0). Esto refleja una jerarquía de herencia prácticamente plana, sugiriendo que la arquitectura se apoya en inyecciones o implementaciones de la API de Minecraft en lugar de heredar profundamente.

## Tamaño por clases (Lorenz y Kidd)
Se analiza el tamaño estructural de las clases.

* **NA (Número de atributos/variables):** Presenta un intervalo de 0-0 en los cuartiles medidos, lo que indica un uso mínimo de variables de instancia públicas o globales a este nivel de abstracción.
* **NM (Número de métodos):** El intervalo va de 3 a 13, respaldado por la división entre métodos públicos (NPM de 2-10) y locales (NLM de 2-8), indicando que el *mod* encapsula bien su lógica interna sin exponer demasiados métodos hacia afuera.
* **TLLOC (Tamaño lógico de la clase):** Los valores varían de forma moderada, con un Q1 de 17 y un Q3 de 94. Las clases tienen un tamaño manejable y no se aprecian "clases dios" dentro de los cuartiles principales.

## Métricas de métodos
Estas métricas reflejan la complejidad de los métodos individuales.

* **McCC (Complejidad ciclomática de McCabe):** Todos los cuartiles se sitúan en 1-1, lo cual es excelente. Indica que los métodos analizados son extremadamente simples, directos y carecen de ramificaciones lógicas complejas (if, switch, bucles anidados).
* **TLLOC:** Un rango muy bajo, de apenas 3 a 10 líneas de código lógico por método. Esto se asocia directamente con la baja complejidad ciclomática, demostrando que cada método resuelve una tarea muy pequeña y atómica.

# Conclusión general de convergencia

* **¿Convergen los estadísticos Q1 y Q3 en los diferentes proyectos seleccionados? ¿Ocurre lo mismo con la media aritmética y la mediana?**

Al evaluar el proyecto de forma individual, no comparamé con otros repositorios, pero puedo analizar la convergencia interna de sus métricas. Los estadísticos Q1 y Q3 no convergen en absoluto en métricas de alto nivel estructural. Por ejemplo, en el tamaño de los paquetes (TLLOC) hay una gran dispersión (de 295 a 3274 líneas), lo que indica diferencias significativas en la complejidad que maneja cada módulo del mod. 

Sin embargo, sí hay una convergencia absoluta a bajo nivel: tanto en la longitud de los métodos (3-10 líneas) como en su complejidad (1-1). Con la media y la mediana ocurre lo mismo: difieren considerablemente a nivel de paquetes debido a la presencia de módulos gigantes, pero convergen hacia valores robustos y consistentes dentro de la lógica de los métodos.

* **¿Es posible la evaluación automatizada de un proyecto a través de valores estadísticos de sus métricas?**

Sí, es perfectamente posible una evaluación automatizada basada en métricas estadísticas, especialmente al establecer umbrales a partir de estos cuartiles (Q1 y Q3). Herramientas de análisis estático pueden recoger estas métricas automáticamente para levantar alertas cuando una clase supera los valores esperados (por ejemplo, si una clase de Vampirism superase de pronto un CBO de 6 o un TLLOC de 100).

Sin embargo, esta evaluación debe complementarse siempre con el juicio humano. Un paquete gigante en este contexto no es necesariamente un "code smell", sino que puede ser simplemente un archivo de registro de texturas y *assets* propio de la estructura del juego.

* **¿Los valores de las métricas pueden depender de los tipos de software?**

Totalmente. El tipo de software condiciona su arquitectura y, por tanto, sus métricas. Vampirism es el ejemplo perfecto: al ser un *mod* que añade contenido a un motor preexistente, su herencia es casi nula (DIT 0-1) porque depende de implementar interfaces de la API de Minecraft. 

En cambio, si analizáramos un motor de videojuegos independiente, veríamos un acoplamiento masivo, o si evaluáramos un *framework* empresarial, encontraríamos árboles de herencia mucho más profundos. Por tanto, aplicar los mismos umbrales a un *mod* que a una aplicación web sin contextualizarlos resultaría en un análisis defectuoso.

* **¿El proceso puede influir en la calidad del producto? ¿Crees que sería interesante añadir al estudio métricas de proceso? ¿Cuáles?**

Sí, el proceso de desarrollo tiene un impacto directo y decisivo en la calidad del software. Un proceso con revisiones frecuentes y una estructura clara de ramas suele producir código más modular, bajando de forma natural la complejidad de las clases (como se observa en los bajos niveles de WMC y McCC de este repositorio).

Sería muy enriquecedor incluir métricas de proceso para entender cómo evoluciona el *mod* a lo largo del tiempo. Algunas métricas clave serían:

* **Frecuencia de commits y tamaño de los Pull Requests:** Para medir el flujo de trabajo del equipo de *modding*.
* **Número de issues abiertos/cerrados:** Fundamental para evaluar la gestión de tareas frente a los reportes de la comunidad de jugadores.
* **Churn de código (historial de revisiones por archivo):** Extremadamente útil para detectar qué clases fallan constantemente cuando el juego base se actualiza de versión.
* **Tiempo medio de resolución de bugs.**