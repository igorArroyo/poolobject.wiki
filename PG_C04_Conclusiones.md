## Conclusiones aplicaciones de identificación de defectos del grupo 1

**¿Es objetiva la identificación de defectos mediante reglas de detección? ¿Puede identificar falsos positivos?**
La identificación mediante reglas automatizadas no es completamente objetiva, ya que las herramientas carecen de comprensión semántica sobre el dominio del problema. Como se ha comprobado en la validación de *Vampirism*, las reglas heurísticas son extremadamente propensas a identificar falsos positivos. Por ejemplo, las advertencias de "Ley de Demeter" (Inappropriate Intimacy) o "Data Class" detectadas, resultaron ser falsos positivos dictados por las imposiciones del *framework* de Forge (Minecraft), demostrando que la revisión humana es imperativa para no destruir la arquitectura intentando complacer a una máquina.

## Conclusiones aplicaciones de identificación de defectos del grupo 2

**¿Ayudan las métricas a localizar defectos de código?**
Sí, las métricas son de una ayuda incalculable como paso previo a la inspección. Utilizar el proceso de medición para establecer valores umbrales (como el TLOC o el WMC) permite aislar rápidamente las entidades anómalas dentro de repositorios masivos. Las métricas actúan como un radar térmico, indicando exactamente en qué clases (como `Helper` con su complejidad ciclomática de 82) se concentra el mayor riesgo de deuda técnica y dificultad de mantenimiento.

## Conclusiones aplicaciones de identificación de defectos del grupo 3

**¿Todos los defectos de código pueden ser localizados con métricas de código?**
No, en absoluto. Mientras que los defectos de la categoría "Medibles" o "Complejidad" (como *Large Class* o *Long Method* obtenidos en `VampirismLakeFeature`) se localizan fácilmente mediante picos en métricas (TLOC, NCSS, McCC), los defectos de "Responsabilidad" o "Lógica Condicional" son invisibles a la matemática pura. Por ejemplo, un *Feature Envy* o una *Data Clump* (lista excesiva de parámetros) no siempre alteran el volumen de la clase, por lo que requieren de herramientas heurísticas con reglas de patrón (como PMD o InCode) para ser localizados con éxito.

## Conclusiones aplicaciones de identificación de defectos del grupo 4

**Fortalezas y debilidades de la instrumentación utilizada (InCode y PMD)**
*   **PMD:** Su principal **fortaleza** es su robustez, facilidad de ejecución en entornos modernos e inmediatez al catalogar el *smell* específico (ej. *GodClass*) sin necesidad de procesar los datos a mano. Su **debilidad** es su enorme rigidez: al aplicar heurísticas puras sobre *frameworks* de terceros, genera un volumen altísimo de ruido y falsos positivos.
*   **InCode:** Su mayor **fortaleza** es su integración visual como *plugin* en IDEs clásicos (Eclipse), lo que permite navegar directamente desde el defecto detectado al código fuente, con un catálogo muy alineado a la literatura de Martin Fowler. Su gran **debilidad** es la obsolescencia técnica y los problemas de compatibilidad (como excepciones de ejecución en versiones de Java recientes o bloqueos en repositorios masivos), lo que dificulta enormemente su aplicación en proyectos modernos.

## Conclusión de general convergencia

En conjunto, los datos analizados a lo largo de esta experimentación demuestran una clara convergencia: la calidad de un producto de software no puede auditarse de forma puramente automatizada. Ambas herramientas de análisis estático coinciden en señalar problemas estructurales graves en los minijuegos o *mods*, pero convergen en generar falsos positivos masivos debido a las dependencias de APIs externas. Por tanto, la conclusión empírica es que las métricas y las reglas automatizadas son el mapa, pero la inspección manual del experto sigue siendo el único método fiable para discernir entre un defecto real y una adaptación necesaria del código al dominio del problema.