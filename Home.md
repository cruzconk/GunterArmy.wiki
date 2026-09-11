# Wiki — El Ejército de Gunters del Rey Helado (patrón Flyweight)

## 1. Identificación de estado intrínseco vs. extrínseco

| Estado | Datos | Motivo |
|---|---|---|
| **Intrínseco** (compartido) | `tipo` ("Normal" / "Con sombrero"), `sonido` ("Wenk") | Solo existen **2 combinaciones posibles** en todo el ejército. Miles de Gunters comparten exactamente los mismos valores, así que no depende de cada pingüino individual: se puede guardar una sola vez y reutilizar. |
| **Extrínseco** (único por objeto) | `x`, `y` (posición en el iceberg) | Cada pingüino está parado en un lugar distinto del iceberg. No se puede compartir: se calcula/guarda por fuera del Flyweight y se le pasa como parámetro cuando se necesita. |

## 2. Las cuatro piezas del patrón (paquete `conflyweight`)

- **Flyweight — `Gunter`**: solo contiene `tipo` y `sonido` (estado intrínseco). Su método `hacerSonido(x, y)` recibe la posición desde afuera en lugar de guardarla.
- **Contexto — `PosicionGunter`**: contiene `x`, `y` (estado extrínseco) y una referencia al `Gunter` compartido que le corresponde. Su método `activar()` simplemente delega en el Flyweight, pasándole su propia posición.
- **Fábrica Flyweight — `FabricaGunter`**: mantiene un `HashMap<String, Gunter>` como *pool*. Cuando el cliente pide un Gunter de cierto tipo, la fábrica revisa si ya existe en el pool: si existe lo devuelve, si no lo crea una única vez y lo guarda. Por eso, sin importar cuántos pingüinos se simulen, el pool nunca crece más allá de la cantidad de tipos distintos (2).
- **Cliente — `Main`**: genera 100 000 `PosicionGunter` (posiciones aleatorias, alternando entre los 2 tipos vía `FabricaGunter`), los activa a todos y al final imprime cuántos objetos `Gunter` (Flyweight) se crearon en total.

## 3. Versión sin Flyweight (paquete `sinflyweight`)

`GunterCompleto` guarda **todo** el estado (tipo, sonido, x, y) en cada instancia. No hay fábrica ni reutilización: por cada pingüino simulado se crea un objeto nuevo completo. Esto sirve como línea base para comparar contra la versión con Flyweight, bajo las mismas condiciones (misma cantidad de Gunters: 100 000).

## 4. Medición de memoria

Se usó la clase `util.MemoryDisplay` (basada en `Runtime.getRuntime()`) para medir la memoria usada por la JVM justo antes y justo después de crear el ejército completo, en cada versión, bajo las mismas condiciones (`-Xms32m -Xmx512m`, JDK 21). Los resultados fueron consistentes en varias corridas:

### Tabla comparativa (datos reales medidos)

| | Con Flyweight | Sin Flyweight |
|---|---|---|
| **Objetos de gran tamaño creados** (Gunter / GunterCompleto) | **2** | **100 000** |
| Memoria usada — antes de crear el ejército | 1.51 MB | 1.51 MB |
| Memoria usada — después de crear el ejército | 4.06 MB | 4.81 MB |
| **Memoria consumida (MB)** *(después − antes)* | **2.55 MB** | **3.30 MB** |

### Lectura de los resultados

- La diferencia más contundente y directa que demuestra el patrón es la **cantidad de objetos "pesados" creados: 2 contra 100 000**. Ese es el problema real que tenía el Rey Helado (su máquina se quedaba sin recursos por crear un objeto completo por cada pingüino) y es justamente lo que el Flyweight evita.
- La diferencia de memoria total (2.55 MB vs 3.30 MB, ~30% más sin Flyweight) es menor de lo que se podría esperar porque, en este ejemplo, el estado intrínseco (`tipo`, `sonido`) son *Strings* cortos que Java ya reutiliza automáticamente vía el *string pool* — no se duplican por cada objeto en ninguna de las dos versiones. La diferencia medida corresponde al costo de tener 100 000 *cabeceras de objeto* (`object header`) más una referencia adicional en cada `GunterCompleto`, en vez de reutilizar un único objeto compartido.
- En un caso real (como el del Rey Helado, donde "crear cada pingüino completo" implicaría texturas, modelos 3D, sonidos grabados, etc. — datos realmente pesados), el estado intrínseco sí sería costoso de duplicar, y el ahorro de memoria del Flyweight sería mucho más dramático que en esta simulación con datos livianos. Aun así, el punto central del patrón —evitar crear 100 000 objetos cuando solo hacen falta 2— queda demostrado de forma clara e inequívoca por el conteo de objetos Flyweight creados.

## 5. Diagrama de clases UML

<img width="921" height="595" alt="diagrama-uml" src="https://github.com/user-attachments/assets/42787d2e-8ca9-4c62-849a-ae826681b0a3" />

