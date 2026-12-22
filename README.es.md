# H3 Studio

[English](./README.md) · [简体中文](./README.zh-Hans.md) · [繁體中文](./README.zh-Hant.md) · [日本語](./README.ja.md) · **Español** · [Português (Brasil)](./README.pt-BR.md) · [Русский](./README.ru.md) · [Tiếng Việt](./README.vi.md)

**Crea vídeos en tu Mac. Escribe un prompt o divide un guion en planos, revísalos, únelos y descárgalos. Tras la instalación puedes generar sin conexión y sin pagar por tokens.**

**[Descargar para Mac · v1.2.0](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.2.0/H3-Studio-1.2.0-macOS-arm64.dmg)** · [SHA-256](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.2.0/H3-Studio-1.2.0-macOS-arm64.dmg.sha256) · [Versión](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.2.0) · [8 vídeos de muestra](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/demo-videos) · [Cambios](./CHANGELOG.md) · [Comentarios](https://github.com/daiwei02-wayne/H3-Studio/issues)

> **v1.2.0** · Instala las LoRA que necesites entre las 8 de Modelos → Modelos de estilo. Texto a vídeo y Guion gráfico usan Original por defecto. Al elegir un estilo se aplican las palabras de activación y la intensidad recomendada, que puedes ajustar. Todas las tomas comparten el estilo y lo conservan al regenerarse.

> Si usas una versión pública hasta la v1.0.6, espera a que termine la cola, sal con ⌘Q y sustituye la aplicación manualmente. Desde la v1.0.7, en el Mac abre Acerca de H3 Studio → Buscar actualizaciones y pulsa Actualizar ahora si hay una nueva versión. La descarga usa primero Gitee y, si falla, GitHub. Al reiniciar se conservan los modelos, los ajustes y los vídeos.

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
shasum -a 256 -c H3-Studio-1.2.0-macOS-arm64.dmg.sha256
```

## Preparando componentes de ejecución

Arrastra la aplicación a «Aplicaciones». Al iniciar por primera vez, selecciona «Priorizar espejo nacional» y haz clic en «Descargar e instalar», unos 387 MB. Si falla la conexión o es muy lenta, se cambiará el origen, se puede reanudar tras pausar. También puedes usar solo el sitio original de GitHub.

Al instalar sin conexión, en el Mac instalado haz clic en «H3 Studio → Exportar componentes sin conexión…». Copia la carpeta exportada a un nuevo Mac y, en la página de inicio, haz clic en «Instalación sin conexión…» para seleccionarla. La aplicación verifica las sumas de comprobación SHA-256 de los cuatro archivos. Los modelos deben prepararse por separado.

## Instalación e importación sin conexión

En «Gestión de modelos» selecciona estándar, completo o personalizado. El modelo estándar es de unos 66,6 GB, se recomienda reservar 120 GB. Para la instalación completa se recomienda reservar 180 GB.

Por defecto, primero se validan los recursos locales y luego se completa con el espejo. TaoMate prioriza la descarga desde ModelScope. Sin conexión, selecciona «Solo sin conexión · Importar directorio existente» y apunta al directorio completo de modelos. El intercambio facial también requiere conservar source.zip y wheels. Conserva los archivos originales.

## Generar el primer video

En la gestión de modelos, haz clic en «Generar video de prueba» o ve a Texto a video y selecciona el ejemplo «Zorro rojo en la nieve». Se recomienda usar primero 768 × 448, 3 s, y hacer clic en enviar para generar. Consulta el progreso en la lista de tareas y haz clic en previsualizar al finalizar.

El prompt puede escribirse en el orden: sujeto, escena, acción, plano, sonido. Por ejemplo: amanecer en un lago, una garza blanca vuela rasando la superficie. La cámara sigue suavemente, con leves cantos de aves y sonido de agua al fondo.

La duración automática es una estimación. La duración fija se convierte a un número de fotogramas permitidos por el modelo a 24 fps, 5 s pueden resultar en 5,17 s. La duración máxima por segmento es de unos 15,08 s. Los comandos importados solo reconocen los parámetros de generación, no ejecutan comandos.

## Guion gráfico

Pega el guion en Guion gráfico y revisa el título, el orden y la duración de hasta 24 planos. Si hay varios, se unen automáticamente al completarse todos. Se guardan los originales numerados.

0–4s｜Niebla matinal   La garza blanca está quieta junto al agua, la niebla se disipa.<br>4–8s｜Despegue   La garza abre las alas, el agua forma ondas.

En la biblioteca alterna entre el vídeo y los planos. Descarga un MP4 o un ZIP de planos. Tras regenerar, revisa la versión y elige «Sustituir y unir». Se guardan las anteriores. Puedes reintentar planos fallidos y unir lotes antiguos manualmente.

![H3 Studio · Guion gráfico](./docs/images/storyboard.en.png)

## Referencia de personajes y cambio de rostro

Utiliza materiales con licencia adecuada y conforme a los términos de uso. Para «Foto a video», puedes añadir de 1 a 9 fotos claras de la misma persona, introduce la acción y la escena, y selecciona 20 o 50 pasos. Para activar la corrección facial, debes instalar el componente de cambio de rostro por separado, se conservan las fotos originales antes de la corrección.

Para «Cambio de rostro», puedes subir un video o seleccionar uno de la Biblioteca. En escenas con varias personas, puedes especificar primero el tiempo de referencia y la posición objetivo. Se recomienda que las fotos cubran tanto la vista frontal como lateral. Si el rostro es pequeño, está oculto o hay giros rápidos, el resultado puede verse afectado.

## Cola y Biblioteca

El área de trabajo ejecuta una tarea a la vez. Puedes filtrar por estado o ver solo tus propias tareas. Tras cancelar, espera a que se actualice el estado y vuelve a enviar. El administrador puede eliminar tareas finalizadas, tras una confirmación, se borran permanentemente los registros y los directorios de salida asociados.

La Biblioteca permite previsualizar, descargar, buscar, renombrar, marcar como favorito, archivar y restaurar. El archivado conserva los archivos. El administrador puede localizar, copiar los archivos o rutas de video en Finder, o abrir el panel de compartición del sistema.

## Compartir en LAN

Haz clic en «Compartir en red local» en la esquina superior derecha del host y selecciona «Activar compartición». Haz clic en «Copiar dirección» y ábrela en el navegador de un móvil u ordenador en la misma red local. Los visitantes pueden enviar tareas de video, ver el progreso compartido y descargar el resultado final. No es necesario instalar software.

Todas las tareas comparten una sola cola y se ejecutan en orden. Cerrar la compartición desconecta inmediatamente a los visitantes, pero las tareas enviadas continúan ejecutándose. Solo los prompts y los resultados en modo local se mantienen privados. La configuración de compartición se conserva hasta el próximo inicio.

Los miembros de la misma subred no necesitan iniciar sesión. Actívalo solo en redes de confianza, no lo expongas a Internet público. Tras cambiar de red, selecciona «Volver a detectar dirección». Si otros dispositivos no pueden conectarse, verifica los permisos de red del host, si los dispositivos están en la misma subred y la configuración de aislamiento de invitados del router.

## Errores y reparación

Si la descarga del modelo se interrumpe, vuelve a «Gestión de modelos» para continuar, la aplicación cambiará automáticamente la fuente. Si la verificación falla, comprueba el espacio, la red y el directorio seleccionado. La instalación de componentes admite la importación offline desde un directorio que contenga python.tar.gz, ffmpeg, ffprobe y draw-things-cli.

Si el modelo no está disponible, verifica el disco externo, la ruta del archivo y el espacio de almacenamiento. Haz clic en «Aplicar y reparar» para restablecer el entorno de ejecución. Si las herramientas locales están dañadas, sustitúyelas con la misma versión de la aplicación. La configuración del sistema permite exportar un JSON de diagnóstico sin prompts, cuentas ni rutas de archivos.

## Migrar, actualizar y desinstalar

Para mover modelos, copia primero el directorio de recursos completo, selecciona la nueva ubicación, verifica y prueba antes de gestionar los archivos antiguos. Cambiar el directorio de obras no mueve las obras anteriores, los registros de tareas se distinguen por directorio y modo de compartición.

Al realizar una copia de seguridad, conserva las obras, los modelos y la biblioteca de recursos del usuario en Application Support/H3 Studio. Al desinstalar la aplicación, conserva estos datos. «Eliminar la configuración de los componentes del equipo» solo borra los componentes de ejecución y el caché de conversión. Antes de una limpieza completa, confirma el contenido del directorio en Finder y realiza una copia de seguridad.

## Licencia de componentes y regiones aplicables

El acuerdo de la comunidad MiniMax H3 excluye regiones como Estados Unidos, la Unión Europea, el Reino Unido y Corea del Sur. Lee el acuerdo completo y la política de uso aceptable antes de usar o proporcionar servicios a otros. Se incluyen las instrucciones de conversión de TaoMate y el NOTICE con el paquete.

Las licencias de FaceFusion y los distintos pesos varían. HyperSwap utiliza ResearchRAIL, algunos pesos de InsightFace están limitados a investigación no comercial. El uso gratuito debe cumplir con las restricciones específicas de cada caso. La versión de prueba pública utiliza firmas temporales y aún no ha sido certificada por Apple.

[MiniMax H3 License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) · [Comentarios](https://github.com/daiwei02-wayne/H3-Studio/issues)
