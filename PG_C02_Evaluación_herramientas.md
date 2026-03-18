# Evaluación de Herramientas de Calidad de Código

En esta sección se evalúa la herramienta seleccionada (**SonarQube / SonarCloud**) utilizando las métricas formalizadas bajo el estándar ISO/IEC 9126. Se adjuntan evidencias directas de la documentación oficial para justificar cada valor.

## Vídeo Screencast (Caso de Estudio)
A continuación, se presenta el caso de estudio de evaluación de calidad aplicado sobre el repositorio *poolobject*:
* **Enlace al vídeo:** 

## Tabla Resumen de Evaluación: SonarQube

## Tabla Resumen de Evaluación: SonarQube

| ID | Nombre de la Métrica | Valor Obtenido en SonarQube | Evidencia (Enlace a Documentación) |
| :--- | :--- | :--- | :--- |
| **M1** | Lenguajes de programación soportados | Más de 30 lenguajes (incluyendo Java, C#, JS, Python, C++). | [Ver lenguajes soportados](https://docs.sonarsource.com/sonarqube-server/analyzing-source-code/languages/overview/) |
| **M2** | Integración con repositorios | Sí. Integración nativa total con GitHub, GitLab, Bitbucket y Azure DevOps. | [Ver integración DevOps Platforms](https://docs.sonarsource.com/sonarqube-server/devops-platform-integration/) |
| **M3** | Modelo de acceso | Ambos. Instalable on-premise (SonarQube) y SaaS on-cloud (SonarCloud). | [Ver ediciones On-Premise y Cloud](https://www.sonarsource.com/products/) |
| **M4** | Métricas de código calculadas | Calcula Bugs, Vulnerabilities, Security Hotspots, Code Smells, Coverage y Duplications. | [Ver definiciones de métricas](https://docs.sonarsource.com/sonarqube-server/user-guide/code-metrics/metrics-definition/) |
| **M5** | Características de calidad abordadas | Evalúa Reliability (Bugs), Security (Vulnerabilities), y Maintainability (Code Smells). | [Ver pilares de calidad en métricas](https://docs.sonarsource.com/sonarqube-server/user-guide/code-metrics/metrics-definition/) |
| **M6** | Configuración de reglas | Sí. Permite crear y ajustar "Quality Profiles" personalizados. | [Ver Quality Profiles](https://docs.sonarsource.com/sonarqube-server/quality-standards-administration/managing-quality-profiles/introduction/) |
| **M7** | Exportación de resultados | Soporta exportación por Web API (JSON) y reportes en PDF (edición Enterprise). | [Ver Reportes PDF](https://docs.sonarsource.com/sonarqube-server/user-guide/viewing-reports/pdf-reports/) |
| **M8** | Indicadores gráficos | Múltiples: Treemaps, Activity graphs, Ratings (A-E), y Project badges. | [Ver métricas y UI](https://docs.sonarsource.com/sonarqube-server/user-guide/code-metrics/metrics-definition/) |
| **M9** | Análisis de deuda técnica | Sí. Cuantifica el tiempo estimado (ej. "2d 4h") para limpiar el código basado en el modelo SQALE. | [Ver cálculo de Deuda Técnica](https://docs.sonarsource.com/sonarqube-server/user-guide/code-metrics/metrics-definition/) |
| **M10** | Revisiones manuales y falsos positivos | Sí. Permite gestionar el ciclo de vida del issue (ej. marcar como "False Positive" o "Accept"). | [Ver gestión en User Guide](https://docs.sonarsource.com/sonarqube-server/user-guide/) |
| **M11** | Tipo de licencia | Freemium. Edición "Community" open source y ediciones comerciales (Developer, Enterprise). | [Ver licencias y precios](https://www.sonarsource.com/plans-and-pricing/) |