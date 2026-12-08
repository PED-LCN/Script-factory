---
aliases: []
cssclasses:
  - script-factory
created: '<% tp.date.now("YYYY-MM-DDTHH:mm:ss") %>'
deadline:
completion_expected:
completion_date:
status: Planning
type: Documentary
tags:
  - youtube
  - roteiro
platform: YouTube
priority: Medium
---

# <% tp.file.folder() %>

## 📢 Project information

| Property | Value |
| --- | --- |
| Created | `VIEW[{created}][text]` |
| Status | `INPUT[inlineSelect(option(Planning), option(Researching), option(Writing), option(Reviewing), option(Recording), option(Editing), option(Hibernating), option(Published)):status]` |
| Deadline | `INPUT[date:deadline]` |
| Expected completion | `INPUT[date:completion_expected]` |
| Completion date | `INPUT[date:completion_date]` |
| Type | `INPUT[inlineSelect(option(Documentary), option(Video Essay), option(Tutorial), option(Review), option(Short)):type]` |
| Platform | `INPUT[inlineSelect(option(YouTube), option(Instagram), option(TikTok)):platform]` |
| Priority | `INPUT[inlineSelect(option(Low), option(Medium), option(High)):priority]` |
| Tags | `VIEW[{tags}][text]` |

---
## 📊 Chapter progress

```dataview
TABLE WITHOUT ID
    chapter_order AS "Ordem",
    file.link AS "Capítulo",
    status AS "Status",
    estimated_duration AS "Minutos"
WHERE category = "chapter"
AND file.folder = this.file.folder + "/Capítulos"
SORT default(chapter_order, 999999999) ASC, file.name ASC
```

```dataviewjs
const chapters = dv.pages()
    .where(p => p.category === "chapter")
    .where(p =>
        p.file.folder ===
        dv.current().file.folder + "/Capítulos"
    );

const total = chapters.length;

const completed = chapters
    .where(p => p.status === "Completed")
    .length;

const duration = chapters
    .array()
    .reduce(
        (sum, p) =>
            sum + (Number(p.estimated_duration) || 0),
        0
    );

const percent = total
    ? Math.round(completed / total * 100)
    : 0;

dv.paragraph(`**Capítulos:** ${total}`);
dv.paragraph(`**Concluídos:** ${completed}/${total}`);
dv.paragraph(`**Progresso:** ${percent}%`);
dv.paragraph(`**Duração estimada:** ${duration} min`);

const progress = dv.el("progress", "");
progress.max = 100;
progress.value = percent;
```
## 🧾 Identidade do vídeo

- Título principal:
- Títulos alternativos:
- Público-alvo:
- Duração estimada:
- Formato:
- Mensagem central:

---

## 🧠 Brainstorm

### 🟢 Temática do roteiro

### 🟠 Temas que desejo abordar

### 🔵 Perguntas que desejo responder

### 🟣 Sensações que desejo transmitir

### 🔴 Limitações de escopo

---

## 📖 Estrutura narrativa

| Ordem | Capítulo | Objetivo narrativo |
| --- | --- | --- |
| | | |

---

## 👥 Personagens

-

## 🔬 Pesquisa

-

## 🎬 Direção geral
- [[<% tp.file.folder(true) %>/Direção Completa|🎬 Direção Completa]]

- Identidade visual:
- Estilo de edição:
- Identidade sonora:
- Ritmo narrativo:
- Referências:

## 📄 Roteiro completo

- [[<% tp.file.folder(true) %>/Roteiro Completo|📄 Roteiro Completo]]


---

## ✅ Production checklist

- [ ] Definição da temática
- [ ] Delimitação do escopo
- [ ] Pesquisa
- [ ] Estrutura narrativa
- [ ] Escrita
- [ ] Verificação de fatos
- [ ] Revisão
- [ ] Direção audiovisual
- [ ] Gravação
- [ ] Edição
- [ ] Thumbnail
- [ ] Publicação
