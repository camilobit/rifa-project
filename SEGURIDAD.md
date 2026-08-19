# 🛡️ Seguridad y Prevención de Pérdida de Datos

## ⚠️ Qué pasó

Una inicialización defectuosa hizo que, ante un error transitorio de
lectura, la app interpretara "no pude leer los datos" como "la rifa nunca
se creó", y sobrescribiera todo con 100 números en blanco — borrando ventas
reales. Ya se corrigió el código y se agregaron **varias capas de
protección independientes**, para que aunque una falle, las demás sigan
cubriendo.

## 🔒 Las 4 capas de protección agregadas

### 1. Lógica de inicialización más estricta (`storageService.js`)
Ahora la app solo crea una rifa "en blanco" si el documento **genuinamente
nunca existió**. Cualquier error de lectura, o datos con un formato
inesperado, se manejan sin borrar nada — como mucho se "repara" preservando
cada número que ya tenga comprador o esté vendido.

### 2. Guardia anti-borrado masivo en el código
Antes de guardar cualquier cambio, la app verifica que la cantidad de
números vendidos no baje en más de 1 de una sola vez. Ninguna acción normal
de la app (aprobar, rechazar, editar, liberar) cambia más de un número por
operación — así que una caída mayor es una señal inequívoca de un problema,
y la escritura se bloquea automáticamente.

### 3. Reglas de seguridad en Firestore — **PASO QUE DEBES HACER TÚ**
Esta es la protección más fuerte: vive **dentro** de la base de datos, así
que funciona incluso si en el futuro hay un bug en el código de la app (o
si alguien intentara escribir directamente en Firestore sin pasar por tu
app).

**Cómo aplicarla (5 minutos, hazlo ahora):**
1. Ve a https://console.firebase.google.com → tu proyecto `rifa-app`
2. Menú izquierdo → **Firestore Database → pestaña "Reglas"**
3. Verás el editor con las reglas actuales (probablemente
   `allow read, write: if true;` — la que activaste en "modo de prueba")
4. **Selecciona todo (Ctrl+A) y bórralo**
5. Abre el archivo `firestore.rules` (incluido en este proyecto) y copia
   **todo** su contenido
6. Pégalo en el editor de reglas de Firebase
7. Clic en **"Publicar"**

Con esto, Firestore va a **rechazar automáticamente** cualquier escritura
que intente:
- Reducir la cantidad de números vendidos en más de 1 de una vez
- Guardar un array con una cantidad de números distinta a 100
- Borrar el documento completo de la rifa

### 4. Historial de auditoría + backups manuales
- Cada cambio guardado ahora también archiva una copia en la colección
  `rifa_history` de Firestore (solo se agrega, nunca se edita ni se
  borra) — puedes revisarla manualmente desde la consola de Firebase si
  algún día necesitas reconstruir algo.
- En tu panel admin ahora hay dos botones nuevos:
  - **📥 Descargar Backup**: descarga un archivo `.json` con el estado
    completo de la rifa en ese momento. Úsalo cada cierto tiempo, por
    ejemplo después de aprobar varias ventas seguidas.
  - **📤 Restaurar desde Backup**: sube un archivo `.json` previamente
    descargado para restaurar los datos (pide confirmación antes de
    sobrescribir, porque reemplaza todo lo actual).

## ✅ Checklist — hazlo en este orden

- [ ] 1. Reemplaza `src/services/storageService.js` con el nuevo
- [ ] 2. Reemplaza `src/hooks/useRifa.js` con el nuevo
- [ ] 3. Reemplaza `src/App.jsx` con el nuevo
- [ ] 4. Sube/copia `firestore.rules` a la raíz del proyecto (queda ahí
      como referencia, pero el paso que realmente importa es el #5)
- [ ] 5. **Ve a Firebase Console → Firestore → Reglas → pega el contenido
      de `firestore.rules` → Publica** (el paso más importante de todos)
- [ ] 6. Haz `git add . && git commit && git push` para desplegar
- [ ] 7. Una vez desplegado, entra al admin y prueba el botón
      **"📥 Descargar Backup"** — guarda ese archivo en un lugar seguro
      (tu correo, Google Drive, donde sea) como tu primer respaldo real
- [ ] 8. Repite la descarga de backup cada cierto tiempo mientras dure
      la rifa

## 🔮 Mejora futura opcional (no urgente)

Actualmente el panel admin se protege solo con una contraseña simple
(sin autenticación real de Firebase). Es razonable para una rifa personal
de este tamaño, pero si en el futuro quieres una capa extra de seguridad,
el siguiente paso natural sería agregar **Firebase Authentication**, y
ajustar las reglas de Firestore para exigir que quien escriba esté
autenticado como admin (no solo que conozca la contraseña de la app). Avísame
si en algún momento quieres que lo implementemos.
