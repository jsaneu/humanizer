# Humanizer (español de España)

Una skill para agentes que reescribe textos en español con tono de IA para que parezcan escritos por ti.

Es una adaptación de [blader/humanizer](https://github.com/blader/humanizer), que solo trabaja con textos en inglés. Los patrones, las muletillas y los ejemplos están pensados para el español de España.

![Antes: Nos complace anunciar Deshacer envío. No es solo un margen de 10 segundos — es una forma más inteligente de detectar erratas u olvidos. Envía con confianza. Después: Hemos añadido Deshacer envío. Tienes 10 segundos para recuperar un correo si ves una errata o has olvidado el adjunto.](assets/undo-send.svg)

```bash
npx skills add jsaneu/humanizer
```

[Claude Code](#claude-code) · [Codex](#codex) · [Cursor](#cursor) · [Claude Desktop](#claudeai-y-claude-desktop) · [Más formas de instalarlo](#instalación)

Si no usas la terminal, abre [SKILL.md](SKILL.md), copia las instrucciones en tu chat y pega debajo tu borrador.

## Pruébalo

Con la skill instalada, pega un borrador en tu agente:

```text
Humaniza esto:

Nos complace anunciar Deshacer envío. No es solo un margen de 10 segundos — es
una forma más inteligente de detectar erratas u olvidos. Envía con confianza.
```

## Qué cambia

Humanizer quita la paja y ajusta el tono a quien va a leer.

| Borrador | Reescritura |
|---|---|
| Un cargo duplicado erróneo ha sido reembolsado hoy. El procesamiento puede demorar tres días hábiles. | Perdona, te hemos cobrado dos veces. Hoy te hemos devuelto el cobro de más, aunque puede tardar tres días laborables en aparecer. |
| Agradezco enormemente tu invaluable ayuda al cubrir mi guardia del sábado. Tu flexibilidad marcó una gran diferencia. | Gracias por cubrirme la guardia del sábado. Me vino genial. |
| El acceso sin conexión supone un antes y un después, permitiéndote mantener tu productividad estés donde estés. Tus cambios se sincronizan automáticamente al reconectar. | Ya puedes editar documentos sin conexión. Los cambios se sincronizan cuando vuelves a conectarte. |
| Las referencias absolutas permanecen invariables al copiar fórmulas. | Al copiar una fórmula, una referencia absoluta como `$A$1` sigue apuntando a la celda A1. |
| ¡Excelente pregunta! Estaré encantado de ayudarte. Las métricas del tercer trimestre están cerradas y listas para revisar. ¡No dudes en decirme si quieres que profundice! | Las métricas del tercer trimestre están cerradas y listas para revisar. |

Si un borrador ya funciona, lo deja como está:

> El prototipo me ha gustado, aunque el registro todavía se hace un poco pesado.

Humanizer revisa [26 patrones de escritura](#los-26-patrones). Parten de [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), de Wikipedia, y están adaptados a los tics de la IA en español.

## Español de España

- Usa «vosotros», «móvil» u «ordenador» en lugar del español neutro que suelen dar los modelos.
- Mantiene el tú o el usted del borrador.
- Corrige calcos del inglés como «hacer sentido» o «aplicar a un puesto», las Mayúsculas En Cada Palabra y las rayas a la inglesa.
- Respeta otras variedades. Si el autor escribe en español de México o de Argentina, no lo cambia salvo que se lo pidas.
- Respeta los mensajes informales: corrige las faltas claras, pero no toca un «q», un «tb», un taco ni tu forma de decir las cosas.

## Con tu voz

Tienes que avisar por el móvil a los invitados de una boda de que la ceremonia pasa al interior por la lluvia, y tu borrador parece un aviso del local:

> Lamentamos informarles de que la ceremonia al aire libre se celebrará en el interior debido a las fuertes lluvias. La hora de inicio prevista, las 16:00, se mantiene sin cambios.

Con una muestra de cómo escribes, Humanizer adapta ese mismo mensaje:

| Muestra | Mensaje a los invitados |
|---|---|
| Quedamos a las 3 en vez de a las 2. Misma sala, traeos el portátil. | Hoy llueve mucho, así que pasamos la ceremonia dentro. Sigue siendo a las 4. |
| llego unos 10 min tarde, id cogiendo mesa si llegáis antes | llueve un montón, hacemos la ceremonia dentro, sigue siendo a las 4 |
| ¡Qué bien que hayáis llegado! Avisadme cuando os instaléis y cenamos juntos. | Con la que está cayendo, pasamos la ceremonia dentro. Sigue siendo a las 4, ¡y qué bien que estéis aquí! |

Pega dos o tres párrafos tuyos del mismo género que el borrador:

```text
Humaniza esto con mi voz.

Muestra de escritura:
[pega algo que hayas escrito]

Borrador:
[pega el texto que quieres editar]
```

Humanizer toma de la muestra solo el estilo. Los datos salen de tu borrador.

## Uso

| Qué quieres | Qué pedir |
|---|---|
| Solo la reescritura | `Humaniza esto:` seguido del texto |
| La reescritura y una explicación breve | `Humaniza esto y enséñame los cambios.` |
| Solo comentarios | `Revisa si este texto tiene patrones de IA. No lo reescribas.` |
| Editar un archivo | `Humaniza la prosa de docs/anuncio.md.` |
| Pasar un texto al español de España | `Humaniza esto y adáptalo al español de España.` |

En los clientes que admiten atajos de skills también puedes usar `/humanizer`. Con archivos, Humanizer lee primero el archivo entero, no toca código, datos, metadatos ni destinos de enlaces, e informa de lo que ha revisado.

Humanizer puede añadir datos concretos que no estaban en tu borrador, así que comprueba los detalles nuevos antes de publicar. Si quieres una corrección estricta, pídele que use solo los datos que le has dado.

## Instalación

El nombre de la skill es el mismo que el de la original. Si ya la tienes instalada, desinstálala antes para que no choquen.

### Claude Code

```text
/plugin marketplace add jsaneu/humanizer
/plugin install humanizer@humanizer
```

El plugin requiere Claude Code 2.1.142 o posterior. En versiones anteriores, ejecuta `npx skills add jsaneu/humanizer --global --agent claude-code`.

### Codex

```bash
npx skills add jsaneu/humanizer --global --agent codex
```

También puedes instalarlo desde el marketplace de plugins de Codex en lugar de la skill suelta:

```bash
codex plugin marketplace add jsaneu/humanizer
codex plugin add humanizer@humanizer
```

### Cursor

```bash
npx skills add jsaneu/humanizer --global --agent cursor
```

### GitHub CLI

```bash
gh skill preview jsaneu/humanizer humanizer
gh skill install jsaneu/humanizer humanizer
```

GitHub CLI usa por defecto la última versión publicada. Añade `--scope user` para instalarlo en todos tus proyectos.

### pi

```bash
pi install git:github.com/jsaneu/humanizer
```

Añade `-l` para instalarlo solo en el proyecto actual. Ejecuta `pi update --extensions` para actualizar.

### Claude.ai y Claude Desktop

[Descarga el ZIP](https://github.com/jsaneu/humanizer/archive/refs/heads/main.zip) o elige **Code → Download ZIP**. Súbelo como skill en los ajustes.

### Otros agentes

```bash
npx skills add jsaneu/humanizer --global --agent '*'
```

Esto instala Humanizer en todos los agentes compatibles con Skills CLI, como Gemini CLI, GitHub Copilot y Windsurf. Omite `--global` para instalarlo en el proyecto actual. También puedes copiar [SKILL.md](SKILL.md) en la carpeta de skills de tu agente.

## Cómo funciona

La misma mejora se cuenta de otra forma según dónde se publique:

**Notas de versión**

> Exportar un archivo de 2 GB tarda ahora 11 minutos en lugar de 14.

**Entrada de blog**

> Bajar una exportación de 2 GB de 14 minutos a 11 parece poca cosa, hasta que eres tú quien mira la barra de progreso antes de una llamada con un cliente.

Humanizer lee el borrador entero antes de cambiar nada. Conserva los detalles que suenan al autor y reescribe los pasajes genéricos o rígidos. Antes de devolver el texto, lo compara con el original para que citas, cifras y conclusiones sigan intactas.

## Los 26 patrones

Van de más a menos claros. Una palabra o un signo sueltos rara vez prueban algo, así que los patrones débiles solo se aplican cuando hay otras señales cerca. Las reglas completas y sus excepciones están en [SKILL.md](SKILL.md).

### A. Escenificar en vez de decir

| # | Patrón | Antes | Después |
|---|---|---|---|
| 1 | **No es X, es Y** | No es solo una herramienta de compilación más rápida. Es una mejora del flujo de trabajo que ahorra horas cada semana. | La nueva herramienta de compilación es más rápida y ahorra horas cada semana. |
| 2 | **Remates de una línea y fragmentos dramáticos** | Hemos reducido a la mitad el arranque en frío. Sin trucos. Sin parches. Esa es la verdadera victoria. | Hemos reducido a la mitad el arranque en frío sin recurrir a parches. |
| 3 | **Frases que suenan profundas** | La confianza es la moneda de cambio del teletrabajo. En esencia, se trata de cumplir los compromisos entre husos horarios. | Los equipos en remoto dependen de que cada uno cumpla lo que promete, aunque trabajen en husos horarios distintos. |
| 4 | **Preámbulos antes de ir al grano** | Esto es lo que necesitas saber. La migración tiene que acabar antes del viernes. | La migración tiene que acabar antes del viernes. |
| 5 | **Discutir con nadie** | No digo que debamos saltarnos las pruebas, pero hay que publicar el arreglo hoy. | Hay que publicar el arreglo hoy. |

### B. Ritmo de plantilla

| # | Patrón | Antes | Después |
|---|---|---|---|
| 6 | **Tríos forzados** | El taller ofrece conexión, colaboración y comentarios sobre los borradores. | En el taller leéis los borradores de los demás y los comentáis. |
| 7 | **Frases que empiezan igual** | Nosotros revisamos los registros. Nosotros revisamos la configuración. Nosotros reiniciamos el proceso. | Revisamos los registros y la configuración, y reiniciamos el proceso. |
| 8 | **La raya como conector universal** | El despliegue — ya retrasado dos veces — empieza el lunes — siempre que Calidad dé el visto bueno. | El despliegue, que ya se ha retrasado dos veces, empieza el lunes si Calidad da el visto bueno. |
| 9 | **Atenuantes acumulados** | Podría potencialmente llegar a costar más si superamos los 50 usuarios. | Si superamos los 50 usuarios, podría costar más. |
| 10 | **Calcos del inglés** | Hace sentido aplicar a la beca en base a tus notas. | Con tus notas, tiene sentido pedir la beca. |
| 11 | **Pasiva y sujetos ausentes** | Su solicitud fue rechazada por la comisión. Una nueva solicitud podrá ser presentada en mayo. | La comisión ha rechazado su solicitud. Puede presentar otra en mayo. |

### C. Inflar y tomar prestada autoridad

| # | Patrón | Antes | Después |
|---|---|---|---|
| 12 | **Palabras y muletillas de IA** | Cabe destacar que, en el panorama actual, contamos con un amplio abanico de planes desde 9 € por usuario. | Hay planes desde 9 € por usuario. |
| 13 | **Importancia inflada** | La apertura de nuestra oficina en Sevilla marca un antes y un después para nuestros clientes andaluces. | Hemos abierto una oficina en Sevilla para nuestros clientes andaluces. |
| 14 | **Relaciones vagas** | Estuvo vinculado a Acme, empresa que cofundó en 2021. | Cofundó Acme en 2021. |
| 15 | **Gerundios de relleno** | Los ingresos crecieron un 18 % en el tercer trimestre, poniendo de manifiesto una sólida ejecución y reflejando una demanda creciente. | Los ingresos crecieron un 18 % en el tercer trimestre. |
| 16 | **Lenguaje publicitario** | Ubicado en pleno corazón de la ciudad, nuestro hotel boutique ofrece impresionantes vistas y una experiencia inigualable. | El hotel está en el centro y tiene vistas a la ciudad. |
| 17 | **Autoridad prestada** | Los expertos coinciden en que los formularios largos perjudican la conversión. En nuestra prueba, 7 de cada 10 usuarios abandonaron en el tercer paso. | En nuestra prueba, 7 de cada 10 usuarios abandonaron el formulario en el tercer paso. |
| 18 | **Rodeos para no usar un verbo sencillo** | La CLI se erige como la interfaz principal y realiza una validación de los datos. | La CLI es la interfaz principal y valida los datos. |

### D. Formato de plantilla

| # | Patrón | Antes | Después |
|---|---|---|---|
| 19 | **Negrita decorativa** | Tu **enlace** caduca en **24 horas** y el **anfitrión** puede enviarte otro. | Tu enlace caduca en 24 horas y el anfitrión puede enviarte otro. |
| 20 | **Encabezados decorativos** | 🚀 Nuestro Emocionante Calendario De Lanzamiento Del Editor | Calendario de lanzamiento del editor |
| 21 | **Comillas a la inglesa** | Pulsa “Guardar,” y luego "Cerrar." | Pulsa «Guardar» y luego «Cerrar». |

### E. Restos del chat y del borrador

| # | Patrón | Antes | Después |
|---|---|---|---|
| 22 | **Restos del chatbot** | ¡Excelente pregunta! La tienda abre el viernes. Espero que esto te sirva. | La tienda abre el viernes. |
| 23 | **Avisos sobre lo que no se sabe y conjeturas** | Se sabe poco de sus inicios, lo que sugiere que prefiere mantener un perfil bajo. | Las fuentes públicas no hablan de sus inicios. |
| 24 | **El encabezado repetido en la primera frase** | **Disponibilidad** · La disponibilidad es crucial. Garantizamos un 99,9 % por cada mes de 30 días. | **Disponibilidad** · Garantizamos un 99,9 % por cada mes de 30 días (unos 43 minutos de caída como máximo). |
| 25 | **Escribir sobre el documento en vez del tema** | La siguiente tabla compara las tarifas por temporada. Los billetes de julio cuestan el doble que los de mayo. | Los billetes de julio cuestan el doble que los de mayo. |

### F. Escribir para otro lector

| # | Patrón | Antes | Después |
|---|---|---|---|
| 26 | **Explicar lo que el lector ya sabe** | Como bien sabes, antes de publicar necesitamos que el 99 % de las peticiones baje de 400 ms. De 41.228 peticiones, el 99,4 % tardó menos de 400 ms, así que podemos publicar hoy. | Podemos publicar hoy: el 99,4 % de 41.228 peticiones tardó menos de 400 ms. |

## Ejemplo completo

<details>
<summary>Un correo sobre un pedido retrasado</summary>

**Antes**

> Entendemos lo importante que es para usted recibir su pedido a tiempo y lamentamos sinceramente cualquier inconveniente que esto haya podido ocasionarle. Debido a un retraso inesperado en nuestro almacén, su pedido, cuya entrega estaba prevista inicialmente para el viernes, llegará el lunes.
>
> Su satisfacción es nuestra máxima prioridad. Si la nueva fecha de entrega ya no se ajusta a sus necesidades, no dude en ponerse en contacto con nosotros respondiendo a este correo antes de las 12:00 de mañana para solicitar el reembolso íntegro.

**Después**

> Sentimos el retraso de su pedido. Se ha quedado retenido en nuestro almacén y llegará el lunes en lugar del viernes.
>
> Si el lunes le viene tarde, responda a este correo antes de las 12:00 de mañana y le devolveremos el importe íntegro.

</details>

## Límites

Humanizer edita prosa en español para lectores humanos. No está hecho para burlar detectores de IA.

La [comparación a ciegas](https://github.com/blader/humanizer/issues/229) del proyecto original se hizo con otra versión de la skill. Esta adaptación todavía no tiene una evaluación propia. Puedes probarla con las [comprobaciones de edición](tests/edits.md).

## Fuentes

- [blader/humanizer](https://github.com/blader/humanizer), el proyecto original.
- [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), de Wikipedia, que mantiene el [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup).
- [El Attar et al.](https://arxiv.org/abs/2606.04177) estudiaron qué señales varían según el modelo y el tema.
- [Rallapalli et al.](https://aclanthology.org/2026.findings-emnlp.1375/) compararon el estilo en ocho géneros y once modelos.

## Historial de versiones

[Registro de cambios](CHANGELOG.md)

## Licencia

[MIT](LICENSE)
