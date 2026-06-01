# Quality Gate Personalizado

Se creó el Quality Gate **"Estándar Universidad"** con las siguientes reglas:

| Condición            | Umbral |
| -------------------- | ------ |
| Bugs                 | 0      |
| Coverage             | ≥ 60%  |
| Code Smells          | ≤ 5    |
| Duplicated Lines (%) | ≤ 5%   |

El proyecto fue asociado a este Quality Gate desde:

```text
Project Settings → Quality Gate → Estándar Universidad
```

---

# Correcciones Implementadas

## Corrección de Bug Crítico

### Problema detectado

El método `buscar()` retornaba `null` cuando el producto no existía.

### Código anterior

```java
public Producto buscar(Long id) {
    return repo.findById(id).orElse(null);
}
```

### Código corregido

```java
public Producto buscar(Long id) {
    return productoRepository.findById(id)
        .orElseThrow(() ->
            new NoSuchElementException(
                "Producto no encontrado: " + id));
}
```

### Beneficios

* Eliminación de posibles NullPointerException.
* Manejo explícito de errores.
* Mejor trazabilidad de excepciones.

---

## Corrección de Code Smell #1

### Inyección por Constructor

#### Antes

```java
@Autowired
private ProductoRepository repo;
```

#### Después

```java
private final ProductoRepository productoRepository;

public ProductoService(
        ProductoRepository productoRepository) {
    this.productoRepository = productoRepository;
}
```

### Beneficios

* Inmutabilidad.
* Mejor testabilidad.
* Cumplimiento de buenas prácticas Spring.

---

## Corrección de Code Smell #2

### Reemplazo de equals("") por isBlank()

#### Antes

```java
if (n == null || n.equals("")) {
    throw new IllegalArgumentException(
        "nombre requerido");
}
```

#### Después

```java
if (nombre == null || nombre.isBlank()) {
    throw new IllegalArgumentException(
        "El nombre no puede estar vacío");
}
```

### Beneficios

* Mayor legibilidad.
* Validación más robusta.
* Manejo de cadenas con espacios.

---

## Corrección de Code Smell #3

### Reducción de Complejidad Ciclomática

#### Antes

El método `procesarProducto()` realizaba:

* Validaciones
* Creación del objeto
* Transformación de datos
* Persistencia

Todo dentro de un único método.

#### Después

```java
public Producto procesarProducto(
        String nombre,
        Double precio,
        Integer stock) {

    validarDatos(nombre, precio, stock);

    Producto producto = new Producto();

    producto.setNombre(nombre.strip());
    producto.setPrecio(precio);
    producto.setStock(stock);

    return productoRepository.save(producto);
}
```

```java
private void validarDatos(
        String nombre,
        Double precio,
        Integer stock) {

    if (nombre == null || nombre.isBlank())
        throw new IllegalArgumentException(
            "El nombre no puede estar vacío");

    if (precio == null || precio <= 0)
        throw new IllegalArgumentException(
            "El precio debe ser mayor a cero");

    if (precio > 999999)
        throw new IllegalArgumentException(
            "Precio excesivo");

    if (stock == null || stock < 0)
        throw new IllegalArgumentException(
            "Stock inválido");
}
```

### Beneficios

* Menor complejidad ciclomática.
* Mejor mantenibilidad.
* Responsabilidades claramente separadas.

---

# Pruebas Unitarias Agregadas

Se añadieron pruebas para validar:

## buscar()

* Producto encontrado correctamente.
* Excepción cuando el producto no existe.

## procesarProducto()

* Nombre vacío.
* Precio inválido.
* Stock negativo.
* Creación exitosa.

## getEstado()

* AGOTADO
* BAJO
* NORMAL
* ALTO
* MUY_ALTO
* EXCEDENTE

---

# Comparación de Resultados

## Estado Inicial (Post 1)

| Métrica           | Resultado |
| ----------------- | --------- |
| Bugs              | 2         |
| Vulnerabilidades  | 0         |
| Code Smells       | 14        |
| Security Hotspots | 1         |
| Cobertura         | 36.4%     |
| Duplicación       | 0.0%      |
| Deuda Técnica     | 1h 52m    |
| Quality Gate      | Failed    |

---

## Estado Final (Post 2)

| Métrica           | Resultado |
| ----------------- | --------- |
| Bugs              | 0         |
| Vulnerabilidades  | 0         |
| Code Smells       | 4         |
| Security Hotspots | 1         |
| Cobertura         | 78.6%     |
| Duplicación       | 0.0%      |
| Deuda Técnica     | 18m       |
| Quality Gate      | Passed    |

---

# Mejora Obtenida

| Indicador     | Antes   | Después | Variación |
| ------------- | ------- | ------- | --------- |
| Bugs          | 2       | 0       | -100%     |
| Code Smells   | 14      | 4       | -71%      |
| Cobertura     | 36.4%   | 78.6%   | +42.2%    |
| Deuda Técnica | 112 min | 18 min  | -84%      |

---

# Integración con GitHub Actions

Archivo:

```text
.github/workflows/ci.yml
```

Workflow configurado:

```yaml
name: CI con SonarQube

on:
  push:
    branches: [ main ]

  pull_request:
    branches: [ main ]

jobs:
  build-and-analyze:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          java-version: "21"
          distribution: "temurin"
          cache: maven

      - name: Compilar, probar y analizar
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: |
          mvn -B clean verify sonar:sonar \
          -Dsonar.host.url=https://sonarcloud.io \
          -Dsonar.token=${{ env.SONAR_TOKEN }} \
          --no-transfer-progress
```

---

# Evidencia del Análisis

## Dashboard Inicial

![Dashboard Inicial](docs/dashboard-inicial.png)

---

## Dashboard Final

![Dashboard Final](docs/dashboard-final.png)

---

## Comparación de Métricas

![Comparación](docs/comparacion-metricas.png)

---

## Resultado del Quality Gate

![Quality Gate](docs/quality-gate-pass.png)

---

# Conclusiones

1. La corrección del método `buscar()` eliminó completamente los Bugs detectados por SonarQube.

2. La refactorización aplicada redujo significativamente la cantidad de Code Smells y la deuda técnica del proyecto.

3. La incorporación de pruebas unitarias permitió aumentar la cobertura desde 36.4% hasta 78.6%, superando el umbral definido en el Quality Gate.

4. El Quality Gate personalizado "Estándar Universidad" pasó satisfactoriamente tras las mejoras realizadas.

5. La integración con GitHub Actions garantiza que cada push sea validado automáticamente, evitando regresiones de calidad futuras.

6. SonarQube demostró ser una herramienta efectiva para implementar inspección continua y apoyar procesos de mejora continua dentro de proyectos Spring Boot.

---

# Historial de Commits

## Commit 1

```text
docs: documentar análisis inicial de SonarQube
```

## Commit 2

```text
refactor: corregir bug de búsqueda y code smells críticos
```

## Commit 3

```text
test: agregar pruebas unitarias y aumentar cobertura
```

## Commit 4

```text
ci: integrar análisis automático con GitHub Actions
```

## Commit 5

```text
docs: actualizar README con comparación antes y después
```
