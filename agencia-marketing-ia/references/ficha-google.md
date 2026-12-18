# Auditoría de ficha de Google Business Profile

Entrada: enlace de la ficha (el de compartir del propio negocio, no el de una búsqueda) o nombre + ciudad.

## Checklist

Puntuá cada bloque y dá una nota global sobre 100.

1. **Sector**: qué buscan los clientes y qué tienen los competidores mejor posicionados.
2. **Datos básicos**: categoría principal correcta, categorías secundarias, web enlazada, teléfono, horario completo, horarios especiales en festivos (un "fui y estaba cerrado" es una reseña negativa evitable).
3. **Actividad**: publicaciones recientes, productos/servicios cargados, preguntas y respuestas, fotos.
4. **Reseñas**: cantidad, nota media, antigüedad de la última, si se responden. Sin reseñas recientes → proponer estrategia de captación.
5. **NAP** (nombre, dirección, teléfono): idéntico carácter por carácter en ficha, web y directorios (misma abreviatura de calle, mismo formato de teléfono).
6. **Citaciones**: presencia en directorios relevantes (Tripadvisor, Yelp, Bing Places, directorios del sector o país).
7. **Web**: schema `LocalBusiness` (o subtipo) con nombre, dirección, teléfono, horario, servicios y precios; páginas por ubicación si hay varias sedes. Si falta el schema, generá el JSON-LD listo para pegar con los datos verificados y `[COMPLETAR]` en lo desconocido.

## Formato

```
Puntuación global: X/100 (desglose por bloque)
Hallazgos por bloque: estado ✔/✘ + qué hacer
Schema JSON-LD (si aplica)
10 acciones prioritarias, ordenadas por impacto/esfuerzo
No verificado: ...
```

Si no podés abrir la ficha, pedí al usuario captura o datos y no inventes valores.
