# Sistema de Cobranza PWA

Aplicación local para gestionar una cartera de clientes y sus indicadores semanales. La navegación principal contiene Dashboard, Cartera, Herramientas y Configuraciones.

## Ejecutar

La PWA debe abrirse mediante un servidor local, no haciendo doble clic en `index.html`.

### Windows
1. Instala Python 3 si no lo tienes.
2. Ejecuta `iniciar_windows.bat`.
3. Abre `http://localhost:8080`.

### macOS o Linux
```bash
chmod +x iniciar_linux_mac.sh
./iniciar_linux_mac.sh
```
Después abre `http://localhost:8080`.

## Datos
Los datos se guardan localmente en IndexedDB del navegador. Usa siempre el mismo navegador y perfil. Exporta respaldos regularmente.

## Importación
- CSV funciona sin conexión.
- XLSX requiere que la librería SheetJS se haya cargado desde internet al menos una vez. Si no está disponible, usa CSV.
- La importación reconoce `Número de Cliente`, `Referencia`, `Número de crédito` o `DUI` como identificador (en ese orden), y requiere `Nombre` o `Nombre completo`. También reconoce variantes acentuadas de `Tipo de Cartera`, `Producto Cuenta`, saldos, mora, ciudad y última respuesta.
- El aviso de importación distingue clientes nuevos, actualizados y filas omitidas por falta de identificador o nombre.
- Las columnas `ID_Cliente`, `Visitado` y `Semana_Visitado` son administradas por la aplicación y no se sobrescriben al actualizar una referencia existente.
- El resumen de saldo total usa la columna opcional `Saldo_Total`. Si el archivo no la incluye, Cartera indica “Sin dato”.
- Los filtros de ciudad y última respuesta se habilitan cuando esas columnas vienen en el archivo importado.

## Dashboard y configuraciones
- El Dashboard presenta el avance de eficiencia, regresos, pase de 120 y visitas, junto con el siguiente tramo y el saldo que falta.
- Configuraciones permite ajustar metas, tramos de puntos, pagos LIQI, jornada laboral, visitas y el prefijo telefónico de WhatsApp.
- Configuraciones permite crear métricas manuales por separado para Mora 90, 60 y 30, con unidad y meta. En el Dashboard se captura el avance semanal y se calcula el porcentaje alcanzado.
- La configuración del Dashboard permite cambiar nombres, ocultar o mostrar indicadores, moverlos arriba o abajo y elegir tamaño compacto, normal o ancho. Estas preferencias se guardan localmente.
- El tema claro/oscuro y los indicadores visibles se guardan localmente en el dispositivo. Para sincronizar preferencias o un PIN entre dispositivos hará falta un servicio remoto.
- Cuando se publica una versión nueva, la app instalada muestra un aviso para recargarla. El aviso requiere conexión a internet y no borra los datos locales.

## WhatsApp
La acción universal usa `wa.me`; la acción web usa `web.whatsapp.com`. El envío siempre se confirma en WhatsApp. Si hay WhatsApp y WhatsApp Business instalados, el sistema operativo decide o muestra el selector.

## Limitaciones
Esta edición es local y sin servidor: no sincroniza entre dispositivos, no crea usuarios reales ni Row Owners, y limpiar los datos del navegador puede eliminar información. Para uso multiusuario se necesita un backend o servicio de sincronización.
