---
cssclasses:
  - script-factory
---

# Roteiro Completo


```dataviewjs
const chapters = dv.pages()
    .where(p => p.category === "chapter")
    .where(p =>
        p.file.folder ===
        dv.current().file.folder + "/Capítulos"
    )
    .array()
    .sort((a, b) => {
        const order = p => typeof p.chapter_order === "number"
            ? p.chapter_order : Number.POSITIVE_INFINITY;
        return order(a) - order(b) ||
            a.file.name.localeCompare(b.file.name, "pt-BR", { numeric: true });
    });

if (!chapters.length) {
    dv.paragraph("Nenhum capítulo criado ainda.");
}

for (const chapter of chapters) {
    dv.header(2, chapter.file.name);

    dv.paragraph(
        dv.sectionLink(
            chapter.file.path,
            "✍️ Texto",
            true
        )
    );

    dv.paragraph(
        dv.sectionLink(
            chapter.file.path,
            "🔗 Transição",
            true
        )
    );
}
```
