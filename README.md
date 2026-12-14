# Chef D · Alimentación y Movimiento

Versión independiente creada a partir del diseño conversado, no una modificación del código original (no se dispuso de ese código). No reemplaces tu repositorio original sin respaldo.

## Publicar en GitHub Pages
1. Descomprime el ZIP. Abre https://github.com/new y crea un repositorio, por ejemplo `chef-d-movimiento`.
2. Usa **Add file → Upload files** (o el enlace para subir archivos de un repositorio vacío). Sube los archivos de la carpeta descomprimida, no el ZIP. `index.html` debe estar en la raíz.
3. Haz Commit changes. En Settings → Pages, selecciona Deploy from a branch, `main`, `/ (root)`, y Save.
4. GitHub mostrará la URL publicada. Ábrela en Chrome de Android y usa Instalar aplicación o Añadir a pantalla de inicio. La instalación y uso sin conexión requieren HTTPS y que se haya cargado la aplicación al menos una vez.

Guía oficial: https://docs.github.com/en/pages/quickstart

## Funciones y límites
- Catálogo de alimentos con tres cantidades, registro en dos toques, alimentos personalizados y planificación básica de comidas.
- Registro de ejercicio por intensidad baja/media/alta y actividad; botones rápidos y minutos personalizados hasta 1440 por sesión. Meta semanal editable, inicialmente 150 min, como referencia y no obligación. Los consumos no crean deudas de ejercicio.
- Peso real editable con historial; no se predice el peso usando únicamente ejercicio y alimentos parciales. Estimaciones energéticas opcionales y separadas, desactivadas por defecto. No hay saldo calórico neto.
- Guardado local, exportación/importación JSON de esta versión, eliminación individual y confirmación para borrar. Importar reemplaza el historial. No se garantiza compatibilidad con respaldos de la app original. El cambio de URL, navegador, dispositivo o borrado de datos puede eliminar el acceso al historial; exporta respaldos.
- No incluye recordatorios automáticos después de comer, notificaciones nativas, sincronización en nube ni APK.

Los valores alimentarios incorporados son aproximaciones de porciones típicas discutidas, no una base nutricional validada ni valores exactos. Las cantidades poca/media/mucha son cualitativas. Los valores de actividad se basan en referencias orientativas de los CDC para 70 kg, escaladas por el último peso real y el tiempo; algunas actividades suaves/genéricas son aproximaciones de diseño. No deben usarse para compensar alimentos con ejercicio. Fuente: https://www.cdc.gov/healthy-weight-growth/physical-activity/
