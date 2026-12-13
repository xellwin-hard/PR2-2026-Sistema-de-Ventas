# Integración del proyecto del compañero

Esta carpeta conserva una copia del proyecto aportado desde [estgermanwilfredocolquemi-code/sistemadeventas](https://github.com/estgermanwilfredocolquemi-code/sistemadeventas), con autorización confirmada por el usuario para reutilizar los archivos del equipo.

## Contenido
- Aplicación de escritorio C# Windows Forms.
- Acceso a SQL Server mediante Microsoft.Data.SqlClient.
- API ASP.NET Core y tienda web.
- Script de creación de base de datos y datos de ejemplo.
- Documentación técnica y recursos gráficos.

## Antes de ejecutar
El proyecto de escritorio apunta a .NET 10 para Windows. Requiere Windows y el SDK de .NET 10 con carga de trabajo de escritorio. La base de datos debe crearse siguiendo database/README.md y database/01_create_database.sql. Configura el servidor SQL local desde la aplicación o mediante la variable NEXCODE_SQLSERVER; nunca publiques contraseñas ni cadenas privadas.

## Estado de integración
Esta copia se añade como proyecto independiente para evitar sobrescribir el proyecto de consola existente. La integración de archivos en GitHub no demuestra que compile ni que la base de datos o la tienda web funcionen en el equipo de entrega. Antes de usarla como versión final, ejecuta compilación, pruebas de escritorio, pruebas SQL y pruebas de API en Windows.

## Revisión de seguridad pendiente
- La API recibe el precio unitario desde el navegador; debe calcular los precios desde el catálogo de SQL Server antes de aceptar pedidos reales.
- La API configura CORS abierto y no implementa autenticación/autorización; no debe exponerse públicamente como está.
- La tienda y la API deben probarse con datos de prueba, validar entradas y revisar manejo de errores.
- Los roles mostrados en la aplicación no constituyen autenticación real.
- LICENSE del repositorio de origen indica que el equipo debe ratificar la licencia. La autorización de reutilización del grupo no sustituye la decisión formal de licencia para distribución pública.

## Procedencia
Se conserva la procedencia del código original en el repositorio de origen y en esta documentación. Los aportes individuales deben registrarse con los commits reales de cada integrante; esta copia no debe presentarse como trabajo escrito originalmente por una sola persona.