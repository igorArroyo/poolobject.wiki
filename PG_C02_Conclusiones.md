# Conclusiones y Elección de Herramienta

## Contexto de Elección
[cite_start]El objetivo es seleccionar una herramienta de análisis estático de código que garantice la calidad continua en el desarrollo de un proyecto en **Java** (como el repositorio *poolobject* evaluado en esta práctica)[cite: 75, 79]. Dado el ecosistema de Java, se requiere una herramienta que se integre fácilmente con repositorios Git y ofrezca un análisis profundo de la calidad orientada a objetos.

## Justificación de la Elección (Basada en Métricas)
Tras evaluar **SonarQube**, se concluye que es la herramienta ideal para este contexto por los siguientes motivos basados en las métricas (M) definidas bajo el estándar ISO/IEC 9126:

* **Soporte de Lenguaje e Integración:** SonarQube soporta plenamente Java dentro de sus más de 30 lenguajes (**M1**) y ofrece una integración nativa con plataformas como GitHub (**M2**), lo que permite automatizar el análisis en cada *commit* o *Pull Request*.
* **Profundidad del Análisis:** La herramienta no solo calcula métricas básicas, sino que cubre Bugs, Vulnerabilidades y Code Smells (**M4**), abordando pilares críticos como la Fiabilidad, Seguridad y Mantenibilidad (**M5**).
* **Gestión a largo plazo:** El cálculo automatizado del tiempo para mitigar la Deuda Técnica (**M9**) es vital para proyectos Java que tienden a crecer en complejidad. Además, permite gestionar falsos positivos (**M10**), evitando el bloqueo de los desarrollos por reglas inflexibles.
* **Viabilidad económica:** Al contar con una licencia Open Source (LGPL) en su versión Community (**M11**), permite su uso en entornos académicos y proyectos libres sin coste.

## Análisis de Amenazas de las Métricas Propuestas
Aunque el conjunto de las 11 métricas propuestas caracteriza muy bien las funcionalidades funcionales de la herramienta, basar la decisión *únicamente* en ellas presenta ciertas **amenazas a la validez** de la evaluación:

1. **Ausencia de métricas de rendimiento:** Nuestras métricas no evalúan cuánta memoria RAM o CPU consume SonarQube al analizar proyectos grandes en Java. Una herramienta podría tener muchas reglas (**M4**) pero ser ineficiente al ejecutarlas.
2. **Curva de aprendizaje no evaluada:** No tenemos una métrica que mida el tiempo que tarda un equipo nuevo en aprender a configurar los "Quality Profiles" (**M6**) o interpretar los indicadores gráficos (**M8**).
3. **Calidad de las reglas frente a cantidad:** Contar el número de métricas (**M4**) o lenguajes (**M1**) es cuantitativo. La amenaza es que una herramienta puede tener cientos de reglas para Java, pero si la mayoría generan falsos positivos, la experiencia de usuario será pobre, algo que no se refleja solo con la métrica **M10**.