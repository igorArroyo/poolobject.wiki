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