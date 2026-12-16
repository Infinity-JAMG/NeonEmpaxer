# Neon Empaxer

**Generador de portables NSIS** — Infinity JAMG©

Neon Empaxer convierte cualquier programa en un portable de un solo exe:
extrae, corre, y al cerrar deja la máquina como la encontró.

## Descarga

**[NeonEmpaxer.exe v2.3.14](https://github.com/Infinity-JAMG/NeonEmpaxer/releases/download/v2.3.14/NeonEmpaxer.exe)**
(2.160.640 bytes)

- SHA-256: `0f8a3b68b20e95133a468641e3de6227a5f0bdc9b64248b47102e07d640ebb50`
- Requisito: Windows de 64 bits. Sin instalador y sin dependencias:
  el compilador NSIS va incrustado en el propio exe.

> **Aviso de Windows:** el exe no está firmado, así que SmartScreen puede
> mostrar "Windows protegió tu PC / editor desconocido". Es normal con
> cualquier programa sin firma: dale a **Más información** →
> **Ejecutar de todas formas**. Puedes comprobar el SHA-256 de arriba
> para verificar que el archivo es el bueno.

## Qué hace

- Tres modos: **SFX portable** (extrae a una carpeta temporal, corre y
  limpia al cerrar), **Launcher** y **Setup** (instalador con asistente).
- Arrastrar y soltar: suelta un exe o una carpeta y arma el proyecto;
  el icono del portable se extrae solo del programa.
- Archivos por destino (`$TEMP`, `$APPDATA`, `$PROGRAMDATA`…), con
  atributos, "dejar al finalizar" y extracción que no pisa lo ya instalado.
- Registro (.reg) con respaldo y restauración al cerrar, modo permanente
  o eliminar al cerrar, y abreviado de rutas (`C:\Program Files\` →
  `$PROGRAMFILES`).
- DLL/OCX registradas solo mientras corre, drivers temporales con
  pnputil, reglas de firewall y entradas de hosts que se deshacen al cerrar.
- Menú de inicio para portables con varios exes, con icono por botón,
  scripts y comandos, administrador bajo demanda y bandeja del sistema.
- Abrir con archivo: arrastra un archivo sobre el portable cerrado y se
  abre con el programa, igual que Sublime Text.
- Editor de código NSIS en vivo, con edición manual, números de línea y
  el error de compilación marcado en su línea.
- Interfaz en español e inglés, un solo exe ligero sin DLL.

## Licencia

Neon Empaxer © Infinity JAMG. El compilador NSIS y las librerías que
lleva incrustadas (NSIS, Dear ImGui, miniz, nsProcess) son de licencia
libre y pertenecen a sus autores.
