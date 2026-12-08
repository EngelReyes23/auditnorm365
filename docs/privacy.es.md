# Privacidad de AuditNorm 365

AuditNorm 365 lee los archivos y calcula sus huellas SHA-256 en un Web Worker dedicado del navegador. Los datos de auditoría, los nombres de archivos importados y los resultados de la investigación permanecen en la memoria de la pestaña. La aplicación guarda únicamente las preferencias de interfaz en el almacenamiento del navegador.

Cloudflare procesa las solicitudes habituales del sitio y los metadatos de conexión, como la dirección IP, el agente de usuario y la URL solicitada. Su pasarela comprueba HTTPS y entrega los archivos estáticos. Los archivos de auditoría y los resultados de la investigación no se envían a la pasarela.

A partir de la versión 0.7.2, la pasarela puede contar solicitudes de navegación elegibles para conocer el uso del sitio público. La recopilación en producción está activa. Las revalidaciones de documentos verificadas pueden incluirse en el recuento. Cloudflare Workers Analytics Engine conserva la hora, categorías fijas de página, procedencia y automatización, la versión del esquema y un recuento de uno por evento conservado. Cloudflare documenta una retención de tres meses. El conjunto de datos excluye la evidencia, las URL, los parámetros, los referentes, los agentes de usuario en bruto, las direcciones IP, las cookies y los identificadores. El navegador no hace solicitudes de analítica ni almacena datos de analítica.

El recuento abarca las solicitudes elegibles que llegan a la pasarela. Las aperturas servidas por completo desde la caché del navegador, el uso sin conexión y la navegación interna de la aplicación quedan fuera. Los recuentos no determinan cuántas personas visitaron el sitio o completaron una investigación.

Al limpiar la sesión, se detiene el Web Worker y se retiran los datos de la interfaz. Las descargas y el portapapeles tienen su propio ciclo de vida. Trata como sensibles la evidencia y los informes que guardes. [English](privacy.md)
