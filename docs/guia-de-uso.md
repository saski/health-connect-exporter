# Guía de uso del historial de salud

## Qué resuelve este proyecto

El objetivo es que puedas hablar en el proyecto ChatGPT **health** sobre tu
estado reciente sin recopilar capturas ni copiar datos cada día. La conversación
debe saber qué datos tiene, de qué fecha son y qué partes faltan.

No es una herramienta de diagnóstico ni sustituye a un profesional sanitario.

## Estado actual

La carpeta conectada de Google Drive se llama **Health context**. La app Android
escribe a través del proveedor de documentos de Android en la carpeta que
elijas. Las comprobaciones anteriores de exportación manual, automática y
lectura en ChatGPT Health usaron archivos por día. La validación del historial
consolidado se registra en [OpenSpec](openspec/changes/consolidate-health-context-history/).

## Formato para conversar

Abre `health-context-history.md` en la carpeta **Health context**. Es una tabla
Markdown con una fila por fecha local, de la más reciente a la más antigua.
Volver a exportar una fecha actualiza su fila. Si la fecha ya tiene una fila
final, una exportación provisional no la sustituye.

La fila resume actividad, entrenamientos, sueño, cuerpo, nutrición e indicadores
cuando hay datos. También incluye la conclusión, interpretación y recomendación
del coach cuando está disponible. Cada lectura de presión arterial muestra la
sistólica y la diastólica juntas, en mmHg, con la hora cuando consta. Si hay
varias lecturas en un día, se muestran por separado dentro de la misma fila.

Durante la migración, mantén la sincronización pausada. Los archivos anteriores
por fecha y la copia «latest» se conservan de forma recuperable. Comprueba en
Drive que el historial incluye las fechas esperadas y que los originales siguen
siendo recuperables.

## Rutina diaria recomendada

Después de instalar y activar la sincronización automática una vez:

1. Android intentará exportar **ayer** cada mañana, aproximadamente a las
   09:00; la hora exacta puede retrasarse por batería o planificación del sistema.
2. Comprueba la app solo si la fila de ayer no aparece dentro del plazo
   diario esperado.
3. En el proyecto ChatGPT **health**, pide el resumen de la fila de ayer y sus
   huecos. Solo trata como conclusión los dominios disponibles o parciales.

Los botones de actualización y exportación manual quedan como recuperación.
Puedes exportar **Hoy** para una consulta puntual. Su fila será provisional
hasta que se exporte el día completo.

## Dónde consumir la información

Abre el proyecto ChatGPT **health** y empieza un chat nuevo. Formula la pregunta
directamente; no necesitas adjuntar el archivo si la fuente aparece conectada.

Ejemplos útiles:

```text
Usa health-context-history.md. Resume la fecha final más reciente e indica
primero qué datos faltan o están retrasados.
```

```text
Usa health-context-history.md. ¿Qué cambió en sueño y actividad en las últimas
siete fechas? Distingue los datos observados de cualquier interpretación.
```

```text
Usa health-context-history.md. ¿Qué sabemos de la nutrición en la fecha final más
reciente? Indica los nutrientes sin datos.
```

## Cómo interpretar una fila

- **Provisional** indica que la exportación se hizo antes de terminar el día.
- **Final** indica que la exportación cubre un día terminado. Puede seguir
  habiendo mediciones ausentes.
- **Sin registro** significa que no hay una medición utilizable para esa fecha.
  Su valor es desconocido.
- **Falta de permiso** significa que la app no pudo consultar ese tipo de
  medición en Health Connect.

## Si no aparece el resumen esperado

1. Comprueba que estás dentro del proyecto **health**, no en un chat general.
2. Pide la fecha exacta dentro de `health-context-history.md`.
3. Comprueba si la fila aparece en Drive. Una escritura local puede tardar
   en llegar a Drive y en estar disponible para ChatGPT.
4. Si pasado el límite diario acordado sigue sin aparecer, comunica la fecha y
   la hora. No hace falta compartir valores de salud.

## Privacidad

No subas exportaciones, capturas, credenciales ni valores médicos a este
repositorio. La app escribe el resumen únicamente en la carpeta que eliges con
el selector Android; el repositorio no guarda los datos reales.

## Fuentes confirmadas hasta ahora

Sin guardar valores personales, la comprobación en el teléfono confirmó estas
fuentes visibles:

- actividad: Fit, Nothing X, Nothing Phone 3a Pro y Zepp;
- sueño e indicadores: Nothing X;
- cuerpo y nutrición: Zepp.

La actividad se resume mediante los agregados diarios de Health Connect para
gestionar fuentes que se solapan. De cada sesión de entrenamiento se leen el
tipo, el intervalo, la duración, la fuente y las métricas asociadas disponibles.
La app excluye las rutas de ejercicio.

La versión de cobertura amplia agrupa los datos así:

- actividad: pasos, calorías, distancia, desnivel, pisos y cadencia;
- entrenamientos: todas las sesiones del día, incluidas elíptica, carrera,
  fuerza, ciclismo y otras actividades que escriba la fuente;
- sueño: todas las sesiones y su duración;
- cuerpo: peso y composición corporal disponible;
- nutrición: cada alimento distinto, nutrientes presentes e hidratación;
- indicadores: pulso, pulso en reposo, HRV, SpO2, respiración, VO2 max, presión
  arterial y otras mediciones disponibles.

Después de instalar esta ampliación hay que abrir la app una vez y conceder los
nuevos permisos de lectura. No se solicita ubicación, GPS ni rutas de ejercicio.

## Cobertura de los datos

El peso aparece en los días de medición y la nutrición depende de lo que
registres en Zepp. El sueño y el pulso en reposo dependen del reloj y de su
sincronización. Una fila puede ser **parcial** si faltan datos en alguno de
esos bloques. Las conclusiones de ese día se apoyan en los datos disponibles.
