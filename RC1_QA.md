# NexCode Sales — Release Candidate 1 (v1.0.0-rc.1)

## Objetivo
Entregar una versión candidata para pruebas de productos, inventario y ventas.

## Instalación y ejecución
1. Descargar el artefacto `NexCodeSales-RC1-win-x64` desde la ejecución exitosa de GitHub Actions.
2. Extraer el ZIP en una carpeta local.
3. Ejecutar `NexCodeSales.exe` desde PowerShell o haciendo doble clic. El paquete incluye el runtime necesario para Windows x64.
4. Para compilar desde el código, instalar .NET 8 SDK y ejecutar `dotnet restore ./src/NexCodeSales/NexCodeSales.csproj` y `dotnet build ./src/NexCodeSales/NexCodeSales.csproj -c Release`.

## Datos de prueba
No hay cuentas de usuario. Crear un producto de prueba desde la opción 1 del menú, por ejemplo `Cuaderno`, precio `12.50`, stock `20`.

## Pruebas QA
- Registrar un producto y verificar que aparece en inventario.
- Editar nombre, precio y stock.
- Registrar una venta con stock suficiente y comprobar el descuento.
- Intentar vender más unidades que las disponibles y comprobar que se rechaza.
- Consultar el historial y total vendido.
- Eliminar un producto y verificar que desaparece del inventario sin borrar ventas anteriores.
- Cerrar y volver a abrir para comprobar persistencia JSON.

## Limitaciones conocidas
- Aplicación de consola; no incluye interfaz gráfica ni autenticación.
- Datos locales en archivos JSON; no existe modo multiusuario ni SQL Server.
- El historial de ventas es de consulta; todavía no se editan ni eliminan ventas.
- Productos y ventas se guardan en archivos separados, por lo que debe probarse el comportamiento ante interrupciones de escritura.

## Evidencias
Registrar versión de Windows, resultado de ejecución, pasos realizados, capturas y errores encontrados. No marcar un caso como aprobado si no se ejecutó.