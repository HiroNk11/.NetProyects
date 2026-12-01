# Proyectos de prueba en C# y .NET

[English](README.en.md) · [Español](README.md)

Coleccion de proyectos de prueba en C#, .NET Framework y ASP.NET Core para explorar soluciones de consola, escritorio, web, APIs y persistencia de datos. Cada proyecto tiene un alcance concreto y puede evolucionar de forma independiente.

## Proyectos destacados

[Mesa de ayuda web](Web/01-MesaAyuda/README.md): aplicacion con usuarios y roles, seguimiento de tickets, comentarios, historial y control de concurrencia. Implementada con ASP.NET Core MVC sobre .NET 10, Identity, EF Core y SQLite, con pruebas unitarias y de integracion HTTP.

[API de reservas de espacios](WebApi/05-ReservasEspacios/README.md): servicio con autenticacion privada, reservas sin superposiciones, reintentos idempotentes y cancelaciones. Implementado con ASP.NET Core 10 y SQLite, con contrato OpenAPI y pruebas HTTP de concurrencia.

<details>
<summary>Ver índice completo de carpetas</summary>

## Estructura

```text
Web/
  01-MesaAyuda/
Consola/
  01-CalculadoraBasica/
  02-ConversorTemperatura/
  03-AdivinarNumero/
  04-GestorTareas/
  05-SistemaAlumnos/
  06-AgendaContactos/
  07-AgendaContactosCsv/
  08-GestorProductos/
  09-CajeroAutomatico/
  10-SistemaBiblioteca/
  11-RegistroVentas/
  12-ReservasHotel/
  13-ControlGastos/
  14-SistemaTurnos/
  15-SistemaFacturacion/
  16-BancoMultiplesCuentas/
  17-ReportesVentasLinq/
WindowsForms/
  01-CalculadoraVisual/
  02-GestorTareasWinForms/
  03-AgendaContactosWinFormsMvc/
  04-GestorProductosWinFormsSolid/
  05-SistemaVentasWinFormsMvc/
  06-ProductosWinFormsEfReady/
SOLID/
  01-NotificadorPedidos/
  02-GeneradorReportes/
  03-ProcesadorPagosSolid/
Arquitectura/
  01-InventarioCleanArchitecture/
  02-ReservasSalasCleanArchitecture/
  03-TicketsSoporteCleanArchitecture/
PatronesDiseno/
  01-Strategy-Descuentos/
  02-Factory-MetodosPago/
  03-Repository-Productos/
  04-Observer-AlertasStock/
  05-Adapter-Exportacion/
  06-Command-Operaciones/
  07-Decorator-Notificaciones/
  08-Mediator-Chat/
  09-ChainOfResponsibility-Aprobaciones/
SqlServer/
  01-AgendaContactosSqlServer/
  02-PedidosSqlServer/
MVC/
  01-GestorTareasMvc/
Datos/
  01-DashboardVentasPowerBI/
EntityFramework/
  01-GuiaProductosEf6/
WebApi/
  01-ProductosApiMvcEf6/
  02-PedidosApiMvcEf6/
  03-TurnosApiMvcEf6/
  04-BibliotecaApiMvcEf6/
  05-ReservasEspacios/
Herramientas/
  01-LoggerArchivos/
  02-ConfiguracionAppConfig/
  03-SerializacionJsonXml/
Pruebas/
  01-PruebasUnitariasBasicas/
scripts/
  build-all.ps1
.github/workflows/
  dotnet-framework-build.yml
```

</details>

## Alcance tecnico

Los proyectos incluyen gestion de datos, validaciones y reglas de negocio con distintas interfaces y estrategias de persistencia:

- Aplicaciones de consola y Windows Forms.
- Servicios, repositorios, MVC, SOLID y arquitectura por capas.
- Archivos, LINQ, SQL Server y Entity Framework.
- APIs REST, analisis con Power BI y herramientas de desarrollo.
- Pruebas automatizadas y compilacion con GitHub Actions.

Las funcionalidades actuales se describen en cada README. Las secciones de evolucion documentan propuestas pendientes y no implican que ya esten implementadas. Algunos proyectos usan datos de prueba o almacenamiento en memoria; la guia de Entity Framework describe una integracion pendiente.

## Proyectos de consola

1. Calculadora basica
2. Conversor de temperatura
3. Juego de adivinar numero
4. Gestor de tareas
5. Sistema de alumnos
6. Agenda de contactos
7. Agenda de contactos con CSV
8. Gestor de productos
9. Cajero automatico
10. Sistema de biblioteca
11. Registro de ventas
12. Sistema de reservas de hotel
13. Control de gastos personales
14. Sistema de turnos
15. Sistema de facturacion
16. Banco con multiples cuentas
17. Reportes de ventas con LINQ

## Aplicaciones Windows Forms

1. Calculadora visual
2. Gestor de tareas Windows Forms
3. Agenda de contactos Windows Forms con MVC
4. Gestor de productos Windows Forms con SOLID
5. Sistema de ventas Windows Forms con MVC
6. Productos Windows Forms preparado para Entity Framework

## Entity Framework

1. Guia para migrar productos a EF6

## Web API

1. Productos API con MVC y Entity Framework 6
2. Pedidos API con relaciones, MVC y Entity Framework 6
3. Turnos API con disponibilidad, MVC y Entity Framework 6
4. Biblioteca API con prestamos, MVC y Entity Framework 6
5. Reservas de espacios con ASP.NET Core 10, idempotencia y control de disponibilidad

## Principios SOLID

1. Notificador de pedidos
2. Generador de reportes
3. Procesador de pagos SOLID

## Arquitectura

1. Inventario con Clean Architecture
2. Reservas de salas con Clean Architecture
3. Tickets de soporte con Clean Architecture

## Patrones de diseno

1. Strategy - Descuentos
2. Factory - Metodos de pago
3. Repository - Productos
4. Observer - Alertas de stock
5. Adapter - Exportacion de reportes
6. Command - Operaciones bancarias
7. Decorator - Notificaciones
8. Mediator - Chat interno
9. Chain of Responsibility - Aprobaciones de gastos

## SQL Server

1. Agenda de contactos con SQL Server
2. Base de pedidos con tablas, procedimientos almacenados y triggers

## MVC

1. Gestor de tareas MVC

## Datos y Power BI

1. Dashboard de ventas para Power BI

## Herramientas

1. Logger de consola y archivos
2. Configuracion con App.config
3. Serializacion JSON y XML
4. Workflow de build con GitHub Actions

## Pruebas

1. Pruebas unitarias basicas sin paquetes externos

## Scripts

1. `scripts/build-all.ps1` compila todos los proyectos SDK-style del repositorio; requiere Windows y el SDK .NET 10 para incluir la mesa de ayuda.
2. `scripts/build-all.ps1 -FrameworkOnly` compila solo los proyectos de .NET Framework.
3. El workflow `mesa-ayuda.yml` compila, ejecuta las pruebas y verifica la publicacion de la aplicacion web en Linux.
4. El workflow `reservas-espacios.yml` verifica la API moderna, incluidas sus pruebas HTTP y de concurrencia.

## Evolucion del repositorio

Lineas abiertas para ampliar los proyectos existentes y desarrollar nuevas variantes:

- Patrones de diseno como Facade, Proxy y Template Method
- Aplicaciones Windows Forms conectadas a SQL Server
- Aplicaciones web con ASP.NET MVC
- Dashboards con metricas comerciales y modelos estrella

## Como ejecutar

Abrir el proyecto correspondiente en Visual Studio y ejecutar con `Ctrl + F5`.

Para la mesa de ayuda, seguir la [guia de ejecucion con .NET CLI](Web/01-MesaAyuda/README.md#ejecutar-localmente). No requiere Visual Studio ni SQL Server.

Para la API de reservas, seguir la [guia de ejecucion y recorrido HTTP](WebApi/05-ReservasEspacios/README.md#ejecutar). La credencial se configura en privado y no se incluye en el repositorio.
