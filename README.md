# TGAD · FCE · UBA — Material de cursada

Repositorio **no oficial** con el material de cursada de la **Tecnicatura Universitaria en Gestión y Análisis de Datos en Organizaciones** (TGAD), Facultad de Ciencias Económicas, Universidad de Buenos Aires.

La idea es que sirva como **material de consulta para quienes cursen después**: clases, prácticas, resoluciones y notas organizadas por materia.

> ⚠️ El material de clases y prácticas pertenece a sus respectivas cátedras y docentes. Se comparte solo con fines de estudio. Si sos docente de alguna de estas materias y preferís que algo no esté publicado, abrí un *issue* y lo saco.

---

## Materias

### 1° Bloque (1° tramo CBC)

| Código | Materia | Horas | Carpeta |
|:---:|---|:---:|---|
| 241 | Análisis Matemático | 6 | [`1-bloque/241-analisis-matematico`](1-bloque/241-analisis-matematico) |
| 245 | Álgebra | 4 | [`1-bloque/245-algebra`](1-bloque/245-algebra) |
| 80 | Trabajo y Sociedad | 4 | [`1-bloque/80-trabajo-y-sociedad`](1-bloque/80-trabajo-y-sociedad) |

### 2° Bloque

| Código | Materia | Horas | Correlativas | Carpeta |
|:---:|---|:---:|:---:|---|
| 81 | Estadística | 6 | 241 · 245 · 80 | [`2-bloque/81-estadistica`](2-bloque/81-estadistica) |
| 82 | Fundamentos de Sistemas de Información Digitales | 4 | 241 · 245 · 80 | [`2-bloque/82-fundamentos-sist-informacion-digitales`](2-bloque/82-fundamentos-sist-informacion-digitales) |
| 83 | Laboratorio de Métodos Cuantitativos aplicados a la Gestión | 6 | 241 · 245 · 80 | [`2-bloque/83-laboratorio-metodos-cuantitativos`](2-bloque/83-laboratorio-metodos-cuantitativos) |

> Las correlatividades de la carrera todavía se están definiendo y pueden cambiar. Verificá siempre en la página oficial de la FCE.

---

## Cómo está organizado

```
tgad-fce/
├── README.md                      → este archivo
├── 1-bloque/
│   ├── 241-analisis-matematico/
│   ├── 245-algebra/
│   └── 80-trabajo-y-sociedad/
└── 2-bloque/
    ├── 81-estadistica/
    ├── 82-fundamentos-sist-informacion-digitales/
    └── 83-laboratorio-metodos-cuantitativos/
```

Dentro de cada materia, el material está separado por tipo:

```
XX-materia/
├── README.md        → temas, tabla de material y notas
├── cronograma/      → cronograma de cursada por cuatrimestre (cronograma-1c-2026.pdf)
├── clases/          → material de clase de la cátedra (unidad-XX-tema.pdf)
├── practica/        → guías de ejercicios (practica-XX-tema.pdf)
└── examenes/        → parciales y finales de cursadas anteriores
```

Los nombres de archivo llevan el número de unidad o clase, así se encuentra todo por tema.

Cada materia tiene su propio `README.md` con los temas, el orden sugerido de estudio y notas útiles (erratas, consejos para los parciales).

---

## Cómo usarlo

1. Entrá a la carpeta de la materia que estés cursando.
2. Leé su `README.md` para ver qué temas hay y en qué orden conviene estudiarlos.
3. Descargá los PDF que necesites (botón **Download raw file** en cada archivo), o bajá todo el repo con **Code → Download ZIP**.

## Aportes

Si encontrás un error, tenés material de otra cursada o resolviste ejercicios que no están, abrí un *issue* o mandá un *pull request*. Toda ayuda suma para los que vienen atrás.

---

*Facultad de Ciencias Económicas · Universidad de Buenos Aires · Cursada 2026*
