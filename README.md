# Mini-Buscador de Productos con Duelo de Búsquedas en Java

Proyecto integrador de Estructura de Datos implementado en Jav

# Estructura del proyecto

- Producto.java: Clase del producto (código, nombre y precio).
- TablaHash.java: Tabla hash con exploración lineal y conteo de colisiones.
- Main.java: Menú principal y comparación de búsquedas.

 Funciones del menú

1. Cargar 10,000 productos de prueba: Genera 10,000 objetos `Producto` con códigos ordenados pero con saltos para provocar colisiones reales en la tabla hash, almacenándolos en `arregloProductos` y en `tablaHash`.
2. Ver los primeros 15 productos: Muestra los primeros 15 elementos cargados para tomar códigos de ejemplo.
3. Buscar producto (Duelo de Velocidad): Solicita un código y compara los tiempos de ejecución en nanosegundos (`ns`) entre búsqueda secuencial, búsqueda binaria y búsqueda en tabla hash.
4. Ver estadísticas de la Tabla Hash: Imprime el tamaño del arreglo (TAM), el total de elementos insertados y el número de colisiones ocurridas.
5. Salir: Finaliza la ejecución del programa.

# Prueba de tamaño de tabla (TAM)

Al variar el tamaño primo TAM en TablaHash.java (por ejemplo, entre 15013 y 10007 para 10,000 productos):

- Con un tamaño mayor (15013), el factor de carga es menor, hay más espacios libres y ocurren menos colisiones.
- Con un tamaño más ajustado (10007), el factor de carga sube cerca del 99.9 %, incrementando las colisiones y los desplazamientos de la exploración lineal

# Ejecución

1. Compila las tres clases (`Producto.java`, `TablaHash.java` y `Main.java`) en tu entorno Java / IDE
2. Ejecuta `Main` y sigue las opciones mostradas en consola
