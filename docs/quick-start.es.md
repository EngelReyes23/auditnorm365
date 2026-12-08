# Guía de inicio

AuditNorm 365 permite investigar exportaciones de auditoría de Microsoft 365 desde el navegador. Empieza con la demostración, que carga 190 observaciones de dos archivos sintéticos. No necesitas un inquilino ni una exportación propia.

1. En el Explorador de auditoría, busca `Q3 Budget`. Abre un registro del archivo y consulta Cronología para seguir su cambio de nombre y traslado. Revisa la organización, los identificadores registrados y el origen que respalda cada relación.
2. Busca `Vendor Contracts` para abrir el historial de la carpeta. Compara los eventos de envío a la papelera y restauración, y sus resultados registrados. Revisa el alcance de los registros antes de extraer conclusiones sobre el ciclo de vida.
3. En Perspectivas, abre **Uso compartido y permisos**. Revisa los registros relacionados y las observaciones sin resolver. En el inspector, abre **Registro original** para consultar `AuditData`, la ubicación de origen y la huella SHA-256 del archivo.
4. Selecciona los registros de respaldo en el Explorador. Abre **Informe resumen**, elige **Informe técnico de investigación**, agrega un título y notas breves y revisa su alcance antes de descargarlo. Los informes se pueden guardar en texto, Markdown o HTML imprimible. Las exportaciones de registros también admiten CSV, XLSX y JSON.

En Historial observado, puedes elegir Más antiguo primero o Más reciente primero. La aplicación recuerda tu elección. En Cronología, la tarjeta del evento actual indica **Abierto en el inspector**. Abre el selector de zona horaria desde la barra superior o Configuración para explorar América Latina y el Caribe, buscar un país o ciudad como `Nicaragua` o `Managua`, o elegir un desfase fijo como `UTC-06:00`. Las zonas geográficas aplican las reglas históricas del navegador a cada evento. Los desfases fijos se mantienen todo el año. Cambiar la zona de visualización conserva las marcas de tiempo del origen y los intervalos de los filtros activos.

Para investigar tus propios registros, exporta un CSV de Auditoría de Microsoft Purview y conserva la columna `AuditData`. También puedes importar exportaciones compatibles de `Search-UnifiedAuditLog` y matrices JSON de registros `AuditData` de Purview. Los formatos compatibles excluyen las descargas directas de registros de Microsoft Entra e Intune. Selecciona los archivos o arrástralos a la aplicación y revisa el resumen de importación. [Guía de exportación de Microsoft](https://learn.microsoft.com/es-es/purview/audit-log-export-records)

El análisis se ejecuta en el navegador. Al recargar o borrar la sesión, se conservan las preferencias de interfaz. Guarda antes los resultados que necesites y manéjalos según tu política de datos. Los registros históricos describen la actividad registrada. Para determinar permisos vigentes, recuperabilidad, causalidad, acceso a mensajes específicos o admisibilidad, hace falta evidencia adicional. [Privacidad](privacy.md)

[Quick start in English](quick-start.md)
