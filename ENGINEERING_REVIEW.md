# ENGINEERING REVIEW — NexCode Sales
**Jornada 01 — Engineering Review**  
**Fecha de referencia:** 30/11/2026  
**Proyecto semestral:** NexCode Sales — Sistema de Gestión de Ventas e Inventario  
**Equipo:** Colque Mita German Wilfredo, Pozo Teran Axel Erwin, García Limachi Paola Andrea y Andreia Jarjury.

> **Alcance de esta revisión:** se revisó el código y la documentación que actualmente están disponibles en el repositorio. El README describe una aplicación de consola en C# y .NET 8 con persistencia local JSON. No se encontró implementación de Windows Forms ni conexión a SQL Server. Las funciones que no existen se registran como mejoras pendientes, sin presentarlas como terminadas.

---

## MISIÓN 01 — Technical Assessment

### 1. Lógica de programación: validación de una venta

**Ubicación:** `src/NexCodeSales/Services/Store.cs` — método `RegisterSale`.

```csharp
var product = Products.FirstOrDefault(p => p.Id == productId);
if (product is null || quantity <= 0 || product.Stock < quantity) return false;
```

**Qué hace:** busca el producto y comprueba que exista, que la cantidad sea positiva y que haya existencias suficientes.

**Importancia:** evita registrar una venta de un producto inexistente o con stock insuficiente.

### 2. Arreglos o colecciones

**Ubicación:** `src/NexCodeSales/Services/Store.cs`.

```csharp
public List<Product> Products { get; private set; } = [];
public List<Sale> Sales { get; private set; } = [];
```

**Qué hace:** mantiene listas de productos y ventas en memoria y las carga desde archivos JSON al iniciar el servicio.

**Importancia:** permite consultar el inventario y el historial de ventas durante la ejecución.

### 3. Programación orientada a objetos

**Ubicación:** `src/NexCodeSales/Models/Product.cs` y `src/NexCodeSales/Models/Sale.cs`.

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public int Stock { get; set; }
}
```

**Qué hace:** representa cada producto mediante una clase con identificador, nombre, precio y existencias. La clase `Sale` representa una venta y calcula el total mediante `Quantity * UnitPrice`.

**Importancia:** separa los datos del negocio de las instrucciones del menú y facilita mantener el sistema.

### 4. Formularios y eventos en Windows Forms

**Estado:** **Pendiente; no está implementado en la versión revisada.**

El `README.md` y `docs/arquitectura.md` describen una aplicación de consola. La interacción se realiza mediante `Console.ReadLine`, `Console.WriteLine` y un menú en `src/NexCodeSales/Program.cs`. No se encontró un formulario Windows Forms ni eventos de botones.

**Mejora propuesta:** si el equipo decide incorporar una interfaz gráfica, diseñar formularios para productos, inventario, ventas e historial, y conectar sus botones con los métodos del servicio. Esta ampliación debe planificarse antes de considerarla implementada.

### 5. Integración de C# con SQL Server

**Estado:** **Pendiente; no está implementada en la versión revisada.**

La persistencia actual se realiza mediante JSON en `src/NexCodeSales/Services/Store.cs`:

```csharp
private static void Save<T>(string path, T value) =>
    File.WriteAllText(path, JsonSerializer.Serialize(value,
        new JsonSerializerOptions { WriteIndented = true }));
```

**Qué hace:** convierte las colecciones a JSON y las escribe en archivos locales.

**Importancia:** permite conservar productos y ventas sin una base de datos servidor. Sin embargo, no permite todavía compartir los datos de forma centralizada entre varios equipos mediante SQL Server.

**Mejora propuesta:** diseñar las tablas de productos, ventas y detalles de venta; definir claves primarias y foráneas; y desarrollar repositorios con `Microsoft.Data.SqlClient` o una tecnología aprobada por el equipo.

### Resultado de la Misión 01

La versión revisada demuestra lógica de programación, colecciones, clases y persistencia JSON. Windows Forms y SQL Server son mejoras pendientes y no deben marcarse como implementadas.

---

## MISIÓN 02 — Database Assessment

### Estado actual de los datos

La versión inicial no utiliza un motor de base de datos SQL ni contiene tablas SQL. Utiliza dos archivos JSON:

- `data/products.json`: productos.
- `data/sales.json`: historial de ventas.

El servicio `Store` carga las listas al iniciar, registra productos y ventas, actualiza el stock cuando se registra una venta y vuelve a guardar los archivos.

### Matriz de operaciones de la versión actual

| Recurso actual | Create | Read | Update | Delete |
|---|---|---|---|---|
| Productos (`products.json`) | Sí | Sí | Parcial | Pendiente |
| Ventas (`sales.json`) | Sí | Sí | N/A | N/A |
| Tablas SQL | N/A | N/A | N/A | N/A |

**Explicación:**

- **Productos:** se agregan mediante `AddProduct`, se consultan desde la lista y se muestran en el inventario. El stock se actualiza al registrar una venta. No se encontró un método general para editar o eliminar productos.
- **Ventas:** se crean mediante `RegisterSale` y se consultan en el historial. No se encontraron operaciones para editar o eliminar ventas.
- **SQL Server:** no hay tablas ni operaciones SQL en el código revisado. Por eso no corresponde marcar operaciones CRUD de SQL como realizadas.

### Mejoras pendientes relacionadas con datos

1. Definir con el equipo si la siguiente versión seguirá usando JSON o migrará a una base de datos relacional.
2. Si se aprueba SQL Server, diseñar tablas para productos, ventas y detalles de venta, con claves y restricciones.
3. Evitar inconsistencias entre el stock y las ventas mediante operaciones transaccionales cuando se implemente la base de datos.
4. Definir si el sistema necesita editar o eliminar productos y cómo se corregirán ventas registradas por error.
5. Implementar copias de seguridad y pruebas de recuperación.
6. Probar los archivos JSON ante datos vacíos, dañados o rutas sin permisos.

---

## MISIÓN 03 — Infrastructure Request

### Solicitud preliminar para NexCode Sales

**Estado actual**

La aplicación es de consola y se ejecuta localmente con C# y .NET 8. Los archivos JSON se guardan en el entorno local de ejecución. En la versión revisada no existe un servicio web ni una base de datos central que necesite instalarse en un servidor.

**Componentes que necesitan instalarse**

- En el equipo de cada usuario: aplicación NexCode Sales y .NET 8 Runtime/SDK según el método de ejecución.
- En un servidor: no se requiere un componente para la versión actual de un solo equipo.
- Para uso compartido por varios usuarios, primero se debe diseñar una arquitectura cliente-servidor o una API y definir una base de datos central. Esa parte todavía no está desarrollada.

**Sistema operativo y software**

- Cliente: Windows u otro sistema compatible con .NET 8, según las pruebas del equipo.
- Software: .NET 8 Runtime para ejecutar la aplicación; .NET 8 SDK para compilar y desarrollar.
- Motor de base de datos: ninguno en la versión actual. La persistencia es JSON.
- SQL Server: posible opción futura, su versión y edición deben definirse si el equipo aprueba la migración.

**Recursos preliminares**

| Recurso | Solicitud para versión actual |
|---|---|
| vCPU de servidor | 0; no requiere servidor |
| RAM de servidor | 0 GB; no requiere servidor |
| Almacenamiento de servidor | 0 GB; los JSON permanecen en el equipo local |

Para una futura versión centralizada, el equipo deberá presentar una nueva solicitud de recursos después de definir API, motor de datos, cantidad de usuarios y volumen esperado. No se asignan recursos de servidor sin esos datos.

**Cómo se conectan los usuarios**

En la versión actual, el usuario abre la aplicación local y trabaja con los archivos JSON del proyecto. No existe conexión de red entre usuarios ni conexión a SQL Server.

**Justificación**

Solicitar una máquina virtual para la versión actual no aportaría una función real, porque el sistema no tiene un servicio que se ejecute en servidor. La infraestructura de servidor tendrá sentido cuando se implemente una API o servicio compartido y una base de datos central para que varios equipos trabajen sobre la misma información.

### Estado de la solicitud

**No se solicita servidor para la versión actual.** Se propone revisar nuevamente la infraestructura cuando el equipo defina y desarrolle la arquitectura centralizada.

---

## Conclusión técnica y acuerdos que debe validar el equipo

NexCode Sales tiene una aplicación de consola en C# y .NET 8, con operaciones iniciales de productos y ventas y persistencia local JSON. La revisión no encontró formularios Windows Forms ni integración SQL Server. Antes de solicitar infraestructura, el equipo debe decidir si esas funciones forman parte del siguiente alcance, definir responsables y actualizar la documentación cuando se implementen.


## PLAN DE MEJORA TÉCNICA — NexCode Sales

Las siguientes propuestas amplían la revisión sin presentar como terminadas funciones que todavía no existen. La prioridad es proteger la información de ventas e inventario y mantener el código fácil de ampliar.

### 1. Mejoras funcionales

| Módulo | Mejora propuesta | Beneficio |
|---|---|---|
| Productos | Editar nombre, precio y descripción con validaciones | Mantener el catálogo actualizado |
| Inventario | Registrar entradas, salidas y ajustes | Conocer por qué cambia el stock |
| Ventas | Guardar detalle, cantidad y precio aplicado | Conservar el historial de cada operación |
| Validación | Rechazar cantidades cero o negativas y precios inválidos | Reducir errores |
| Búsqueda | Buscar por código, nombre o categoría | Encontrar productos con rapidez |
| Reportes | Mostrar ventas por fecha y total | Facilitar el seguimiento |
| Historial | Consultar una venta y sus productos | Revisar operaciones anteriores |
| Respaldo | Crear y recuperar copias de JSON | Reducir el riesgo de pérdida |

### 2. Reglas de negocio recomendadas

- El identificador de cada producto debe ser único.
- Precio y cantidad deben ser valores válidos.
- Una venta solo se registra si todos los productos existen y tienen stock suficiente.
- El stock se descuenta una sola vez cuando la venta se confirma.
- El detalle de venta debe conservar el precio aplicado en ese momento; un cambio futuro del precio no debe modificar ventas anteriores.
- Una venta no debería borrarse sin control. Para corregirla, conviene definir una anulación que deje constancia y revierta el stock de forma controlada.
- Si se permite editar productos, los cambios no deben alterar el historial de ventas.

### 3. Arquitectura y calidad del código

**Separación de responsabilidades:** mantener Product y Sale como modelos; Store como coordinador de operaciones; y separar la lectura y escritura JSON en una clase de persistencia. Así, una futura migración a SQL Server no obliga a reescribir las reglas de negocio.

**Validación centralizada:** concentrar las reglas de stock, precio y cantidades en servicios. Una futura interfaz gráfica debe llamar a esos servicios en lugar de duplicar las validaciones.

**Manejo de errores:** diferenciar datos inválidos, archivos inexistentes, permisos insuficientes y JSON dañado. Un error de lectura no debe sobrescribir datos válidos.

**Dinero:** mantener decimal para precios y totales, definir la moneda utilizada y establecer el número de decimales según las reglas del negocio.

### 4. Evolución de JSON a SQL Server

La migración tiene sentido cuando se necesite compartir inventario entre varios equipos o centralizar las ventas.

Modelo relacional inicial propuesto:

| Tabla futura | Campos principales | Relación |
|---|---|---|
| Productos | IdProducto, Codigo, Nombre, Precio, Stock, Activo | Una fila por producto |
| Ventas | IdVenta, Fecha, Total, Estado | Una venta tiene varios detalles |
| DetalleVenta | IdDetalle, IdVenta, IdProducto, Cantidad, PrecioUnitario, Subtotal | Une ventas y productos |
| MovimientosInventario | IdMovimiento, IdProducto, Fecha, Tipo, Cantidad, Motivo | Registra cambios de stock |

Este diseño es una propuesta, no una descripción de tablas que ya existan. Las claves foráneas deben asegurar que cada detalle corresponda a una venta y a un producto válido.

**Registro transaccional de una venta:** validar el stock, insertar la venta, insertar sus detalles y actualizar existencias dentro de una misma transacción. Si una parte falla, se revierte toda la operación. Así se evita registrar una venta sin descontar stock o descontar stock sin una venta válida.

**Migración de JSON:** realizar una copia de los archivos originales, importar productos y ventas, comparar cantidades y totales y conservar los archivos como respaldo hasta verificar los resultados.

### 5. Interfaz gráfica futura

Si el equipo aprueba Windows Forms, se proponen estas pantallas:

- **Inicio:** resumen de productos, alertas de bajo stock y accesos.
- **Productos:** listado, búsqueda, alta y edición.
- **Nueva venta:** selección de productos, cantidades, total y confirmación.
- **Historial:** búsqueda por fecha y consulta de detalles.
- **Inventario:** entradas, salidas y ajustes con motivo.
- **Reportes:** totales por período y productos más vendidos.

La interfaz debe reutilizar los servicios existentes. No debe contener las reglas principales ni escribir directamente en archivos o tablas.

### 6. Seguridad y control de acceso

- Si el sistema se usa por varias personas, definir perfiles como administrador y vendedor.
- Permitir a cada perfil solo las operaciones necesarias.
- Validar los datos en la interfaz y en la lógica de negocio.
- Si se incorpora SQL Server, usar consultas parametrizadas, permisos mínimos y credenciales fuera del repositorio.
- Mantener un registro de anulaciones y ajustes de inventario.
- Proteger respaldos y evitar guardar datos personales innecesarios.

### 7. Pruebas y criterios de aceptación

| Prueba | Procedimiento | Criterio para aprobar |
|---|---|---|
| Alta de producto | Registrar un producto válido | Aparece en inventario y persiste al reiniciar |
| Datos inválidos | Ingresar precio o stock no válido | Se rechaza y se informa el motivo |
| Venta correcta | Vender con stock suficiente | Registra la venta y descuenta la cantidad exacta |
| Stock insuficiente | Vender más unidades de las disponibles | No registra la venta ni cambia el stock |
| Historial | Consultar una venta reciente | Muestra productos, cantidades y total |
| Persistencia | Cerrar y abrir | Productos y ventas siguen disponibles |
| JSON dañado | Probar una copia inválida | Informa el error y conserva la copia válida |
| Edición | Cambiar datos de un producto | Conserva el precio histórico de ventas |
| Anulación futura | Anular una venta de prueba | Registra la anulación y ajusta stock una sola vez |
| SQL futuro | Simular un error durante una transacción | No queda una operación incompleta |

Las pruebas de Windows Forms y SQL Server se aplicarán solo después de desarrollar esos módulos. Las pruebas actuales corresponden a la aplicación de consola y sus archivos JSON.

### 8. Riesgos y prevención

| Riesgo | Efecto | Medida preventiva |
|---|---|---|
| JSON dañado | Pérdida de datos | Validación y respaldos |
| Datos separados entre usuarios | Inventarios diferentes | Almacenamiento central cuando sea necesario |
| Venta parcialmente registrada | Diferencia entre venta y stock | Operación atómica y transacciones SQL |
| Cambio de precio | Historial incorrecto | Guardar precio en el detalle de venta |
| Eliminación accidental | Pérdida de trazabilidad | Desactivación y anulación controlada |
| Reglas duplicadas | Resultados diferentes | Servicios compartidos |

### 9. Hoja de ruta

**Etapa 1 — Fortalecer la versión actual:** completar validaciones, edición de productos, manejo de errores y respaldos JSON.

**Etapa 2 — Mejorar ventas e inventario:** registrar movimientos, conservar el precio histórico y definir anulaciones.

**Etapa 3 — Pruebas y documentación:** probar casos normales y errores, documentar instalación, uso y recuperación.

**Etapa 4 — Decisión de arquitectura:** determinar si el sistema seguirá siendo local o necesita varios usuarios y datos centralizados.

**Etapa 5 — Interfaz y base de datos:** si se aprueba el cambio, desarrollar Windows Forms y SQL Server por etapas, reutilizando las reglas actuales.

**Etapa 6 — Despliegue:** preparar instalador, configuración, respaldos y soporte después de validar la versión.

### 10. Organización del trabajo en equipo

Para que las mejoras se conviertan en tareas reales, se recomienda asignar responsables desde GitHub Projects:

- **Análisis:** documentar reglas y procesos de venta.
- **Lógica:** implementar y probar productos, ventas e inventario.
- **Persistencia:** fortalecer JSON y preparar el diseño de migración.
- **Interfaz y documentación:** mantener instrucciones, capturas y manual de usuario.

Cada tarea debe tener descripción, responsable, criterio de aceptación y evidencia. Los cambios deben realizarse en ramas separadas y revisarse antes de integrarse a main.

### 11. Indicadores de avance

- Porcentaje de pruebas funcionales aprobadas.
- Número de errores críticos pendientes.
- Diferencias detectadas entre stock y ventas.
- Porcentaje de operaciones que conservan sus datos después de reiniciar.
- Tiempo necesario para registrar y consultar una venta.
- Porcentaje de tareas completadas con evidencia.

**Decisión técnica:** NexCode Sales funciona como aplicación local de consola con JSON. La prioridad es fortalecer la exactitud de ventas e inventario. Windows Forms, SQL Server y el uso multiusuario deben tratarse como una evolución planificada, no como características actuales.
