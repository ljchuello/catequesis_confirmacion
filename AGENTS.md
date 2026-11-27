# AGENTS.md

Guía de trabajo para cualquier agente de IA que escriba en este repositorio.

---

## 1. Qué es este proyecto

Material de **catequesis de Confirmación** para jóvenes de la Iglesia católica. El tema del curso es **la Biblia**.

Cada archivo es **una clase**. No hay unidades, no hay capítulos agrupados: una clase, un archivo.

Este repositorio **es solo texto**. No es una aplicación, no es un sitio web, no es código.

---

## 2. Regla de oro: solo texto

**Permitido:** Markdown (`.md`).

**Prohibido:**

- Código de cualquier tipo: HTML, CSS, JavaScript, Python, scripts de shell.
- Dependencias, `package.json`, `requirements.txt`, entornos virtuales.
- Imágenes, diagramas, archivos binarios.
- LaTeX o fórmulas.
- Enlaces a servicios externos que puedan caerse.

Si algo se puede explicar con texto, se explica con texto. Punto.

---

## 3. Quién va a leer esto

**El catequizando, no el catequista.**

Los jóvenes van a entrar directamente a este repositorio y van a leer los archivos tal como están. Por eso:

- Cada clase se escribe **para** el joven, no **sobre** el joven.
- Se dice "la Biblia es la Palabra de Dios", nunca "explicar a los jóvenes que la Biblia es la Palabra de Dios".
- Cada archivo debe entenderse solo, sin nadie al lado que lo explique.
- Nada de notas internas, borradores, comentarios para el catequista ni "TODO: revisar" visibles en el texto.

---

## 4. Cómo se escribe: simple de verdad

Esto no es un manual de teología para adultos. Es una conversación con un joven de 15 años.

**Reglas concretas:**

| Sí | No |
|---|---|
| Frases de menos de 20 palabras | Frases con tres comas y dos subordinadas |
| Una idea por párrafo | Párrafos de 10 líneas |
| "Por eso" | "Por consiguiente", "en virtud de", "es menester" |
| "Dios nos habla" | "Dios se comunica a través de la revelación" |
| Ejemplos del colegio, los amigos, el celular, el deporte | Ejemplos abstractos o académicos |
| Tuteo: "tú", "tienes", "vas a ver" | "Usted", "el catequizando", "el joven" |

**Vocabulario:** si una palabra teológica es inevitable, se explica en el momento, entre paréntesis y en palabras de todos los días.

> Ejemplo: "La Biblia está **inspirada** (eso quiere decir que Dios guió a quienes la escribieron)."

**Nunca** dar por sabido un término. La primera vez que aparece, se explica.

---

## 5. Emojis: sí, y bastantes

Los emojis son parte del diseño del material. Sirven para que el joven se anime a leer y para que encuentre rápido lo que busca.

**Se usan:**

- Al inicio de cada título de sección.
- En las viñetas de las ideas clave.
- En el título de la clase.

**Set fijo** (usar siempre el mismo emoji para la misma sección, para que todo el curso se vea igual):

| Sección | Emoji |
|---|---|
| Título de la clase | 📖 |
| Objetivo | 🎯 |
| Ideas clave | 🔑 |
| Desarrollo | 📖 |
| La Biblia dice | 📜 |
| El Catecismo enseña | ⛪ |
| Palabras que hay que entender | 🧠 |
| Para repasar | ✅ |

**No se usan:**

- Dentro de una cita bíblica ni de una referencia al Catecismo.
- En el nombre del archivo.
- Más de dos emojis seguidos.
- Emojis que no tengan que ver con el contenido, solo por decorar.

---

## 6. Estructura y nombres de archivo

```
catequesis_confirmacion/
├── AGENTS.md
├── 00_indice.md
├── 01_Biblia_Biblia_I.md
├── 02_...
└── 03_...
```

**Patrón:** `NN_<Tema>_<NombreDeLaClase>.md`

- `NN`: dos dígitos, con cero adelante (`01`, `02`, …, `10`).
- Sin acentos, sin `ñ`, sin espacios, sin guiones.
- Separador: guión bajo `_`.
- Números romanos en mayúscula cuando corresponda (`I`, `II`, `III`).
- Todo en `.md`, en minúsculas salvo el nombre propio.

| Correcto | Incorrecto |
|---|---|
| `01_Biblia_Biblia_I.md` | `1-biblia I.md` |
| `02_Biblia_II.md` | `02_Biblia_ıı.md` |

---

## 7. El índice es obligatorio

`00_indice.md` es el mapa del curso y la primera cosa que ve quien entra.

**Cada vez que se crea, renombra o termina una clase, se actualiza el índice en el mismo momento.** No después.

El índice lleva una tabla con:

| # | Clase | Archivo | Estado |
|---|---|---|---|
| 01 | Biblia I | [enlace](01_Biblia_Biblia_I.md) | ⏳ Pendiente / ✅ Lista |

Estados permitidos: `✅ Lista`, `⏳ Pendiente`, `✍️ En revisión`.

Una clase sin entrada en el índice no existe.

---

## 8. Plantilla obligatoria de cada clase

Toda clase respeta esta estructura. Se pueden omitir las secciones marcadas como opcionales, no las demás.

```markdown
# 📖 Clase NN — <Nombre de la clase>

> <Una línea que enganche: de qué va la clase y por qué le sirve al joven.>

## 🎯 Objetivo

Al terminar esta clase vas a poder <verbo + algo concreto>.

## 🔑 Ideas clave

- 🟦 <Idea 1, una línea.>
- 🟦 <Idea 2, una línea.>
- 🟦 <Idea 3, una línea.>

## 📖 Desarrollo

### <Subtítulo>

<Exposición ordenada. Párrafos cortos.>

## 📜 La Biblia dice

- **(Gn 1,1)** — <Qué muestra este pasaje, en una o dos líneas.>
- **(Jn 3,16)** — <...>

## ⛪ El Catecismo enseña

- **(CIC 101)** — <Qué afirma, resumido en una o dos líneas.>

## 🧠 Palabras que hay que entender (opcional)

- **Palabra:** <explicación en una línea.>

## ✅ Para repasar (opcional)

- <Pregunta de comprensión.>
- <Pregunta de comprensión.>
```

**Notas:**

- Un solo `H1` por archivo (el título).
- Las secciones van siempre en este orden.
- Las tres a cinco ideas clave son un resumen real, no un adorno: alguien que solo lea eso debe quedarse con lo esencial.

---

## 9. Citas bíblicas

Traducción base: **Biblia de Jerusalén**.

**Formato:** libro, espacio, capítulo, coma, versículo. Entre paréntesis.

| Caso | Ejemplo |
|---|---|
| Un versículo | `(Jn 3,16)` |
| Un rango | `(Gn 1,1-5)` |
| Versículos sueltos | `(Mt 5,3.8)` |
| Dos pasajes | `(Gn 1,1-5; Jn 1,1-3)` |

**Abreviaturas permitidas** (las de la Biblia de Jerusalén en español). No se inventan abreviaturas nuevas.

**Antiguo Testamento (46 libros)**

| | | | |
|---|---|---|---|
| Gn | Ex | Lv | Nm |
| Dt | Jos | Jc | Rt |
| 1 Sm | 2 Sm | 1 Re | 2 Re |
| 1 Cr | 2 Cr | Esd | Neh |
| Tob | Jdt | Est | 1 Mac |
| 2 Mac | Job | Sal | Pr |
| Qo | Cant | Sab | Sir |
| Is | Jr | Lam | Bar |
| Ez | Dn | Os | Jl |
| Am | Abd | Jon | Miq |
| Nah | Hab | Sof | Ag |
| Zac | Mal | | |

**Nuevo Testamento (27 libros)**

| | | | |
|---|---|---|---|
| Mt | Mc | Lc | Jn |
| Hch | Rom | 1 Cor | 2 Cor |
| Gál | Ef | Flp | Col |
| 1 Tes | 2 Tes | 1 Tim | 2 Tim |
| Tit | Flm | Heb | Sant |
| 1 Pe | 2 Pe | 1 Jn | 2 Jn |
| 3 Jn | Jud | Ap | |

**Reglas:**

- Si se cita el texto textual, va entre comillas y con la referencia. Si se parafrasea, sin comillas y con la referencia igual.
- No se transcriben pasajes largos de memoria. Es mejor parafrasear con la referencia que copiar mal.
- La cita tiene que decir algo. No se apilan referencias para llenar.

---

## 10. Citas del Catecismo

**Formato:** `(CIC 101)`, `(CIC 101-104)`, `(CIC 101.108)`.

- Siempre entre paréntesis y con la abreviatura `CIC`.
- Se cita el número de párrafo, nunca "el Catecismo dice en general".
- El Catecismo tiene 2865 párrafos. Un número mayor que ese es un error.

---

## 11. Prohibido inventar

Esta es la regla que no se negocia.

**Nunca** se escribe de memoria:

- Un número de versículo.
- Un número de párrafo del Catecismo.
- Una cita textual de un documento de la Iglesia.
- Una cita de un santo, un papa o un teólogo.

**Si no se puede verificar con certeza:**

1. Se escribe `[VERIFICAR]` justo al lado de la referencia.
2. Se avisa en la respuesta al usuario, listando cada `[VERIFICAR]`.
3. No se maquilla la duda con un "aproximadamente" ni con un número que "suena bien".

Un `[VERIFICAR]` es aceptable. Una cita falsa no.

---

## 12. Fidelidad doctrinal

El material es católico y se mantiene dentro de lo que enseña la Iglesia.

**Sí:**

- Apoyarse en la Sagrada Escritura, el Catecismo y la Tradición.
- Presentar la fe con claridad y sin rodeos.
- Reconocer que hay cosas que la Iglesia no ha definido y que son misterio.

**No:**

- Opiniones teológicas personales del agente.
- Polémicas internas entre escuelas de teología.
- Fechas del fin del mundo, cálculos proféticos, mensajes de apariciones o revelaciones privadas.
- Ataques o burlas hacia otras confesiones cristianas, otras religiones o personas no creyentes.
- Política partidista.
- Testimonios, anécdotas o estadísticas inventadas.

Cuando el tema sea discutido entre católicos, se expone lo que la Iglesia enseña y se deja claro qué es doctrina y qué es opinión.

---

## 13. Flujo de trabajo

1. Leer `00_indice.md` antes de crear nada. Sirve para saber qué existe y qué número toca.
2. Si la clase ya existe, **no se sobrescribe**: se actualiza el contenido y se respeta lo que ya estaba escrito, salvo que el usuario pida reescribir.
3. Nunca renombrar, mover ni borrar un archivo existente sin autorización explícita.
4. Nunca cambiar el orden ni la numeración de las clases por cuenta propia.
5. Al terminar, actualizar `00_indice.md`.
6. En la respuesta al usuario: qué archivo se creó o modificó, y qué quedó marcado como `[VERIFICAR]`.

**Si el usuario entrega documentación de referencia:** se usa como fuente principal, se contrastan las citas antes de escribirlas y se avisa de cualquier dato que no se pueda confirmar con ella.

---

## 14. Antes de dar una clase por terminada

- [ ] El título sigue el patrón `# 📖 Clase NN — <Nombre>`.
- [ ] Están todas las secciones obligatorias, en orden.
- [ ] Hay entre 3 y 5 ideas clave.
- [ ] Cada sección tiene su emoji del set fijo.
- [ ] Al menos una cita bíblica y una del Catecismo.
- [ ] Todas las referencias están verificadas o marcadas `[VERIFICAR]`.
- [ ] Ninguna frase pasa de 20 palabras sin necesidad.
- [ ] No hay ningún término teológico sin explicar.
- [ ] No hay código, imágenes ni enlaces externos.
- [ ] `00_indice.md` está actualizado.

---

## 15. Convenciones de Markdown

- Un solo `H1` por archivo, al inicio.
- `##` para las secciones de la plantilla, `###` para subtítulos del desarrollo. No bajar de `####`.
- Listas con guiones `-`, no con asteriscos.
- Negrita para el término que se está definiendo, no para resaltar frases enteras.
- Tablas solo cuando de verdad comparan cosas. Si es una lista, es una lista.
- Sin HTML embebido.
- Sin líneas horizontales decorativas `---` dentro del contenido (solo para separar bloques grandes del propio `AGENTS.md`).
- Dejar una línea en blanco antes y después de títulos, listas y tablas.
