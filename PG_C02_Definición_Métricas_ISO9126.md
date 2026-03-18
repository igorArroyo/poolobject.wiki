# Definición de Métricas (Estándar ISO/IEC 9126)

A continuación, se formaliza la definición de 11 medidas para caracterizar aplicaciones software de calidad continua, utilizando la plantilla del estándar ISO9126.

### Métrica 1: Lenguajes de programación soportados
* **Nombre:** Número de lenguajes de programación soportados.
* **Propósito:** Evaluar la versatilidad de la herramienta respecto a los lenguajes sobre los que trabaja.
* **Método de aplicación:** Contabilizar los lenguajes soportados oficialmente en la documentación de la herramienta.
* **Medición Fórmula:** X = Número total de lenguajes de programación soportados oficialmente.
* **Interpretación:** A mayor valor de X (X >= 1), mayor capacidad multipropósito de la herramienta.
* **Tipo de escala:** Absoluta.
* **Tipo de medida:** Entero positivo.
* **Fuente de medición:** Documentación oficial de la herramienta.

### Métrica 2: Integración con repositorios de gestión
* **Nombre:** Nivel de integración con repositorios (Github, Bitbucket, GitLab).
* **Propósito:** Comprobar la facilidad de integración nativa con sistemas de control de versiones.
* **Método de aplicación:** Verificar en las características del producto si existe integración directa y automatizada.
* **Medición Fórmula:** X = {Sí, No}.
* **Interpretación:** "Sí" indica que la herramienta permite integración continua de forma ágil; "No" indica necesidad de configuración manual o externa.
* **Tipo de escala:** Nominal.
* **Tipo de medida:** Booleano.
* **Fuente de medición:** Documentación oficial o especificaciones técnicas.

### Métrica 3: Tipo de despliegue / Acceso
* **Nombre:** Modelo de acceso a la herramienta.
* **Propósito:** Determinar si es una herramienta independiente instalable en servidor propio (on-premise) o accesible desde servicio en la nube (on cloud).
* **Método de aplicación:** Revisar los métodos de distribución e instalación del software.
* **Medición Fórmula:** X = {Independiente, On Cloud, Ambos}.
* **Interpretación:** Determina la dependencia de infraestructura propia o de terceros.
* **Tipo de escala:** Nominal.
* **Tipo de medida:** Categórico.
* **Fuente de medición:** Página de descarga o planes de la herramienta.

### Métrica 4: Métricas de código calculadas
* **Nombre:** Número de métricas de código calculadas.
* **Propósito:** Medir la profundidad del análisis estático evaluando cuántas métricas detecta (Lines of Code, Bugs, Vulnerabilities, Code Smell, Coverage, Duplications).
* **Método de aplicación:** Contar el listado de reglas y medidas estáticas de código fuente.
* **Medición Fórmula:** X = Número total de métricas de código calculadas.
* **Interpretación:** Un mayor valor de X representa un análisis más exhaustivo del código.
* **Tipo de escala:** Absoluta.
* **Tipo de medida:** Entero positivo.
* **Fuente de medición:** Documentación técnica de métricas de la aplicación.

### Métrica 5: Características de calidad evaluadas
* **Nombre:** Número de características de calidad abordadas.
* **Propósito:** Conocer cuántas dimensiones del código analiza (Reliability, Security, Maintainability, etc.).
* **Método de aplicación:** Contabilizar los pilares o categorías principales de calidad en los que se dividen las reglas.
* **Medición Fórmula:** X = Número de características de calidad.
* **Interpretación:** Cuantas más características cubra, más robusto será el modelo de calidad del producto analizado.
* **Tipo de escala:** Absoluta.
* **Tipo de medida:** Entero positivo.
* **Fuente de medición:** Documentación oficial o dashboard principal.

### Métrica 6: Configuración de reglas y heurísticas
* **Nombre:** Capacidad de configuración de reglas/issue/heurísticas de calidad.
* **Propósito:** Comprobar si la herramienta permite activar, desactivar o crear heurísticas personalizadas.
* **Método de aplicación:** Revisar la funcionalidad de gestión de perfiles de calidad de la herramienta (Quality Profiles).
* **Medición Fórmula:** X = {Sí, No}.
* **Interpretación:** "Sí" indica que la herramienta es adaptable a las reglas de negocio específicas del equipo.
* **Tipo de escala:** Nominal.
* **Tipo de medida:** Booleano.
* **Fuente de medición:** Panel de administración de la herramienta o manual de usuario.

### Métrica 7: Exportación de resultados
* **Nombre:** Formatos de exportación de resultados soportados.
* **Propósito:** Evaluar la interoperabilidad de la herramienta mediante la generación de informes (csv/html/xml/pdf).
* **Método de aplicación:** Revisar las opciones de exportación o consumo por API externa.
* **Medición Fórmula:** X = Lista de extensiones de formatos soportados.
* **Interpretación:** Una lista mayor facilita el consumo de la evaluación basada en métricas por herramientas de terceros o directivos.
* **Tipo de escala:** Nominal.
* **Tipo de medida:** Conjunto de cadenas de texto (Strings).
* **Fuente de medición:** Documentación de reportes o API.

### Métrica 8: Indicadores gráficos
* **Nombre:** Número de indicadores gráficos disponibles.
* **Propósito:** Medir la capacidad visual de la herramienta para transmitir la información y facilitar la toma de decisiones.
* **Método de aplicación:** Contar los distintos gráficos o widgets (tartas, gráficas de tendencia, treemaps) con los que trabaja el panel de control.
* **Medición Fórmula:** X = Número total de tipos de indicadores gráficos mostrados.
* **Interpretación:** Mayor valor de X indica una mayor facilidad para comprender rápidamente el estado del proyecto.
* **Tipo de escala:** Absoluta.
* **Tipo de medida:** Entero positivo.
* **Fuente de medición:** Dashboard de la herramienta / capturas de la interfaz.

### Métrica 9: Análisis de deuda técnica
* **Nombre:** Análisis de deuda técnica disponible.
* **Propósito:** Identificar si la herramienta es capaz de calcular el tiempo o esfuerzo estimado necesario para solventar los defectos de código.
* **Método de aplicación:** Buscar funcionalidades específicas que midan y cuantifiquen la "Technical Debt".
* **Medición Fórmula:** X = {Sí, No}.
* **Interpretación:** "Sí" significa que la herramienta facilita la priorización y planificación de refactorizaciones a largo plazo.
* **Tipo de escala:** Nominal.
* **Tipo de medida:** Booleano.
* **Fuente de medición:** Documentación oficial.

### Métrica 10: Gestión de revisiones manuales y falsos positivos
* **Nombre:** Capacidad de gestión de revisiones manuales y falsos positivos.
* **Propósito:** Comprobar si la aplicación permite silenciar o gestionar las alertas detectadas por el sistema automático.
* **Método de aplicación:** Revisar si existen opciones para marcar issues como "falso positivo" o "won't fix".
* **Medición Fórmula:** X = {Sí, No}.
* **Interpretación:** "Sí" reduce el ruido en análisis posteriores, mejorando la confianza del equipo en la herramienta.
* **Tipo de escala:** Nominal.
* **Tipo de medida:** Booleano.
* **Fuente de medición:** Documentación sobre gestión de "Issues".

### Métrica 11: Tipo de licencia de la aplicación
* **Nombre:** Tipo de licencia comercial o de uso.
* **Propósito:** Determinar el modelo de distribución de la aplicación (Open Source, Propietaria, Freemium).
* **Método de aplicación:** Analizar los términos legales y planes de uso comercial de la herramienta.
* **Medición Fórmula:** X = Nombre de la licencia o modelo comercial aplicable.
* **Interpretación:** Permite evaluar la viabilidad económica y restricciones legales para su uso en proyectos corporativos o de código abierto.
* **Tipo de escala:** Nominal.
* **Tipo de medida:** Categórico.
* **Fuente de medición:** Página legal o de "Pricing" de la herramienta.