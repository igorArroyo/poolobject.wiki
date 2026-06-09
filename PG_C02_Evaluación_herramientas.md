# Evaluación de Herramientas de Calidad de Código

En esta sección se evalúa la herramienta seleccionada (**SonarQube / SonarCloud**) utilizando las métricas formalizadas bajo el estándar ISO/IEC 9126. Se adjuntan evidencias directas de la documentación oficial para justificar cada valor.

## Vídeo Screencast (Caso de Estudio)
A continuación, se presenta el caso de estudio de evaluación de calidad aplicado sobre el repositorio *poolobject*:
* **Enlace al vídeo: https://universidaddeburgos-my.sharepoint.com/:v:/g/personal/iao1005_alu_ubu_es/IQCbsWedqJtoQKpESMYYdmSCASoMZ6uuiwo5qZSUS_7599s?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&email=clopezno%40ubu.es&e=65gUc2 

## Tabla Resumen de Evaluación

| Características evaluadas | Codacy | Codebeat | Code Climate | SonarQube |
| :--- | :--- | :--- | :--- | :--- |
| Lenguaje de programación sobre los que trabajan | | | | [42](https://docs.sonarsource.com/sonarqube-server/analyzing-source-code/languages/overview/) |
| Integración con repositorios de gestión de proyectos | | | | [Sí](https://docs.sonarsource.com/sonarqube-server/devops-platform-integration/) |
| Herramienta independiente o solo accesible desde servicio on cloud | | | | [Ambos](https://www.sonarsource.com/products/) |
| Número de métricas de código que calcula | | | | [120](https://docs.sonarsource.com/sonarqube-server/user-guide/code-metrics/metrics-definition/) |
| Número de características | | | | [3](https://docs.sonarsource.com/sonarqube-server/user-guide/code-metrics/metrics-definition/) |
| Configuración de reglas/issue/heurísticas de calidad | | | | [Sí](https://docs.sonarsource.com/sonarqube-server/quality-standards-administration/managing-quality-profiles/introduction/) |
| Exportación de resultados (cvs/html/xml) | | | | [JSON, PDF](https://docs.sonarsource.com/sonarqube-server/user-guide/viewing-reports/pdf-reports/) |
| Número de indicadores gráficos con los que trabaja | | | | [6](https://docs.sonarsource.com/sonarqube-server/user-guide/code-metrics/metrics-definition/) |
| Analiza la deuda técnica (sí/no) | | | | [Sí](https://docs.sonarsource.com/sonarqube-server/user-guide/code-metrics/metrics-definition/) |
| Gestiona las revisiones manuales y falsos positivos detectados por la aplicación (sí/no) | | | | [Sí](https://docs.sonarsource.com/sonarqube-server/user-guide/) |
| Tipo de licencia tiene la aplicación | | | | [LGPLv3](https://www.sonarsource.com/plans-and-pricing/) |