# H3 Studio

[English](./README.md) · [简体中文](./README.zh-Hans.md) · [繁體中文](./README.zh-Hant.md) · [日本語](./README.ja.md) · **Español** · [Português (Brasil)](./README.pt-BR.md) · [Русский](./README.ru.md) · [Tiếng Việt](./README.vi.md)

**Crea vídeos en tu Mac. Escribe un prompt o divide un guion en planos, revísalos, únelos y descárgalos. Tras la instalación puedes generar sin conexión y sin pagar por tokens.**

**[Descargar para Mac · v2.0.0](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v2.0.0/H3-Studio-2.0.0-macOS-arm64.dmg)** · [SHA-256](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v2.0.0/H3-Studio-2.0.0-macOS-arm64.dmg.sha256) · [Versión](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v2.0.0) · [8 vídeos de muestra](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/demo-videos) · [Cambios](./CHANGELOG.md) · [Comentarios](https://github.com/daiwei02-wayne/H3-Studio/issues)

> **v2.0.0** · Elige un guion, vincula personajes y escenarios y prueba un plano antes de generar el episodio. El Mac controla por separado las funciones para invitados y el aislamiento.

> Si una versión anterior impide actualizar por las tareas en pausa, espera a que terminen las operaciones activas, cierra con ⌘Q y sustituye la app con el nuevo DMG. No hace falta cancelar tareas ni borrar datos.

Apple Silicon · macOS 27+ · MiniMax H3 8-bit S · TaoMate

Probado en un Mac M5 Max con 128 GB de memoria unificada. Reserva 120 GB para la instalación estándar o 180 GB para la completa, más espacio para los vídeos. El DMG no incluye modelos.

> Aplicación gratuita. El código fuente de la aplicación es privado. Descarga el archivo DMG para instalarla.

![H3 Studio · Texto a vídeo](./docs/images/generate.en.png)

**Idioma** — Elige el idioma durante la instalación o pulsa el globo en la esquina superior derecha del espacio de trabajo. En pantallas estrechas solo aparece el icono. La app usa el idioma de macOS por defecto. Cada navegador de la red local recuerda su elección. Al cambiar de idioma se conservan las instrucciones, los apodos y los títulos de los vídeos.

## 8 vídeos de muestra

| MP4 · 24 fps | MP4 · 24 fps |
|:---:|:---:|
| [![Nave espacial](./docs/images/demos/01-starship.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/01-starship.mp4)<br>[Nave espacial](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/01-starship.mp4) · 15.08 s · 1344 × 768 | [![Robots](./docs/images/demos/02-mecha.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/02-mecha.mp4)<br>[Robots](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/02-mecha.mp4) · 15.08 s · 1344 × 768 |
| [![Gimnasio](./docs/images/demos/03-fitness.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/03-fitness.mp4)<br>[Gimnasio](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/03-fitness.mp4) · 20.00 s · 768 × 1344 | [![Barrido](./docs/images/demos/04-dance-pan.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/04-dance-pan.mp4)<br>[Barrido](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/04-dance-pan.mp4) · 5.17 s · 1344 × 768 |
| [![Órbita](./docs/images/demos/05-dance-orbit.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/05-dance-orbit.mp4)<br>[Órbita](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/05-dance-orbit.mp4) · 5.17 s · 1344 × 768 | [![Acercamiento](./docs/images/demos/06-dance-closeup.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/06-dance-closeup.mp4)<br>[Acercamiento](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/06-dance-closeup.mp4) · 5.17 s · 1344 × 768 |
| [![Garza](./docs/images/demos/07-egret.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/07-egret.mp4)<br>[Garza](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/07-egret.mp4) · 5.17 s · 1344 × 768 | [![Zorro](./docs/images/demos/08-red-fox.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/08-red-fox.mp4)<br>[Zorro](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/08-red-fox.mp4) · 5.17 s · 768 × 448 |

## SHA-256

```sh
cd ~/Downloads
shasum -a 256 -c H3-Studio-2.0.0-macOS-arm64.dmg.sha256
```

## Preparando componentes de ejecución

Arrastra la aplicación a «Aplicaciones». Al iniciar por primera vez, selecciona «Priorizar espejo nacional» y haz clic en «Descargar e instalar», unos 387 MB. Si falla la conexión o es muy lenta, se cambiará el origen, se puede reanudar tras pausar. También puedes usar solo el sitio original de GitHub.

Al instalar sin conexión, en el Mac instalado haz clic en «H3 Studio → Exportar componentes sin conexión…». Copia la carpeta exportada a un nuevo Mac y, en la página de inicio, haz clic en «Instalación sin conexión…» para seleccionarla. La aplicación verifica las sumas de comprobación SHA-256 de los cuatro archivos. Los modelos deben prepararse por separado.

## Instalación e importación sin conexión

En «Gestión de modelos» selecciona estándar, completo o personalizado. El modelo estándar es de unos 66,6 GB, se recomienda reservar 120 GB. Para la instalación completa se recomienda reservar 180 GB.

Por defecto, primero se validan los recursos locales y luego se completa con el espejo. TaoMate prioriza la descarga desde ModelScope. Sin conexión, selecciona «Solo sin conexión · Importar directorio existente» y apunta al directorio completo de modelos. El intercambio facial también requiere conservar source.zip y wheels. Conserva los archivos originales.

## Estilos y laboratorio de modelos

Instala las LoRA que necesites entre las 8 de Modelos → Modelos de estilo. Texto a vídeo y Guion gráfico usan Original por defecto. Al elegir un estilo se aplican las palabras de activación y la intensidad recomendada, que puedes ajustar. Todas las tomas comparten el estilo y lo conservan al regenerarse.

El laboratorio está desactivado por defecto. Solo desde la aplicación de escritorio puedes activarlo en Ajustes e instalar cualquiera de los 11 modelos experimentales en Modelos → Estilos. Mientras esté activo, los invitados de la red local también podrán elegir los instalados. Al desactivarlo se bloquean los usos nuevos y se conservan archivos, tareas y vídeos.

En Modelos, despliega Origen y carpetas para cambiar la ubicación. Los estilos tienen su propia fuente de descarga. Sin conexión, guarda los pesos originales en la carpeta de modelos, en loras/batch-01/ para estilos normales o loras/lab/ para experimentales.

## Generar el primer video

En Texto a vídeo, elige «Zorro rojo en la nieve» y genera el vídeo. Se usan 1344 × 768, o 768 × 1344 al indicar 9:16. La selección manual tiene prioridad. Para comprobar la instalación, genera un vídeo de prueba en Modelos.

El prompt puede escribirse en el orden: sujeto, escena, acción, plano, sonido. Por ejemplo: amanecer en un lago, una garza blanca vuela rasando la superficie. La cámara sigue suavemente, con leves cantos de aves y sonido de agua al fondo.

La duración automática es una estimación. La duración fija se convierte a un número de fotogramas permitidos por el modelo a 24 fps, 5 s pueden resultar en 5,17 s. La duración máxima por segmento es de unos 15,08 s.

Borrar elimina solo la descripción. Restablecer la conserva, recupera el modo Detallado de 50 pasos, el estilo original y los demás valores predeterminados, y usa la descripción para estimar la duración y elegir el formato.

## Guiones

En Guiones, crea un guion o importa un archivo TXT o Markdown en UTF-8. Filtra por tipo o busca por título o contenido. El límite es de 100 000 caracteres. Pulsa Guardar guion al terminar.

Los vídeos de texto y retrato admiten 6000 caracteres. Los guiones gráficos y las series admiten textos largos. En series se crea un proyecto nuevo. Solo Guiones puede modificar o borrar originales y las copias son independientes. Los primeros ejemplos de texto a vídeo también ajustan resolución, duración y pasos.

## Series y recursos vinculados

Crea un personaje llamado Ana en Recursos y añade un retrato nítido en solitario. Abre un proyecto de serie y escribe estas tres líneas.

```text
【镜头1】3秒
人物 = @Ana
Ana se gira junto a la ventana.
```

Analiza el guion, revisa los recursos y prueba un plano antes de enviar toda la serie. Exporta el proyecto para llevar el guion, los recursos vinculados y los vídeos a otro Mac.

## Guion gráfico

El guion admite hasta 100 000 caracteres. Cada capítulo puede empezar en cero. Las tomas de más de 15,08 s se dividen automáticamente. Añade, renombra, reordena, divide o une capítulos. Al completarse todas las tomas se genera el video completo y se guardan los originales numerados. Puedes saltar a cada capítulo o descargarlo en la biblioteca.

0–4s｜Niebla matinal   La garza blanca está quieta junto al agua, la niebla se disipa.<br>4–8s｜Despegue   La garza abre las alas, el agua forma ondas.

En la biblioteca alterna entre el vídeo y los planos. Descarga un MP4 o un ZIP de planos. Tras regenerar, revisa la versión y elige «Sustituir y unir». Se guardan las anteriores. Puedes reintentar planos fallidos y unir lotes antiguos manualmente.

![H3 Studio · Guion gráfico](./docs/images/storyboard.en.png)

## Capítulos para guiones largos

Escribe cada título en una línea y, en la siguiente, el tiempo y la acción. Puedes ajustar los límites después de la división. Una toma de 40 segundos se divide en tres clips. Ajusta la acción de cada uno, ya que los cortes pueden notarse.

```text
Chapter 1 – Salida
0–40s | Un tren sigue el río hacia el valle.
Chapter 2 – Llegada
0–5s | Una viajera saluda desde el andén.
```

Ya no hay un límite de 24 tomas ni una duración total fija. Cada envío admite 32 MiB y cuenta las instrucciones comunes una vez por toma. Si lo superas, envía los capítulos por separado. Cada lote produce su propio vídeo.

## Referencia de personajes y cambio de rostro

Usa material autorizado conforme a las licencias. Añade entre 1 y 9 fotos de una misma persona. Se usan 50 pasos para más detalle o 20 para previsualizar. La corrección requiere el componente de intercambio de rostros y guarda una copia aparte.

Sube un vídeo o elígelo en la biblioteca. La zona del rostro es de 512 × 512 y la mejora está desactivada por defecto. Si hay varias personas, elige el fotograma y la posición del rostro. Los rostros pequeños, las obstrucciones y los giros rápidos pueden afectar al resultado.

## Cola y Biblioteca

Se ejecuta una tarea a la vez. En la app, arrastra para ordenar o usa ⋯ para cambiar la prioridad o cancelar. Puedes pausar una tarea, un grupo o toda la cola. Si pausas de inmediato, el clip actual se genera de nuevo al reanudar. Las pausas se conservan al reiniciar. Reanudar todo respeta las pausas individuales.

La Biblioteca permite previsualizar, descargar, buscar, renombrar, marcar como favorito, archivar y restaurar. El archivado conserva los archivos. El administrador puede localizar, copiar los archivos o rutas de video en Finder, o abrir el panel de compartición del sistema.

## Compartir en LAN

En la app, abre Ajustes → Compartir. Configura Aislar usuarios antes de activar Compartir en LAN. Pulsa Copiar dirección. Los navegadores de la misma subred pueden enviar tareas y ver o descargar los vídeos permitidos. Solo la app de escritorio permite administrar el sistema.

Elige las páginas y envíos en Funciones para invitados. Las nuevas páginas normales se activan por defecto. Solo el anfitrión administra el sistema.

> **Aislar usuarios** · Al activar, el anfitrión y cada invitado solo ven sus tareas, vídeos, series, recursos y guiones. Al desactivar, todos pueden verlos. El uso compartido y el aislamiento están desactivados inicialmente. Borrar cookies o cambiar de navegador crea una nueva identidad.

Los miembros de la misma subred no necesitan iniciar sesión. Actívalo solo en redes de confianza, no lo expongas a Internet público. Tras cambiar de red, selecciona «Volver a detectar dirección». Si otros dispositivos no pueden conectarse, verifica los permisos de red del host, si los dispositivos están en la misma subred y la configuración de aislamiento de invitados del router.

## Errores y reparación

Si la descarga del modelo se interrumpe, vuelve a «Gestión de modelos» para continuar, la aplicación cambiará automáticamente la fuente. Si la verificación falla, comprueba el espacio, la red y el directorio seleccionado. La instalación de componentes admite la importación offline desde un directorio que contenga python.tar.gz, ffmpeg, ffprobe y draw-things-cli.

Si el modelo no está disponible, verifica el disco externo, la ruta del archivo y el espacio de almacenamiento. Haz clic en «Aplicar y reparar» para restablecer el entorno de ejecución. Si las herramientas locales están dañadas, sustitúyelas con la misma versión de la aplicación. La configuración del sistema permite exportar un JSON de diagnóstico sin prompts, cuentas ni rutas de archivos.

## Migrar, actualizar y desinstalar

En Ajustes, pulsa Cambiar junto a Directorio de proyectos, guarda y reinicia. El historial depende de la carpeta y se mantiene al cambiar el acceso por LAN. Los archivos originales no se mueven. Para trasladar los modelos, copia la carpeta completa, elige la nueva ubicación y verifícala.

Al realizar una copia de seguridad, conserva las obras, los modelos y la biblioteca de recursos del usuario en Application Support/H3 Studio. Al desinstalar la aplicación, conserva estos datos. «Eliminar la configuración de los componentes del equipo» solo borra los componentes de ejecución y el caché de conversión. Antes de una limpieza completa, confirma el contenido del directorio en Finder y realiza una copia de seguridad.

## Licencia de componentes y regiones aplicables

El acuerdo de la comunidad MiniMax H3 excluye regiones como Estados Unidos, la Unión Europea, el Reino Unido y Corea del Sur. Lee el acuerdo completo y la política de uso aceptable antes de usar o proporcionar servicios a otros. Se incluyen las instrucciones de conversión de TaoMate y el NOTICE con el paquete.

Las licencias de FaceFusion y los distintos pesos varían. HyperSwap utiliza ResearchRAIL, algunos pesos de InsightFace están limitados a investigación no comercial. El uso gratuito debe cumplir con las restricciones específicas de cada caso. Esta versión usa una firma ad hoc y aún no ha sido certificada por Apple.

[MiniMax H3 License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) · [Comentarios](https://github.com/daiwei02-wayne/H3-Studio/issues)
