# Reingeniería de `AplicacionContable.jar`

Proyecto Java reconstruido mediante ingeniería inversa (JD-GUI 1.6.6) y corregido mediante reingeniería de software para resolver el error en el cálculo del IVA (15 % sobre la base imponible).

## Error identificado y corrección

En la clase `contable.Calculadora`, método `calcular(BigDecimal precio, int cantidad)`, el IVA se calculaba sobre el `subtotal` en lugar de sobre la `baseImponible` (`subtotal - descuento`):

- **Antes (incorrecto):**
  ```java
  BigDecimal iva = subtotal.multiply(new BigDecimal("0.15")).setScale(2, RoundingMode.HALF_UP);
  ```
- **Después (corregido):**
  ```java
  BigDecimal iva = baseImponible.multiply(new BigDecimal("0.15")).setScale(2, RoundingMode.HALF_UP);
  ```

Las demás funcionalidades se conservan intactas: validación de valores positivos y producto no vacío, descuentos escalonados (10 % para subtotal ≥ `$500`, 5 % para subtotal ≥ `$100` y 0 % para valores menores), redondeo `RoundingMode.HALF_UP` a 2 decimales y controles gráficos Swing (*Calcular factura*, *Limpiar* y *Salir*).

## Estructura del proyecto

```text
.
├── pom.xml
├── src/main/java/contable/
│   ├── Calculadora.java
│   ├── Factura.java
│   └── Main.java
├── dist/
│   └── AplicacionContable.jar
├── capturas/
│   └── *.png
└── README.md
```

## Cómo abrir, compilar y ejecutar en Apache NetBeans

El proyecto utiliza el formato estándar **Java with Maven** compatible con Apache NetBeans (Java 8+):

1. Abrir **Apache NetBeans**.
2. Seleccionar **File → Open Project...** y elegir la carpeta raíz del repositorio (contiene `pom.xml`).
3. Ejecutar **Clean and Build** para compilar y generar `target/AplicacionContable.jar`.
4. Ejecutar **Run Project (F6)** para iniciar la interfaz gráfica (`contable.Main`).

## Compilación y ejecución desde línea de comandos

```bash
mvn clean package
java -jar target/AplicacionContable.jar
```

También se incluye el ejecutable ya compilado en `dist/AplicacionContable.jar`:

```bash
java -jar dist/AplicacionContable.jar
```

## Resumen de validación

| Prueba | Producto | Precio | Cant. | Subtotal | Descuento | Base imponible | IVA (15 %) | Total |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Original (erróneo) | Monitor | $125.00 | 4 | $500.00 | $50.00 (10 %) | $450.00 | $75.00 | $525.00 |
| Prueba 1 (corregida) | Monitor | $125.00 | 4 | $500.00 | $50.00 (10 %) | $450.00 | **$67.50** | **$517.50** |
| Prueba 2 (corregida) | Teclado | $50.00 | 4 | $200.00 | $10.00 (5 %) | $190.00 | **$28.50** | **$218.50** |
| Prueba 3 (corregida) | Mouse | $25.00 | 2 | $50.00 | $0.00 (0 %) | $50.00 | **$7.50** | **$57.50** |
| Prueba 4 (validación) | Cable HDMI | -$10.00 | 2 | — | — | — | Error controlado | — |
