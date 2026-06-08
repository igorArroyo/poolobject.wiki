En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utilizan herramientas específicas (PMD), herramientas de medición y valores umbrales (SourceMeter) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad [subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.

### Paquetes con defectos

*No se ha detectado ningún defecto a nivel de paquete (como dependencias cíclicas) que supere los umbrales de validación en el alcance de este análisis.*

### Clases con defectos

*Defectos dentro de clases - Medibles*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Large Class | Clase | `de.teamlapen.vampirism.util.Helper` | [Líneas 60-300](https://github.com/TeamLapen/Vampirism/blob/version/1.16/latest/src/main/java/de/teamlapen/vampirism/util/Helper.java#L60) | **WMC=82**, **CyclomaticComplexity=82**. TLOC anómalo superando Q3. | PMD (Reglas `GodClass` y `TooManyMethods`) cruzado con SourceMeter. |

*Defectos dentro de clases - Complejidad innecesaria*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Speculative Generality | Clase | `de.teamlapen.lib.lib.util.BasicCommand` | [Línea 6](https://github.com/TeamLapen/Vampirism/blob/version/1.16/latest/src/lib/java/de/teamlapen/lib/lib/util/BasicCommand.java#L6) | **WMA=0** (0 métodos abstractos). | PMD (Regla `AbstractClassWithoutAnyMethod`). Indica sobreingeniería. |

*Defectos dentro de clases -  Duplicación*

*No aparece ningún defecto de este grupo que supere los valores umbrales.*

*Defectos dentro de clases -  Lógica condicional*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Switch Statements / Nested Ifs | Método | `de.teamlapen.vampirism.world.gen.features.VampireDungeonFeature.place()` | [Líneas 47-120](https://github.com/TeamLapen/Vampirism/blob/version/1.16/latest/src/main/java/de/teamlapen/vampirism/world/gen/features/VampireDungeonFeature.java#L47) | **McCC=43** (Complejidad ciclomática crítica). | PMD (Regla `AvoidDeeplyNestedIfStmts`) validado visualmente. |

*Defectos entre clases - Datos*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Data Class | Clase | `de.teamlapen.vampirism.util.BlockVoxelshapes` | [Líneas 13-50](https://github.com/TeamLapen/Vampirism/blob/version/1.16/latest/src/main/java/de/teamlapen/vampirism/util/BlockVoxelshapes.java#L13) | **WMC=0**, WOC=0.000%, **NOPA=9** (9 atributos públicos, 0 comportamiento). | Identificado directamente mediante PMD (Regla `DataClass`). |

*Defectos entre clases – Herencia*

*No aparece ningún defecto de este grupo.*

*Defectos entre clases – Responsabilidad*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Inappropriate Intimacy | Clase | `de.teamlapen.lib.entity.EntityEventHandler` | [Línea 112](https://github.com/TeamLapen/Vampirism/blob/version/1.16/latest/src/lib/java/de/teamlapen/lib/entity/EntityEventHandler.java#L112) | **CBO** anómalamente alto (acoplamiento superior a Q3). | PMD (Regla `LawOfDemeter` por acceso directo al campo `player` ajeno). |

*Defectos entre clases - Adecuación al cambio*

*No aparece ningún defecto de este grupo.*

*Defectos entre clases - Biblioteca de clases*

*No aparece ningún defecto de este grupo.*

### Métodos con defectos

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Long Method | Método | `de.teamlapen.vampirism.world.gen.features.VampirismLakeFeature.place()` | [Líneas 31-100](https://github.com/TeamLapen/Vampirism/blob/version/1.16/latest/src/main/java/de/teamlapen/vampirism/world/gen/features/VampirismLakeFeature.java#L31) | **NPathComplexity = 2.582.775.024**, **NCSS=66**. | PMD (Reglas de métricas cognitivas) y SourceMeter. |
| Message Chains | Método | `de.teamlapen.vampirism.util.Helper.gettingSundamge()` | [Línea 120](https://github.com/TeamLapen/Vampirism/blob/version/1.16/latest/src/main/java/de/teamlapen/vampirism/util/Helper.java#L120) | Fuerte dependencia externa que dispara el **CBO**. | PMD (Regla `LawOfDemeter` encadenando llamadas hacia `VampirismConfig`). |
| Data Clumps | Método | `de.teamlapen.lib.lib.client.gui.widget.ScrollableListWithDummyWidget` | [Línea 82](https://github.com/TeamLapen/Vampirism/blob/version/1.16/latest/src/lib/java/de/teamlapen/lib/lib/client/gui/widget/ScrollableListWithDummyWidget.java#L82) | **NP=10** (Número de parámetros excesivo). | PMD (Regla `ExcessiveParameterList`). |

## Validación humana y objetiva de la identificación

El análisis automatizado carece de entendimiento semántico sobre el dominio del proyecto. Por ello, para evitar basar la calidad del software en falsos positivos o negativos, se ha realizado una inspección manual sobre las entidades anómalas detectadas:

* **Large Class (`Helper`)**: **Verdadero positivo (Justificado).** PMD acierta al marcarla como *GodClass* debido a sus altísimos niveles de complejidad (WMC=82). No obstante, en la arquitectura del *modding* de Minecraft es una práctica común agrupar funciones matemáticas y utilidades en clases estáticas masivas para no sobrecargar de métodos las entidades del juego, por lo que su refactorización podría no ser prioritaria.
* **Speculative Generality (`BasicCommand`)**: **Verdadero positivo.** PMD detecta una clase declarada como `abstract` que no contiene ningún método abstracto. Esto es un claro "olor" de sobreingeniería o de un diseño que se preparó para un futuro uso que nunca llegó a implementarse.
* **Switch Statements / Nested Ifs (`VampireDungeonFeature`)**: **Verdadero positivo.** La inspección humana confirma una complejidad ciclomática desbordante (McCC=43) provocada por el anidamiento masivo de `if-else`. La generación procedimental de la mazmorra debería fragmentarse utilizando patrones de diseño o delegación.
* **Data Class (`BlockVoxelshapes`)**: **Falso positivo (Limitación de framework).** Aunque SourceMeter y PMD detectan una clase con 9 atributos públicos y ningún método, este es un diseño obligatorio exigido por Forge para inicializar y registrar las cajas de colisión (*hitboxes*) estáticas del *mod*. Dotarla de comportamiento rompería el ciclo de carga.
* **Inappropriate Intimacy / Law of Demeter (`EntityEventHandler`)**: **Falso positivo (Dependencia de API).** PMD marca como defecto el encadenamiento `event.player` asumiendo un alto acoplamiento. Sin embargo, en el sistema de eventos de Forge, el objeto `Event` es un mero contenedor del que es obligatorio extraer las entidades, por lo que la regla de Demeter no es aplicable en este contexto arquitectónico.
* **Long Method (`VampirismLakeFeature`)**: **Verdadero positivo.** Las métricas de SourceMeter y la complejidad NPath de PMD exponen un método colosal e inmanejable. La validación manual confirma que todo el algoritmo de generación del lago está incrustado en un único bloque de código que requiere una extracción de métodos urgente.
* **Message Chains (`Helper.gettingSundamge`)**: **Falso positivo.** PMD alerta de cadenas de llamadas hacia `VampirismConfig`. En un entorno de *mods*, acceder al Singleton de configuración global para consultar parámetros (como el daño solar) es el estándar arquitectónico correcto, no un defecto de encapsulamiento.
* **Data Clumps (`ScrollableListWithDummyWidget`)**: **Verdadero positivo.** PMD advierte de una lista excesiva de 10 parámetros sueltos (coordenadas, dimensiones, colores). La revisión manual confirma que estos parámetros siempre viajan juntos y deberían agruparse en un objeto DTO (como `WidgetContext` o `RenderBounds`).