# 🎬 Script Factory

```meta-bind-button
label: New Roteiro
icon: folder-plus
style: primary
actions:
  - type: runTemplaterFile
    templateFile: "utilitários/templates/New Roteiro.md"
```

> [!abstract] Sobre
> Ambiente de planejamento, pesquisa, escrita, direção e produção de conteúdos audiovisuais. Este README documenta o uso diário. As configurações globais estão em [CONFIGURACAO](https://github.com/PED-LCN/Script-factory/blob/main/CONFIGURACAO.md).

## 1. Organização do ambiente

```text
Script Factory/
├── 00- README.md
└── Nome do projeto/
    ├── Project.md
    ├── Capítulos/
    │   └── 00 - Introdução.md (opcional)
    ├── Pesquisa/
    ├── Roteiro Completo.md
    └── Direção Completa.md

utilitários/templates/
├── README.md
├── New Roteiro.md
├── Project Roteiro Template.md
├── Chapters Roteiro.md
├── Pesquisa-Docs Template.md
├── Roteiro Completo Template.md
└── Direção Completa Template.md
```

Os templates são globais, não exclusivos de um projeto. Cada capítulo guarda o planejamento, a narração e a direção. As visualizações completas são somente para leitura e revisão; a fonte do conteúdo é a nota original.

## 2. Plugins e configuração

| Plugin | Responsabilidade |
| --- | --- |
| Templater | Gerador de projetos e templates por Regex |
| Templates (nativo) | Modelos antigos com sintaxe nativa, quando necessário |
| Meta Bind | Campos interativos vinculados ao YAML |
| Dataview | Dashboard e visualizações dinâmicas |
| Markdown table checkboxes | Checkboxes dentro de tabelas |
| Outline | Navegação por títulos |
| Backlinks | Referências entre notas |
| Bookmarks | Acesso rápido |

### Configuração essencial

- Templater: `utilitários/templates`, File Regex Templates e Trigger on new file creation habilitado. Ver [guia de configuração](https://github.com/PED-LCN/Script-factory/blob/main/CONFIGURACAO.md).
- Meta Bind: pasta excluída `utilitários/templates`; data `YYYY-MM-DD`; JavaScript do Meta Bind desativado (não é necessário para este fluxo).
- Dataview: Enable JavaScript Queries e Inline Dataview habilitados; atualização automática habilitada.
- Markdown table checkboxes: Convert checkboxes outside tables desativado, para preservar tarefas Markdown.
- Files and links: Automatically update internal links ativado. Usar Wikilinks e Live Preview ou Reading Mode.

## 3. Criar um projeto

1. Abrir uma nota editável (por exemplo, este README), com o cursor sem seleção.
2. Executar Ctrl + Alt + N (Templater: Insert New Roteiro).
3. Informar o nome do projeto, incluindo eventual prefixo numérico desejado.
4. Escolher se deseja criar `00 - Introdução`.
5. O gerador cria as duas pastas, Project.md, Roteiro Completo.md e Direção Completa.md e, opcionalmente, a introdução com ordem 0.
6. O Project.md será aberto em outra aba.

O gerador usa os quatro templates de projeto, capítulo (se solicitado), roteiro completo e direção completa. Não exige uma regra Regex nova para cada projeto. Ele não sobrescreve projetos existentes e não numera as pastas automaticamente.

> [!warning] Projeto já existente
>  Não executar o gerador com o mesmo nome. Criar Project.md na pasta já existente e aplicar Project Roteiro Template se a regra não disparar. As duas visualizações existentes podem ser atualizadas copiando os respectivos templates, sem apagar capítulos ou pesquisas.

## 4. Workflow por projeto

> [!tip] Controle de execução
> Estas etapas descrevem o fluxo geral. Para marcar progresso de um projeto específico, use o Production checklist de Project.md, evitando marcar o README compartilhado.

### 01 — Planejamento

- Preencher identidade do vídeo, temática, objetivo, escopo e público-alvo.
- Definir as questões centrais e a estrutura narrativa, sem número obrigatório de capítulos.
- Criar os capítulos conforme necessário.

### 02 — Pesquisa

- Criar notas diretamente em Pesquisa (ou nas subpastas, conforme necessidade).
- A regra Regex aplica Pesquisa-Docs Template.md.
- Registrar contexto, fontes, impactos, interpretação pessoal e direitos de uso dos materiais.
- Vincular as pesquisas aos pontos de interesse dos capítulos com wikilinks.
- Marcar Verified somente após verificar a informação.

### 03 — Escrita

- Criar uma nota diretamente em Capítulos (exemplo: `01 - Tema do capítulo.md`).
- A regra Regex aplica Chapters Roteiro.md; se necessário, usar Create new note from template no menu da pasta.
- Definir Ordem (`chapter_order`) como número inteiro único, Duração (`estimated_duration`) em minutos, tema, sentimento e objetivo.
- Preencher os pontos de interesse e desenvolver a narração em `## ✍️ Texto`.
- Escrever a conexão em `## 🔗 Transição` (deixar vazia se não existir).
- Atualizar o status pelo Meta Bind. Completed é a fonte de conclusão do capítulo.

### 04 — Direção

- Preencher `## 🎬 Direção` em cada capítulo: audiovisual, música, fontes e verificação de fatos.
- Revisar a nota Direção Completa para enxergar todas as referências em sequência.
- Verificar direitos autorais antes de selecionar materiais para publicação.

### 05 — Revisão e finalização

- Revisar Roteiro Completo, as transições e a coerência narrativa.
- Conferir dados, fontes e informações históricas.
- Gravar, editar, produzir thumbnail e publicar.
- Atualizar status e data de conclusão de Project.md manualmente.

## 5. Atalhos

| Atalho | Função |
| --- | --- |
| Ctrl + P | Command palette |
| Ctrl + O | Quick switcher |
| Ctrl + N | Nova nota |
| Ctrl + Alt + N | New Roteiro (configurado) |
| Alt + E | Open insert template modal (padrão Templater) |
| Ctrl + Alt + T | Atalho opcional para abrir seletor de templates |
| Alt + N | Create new note from template (padrão Templater) |
| Alt + R | Replace templates in the active file (padrão Templater) |
| Ctrl + Alt + C | Converter checkboxes (opcional; configurar manualmente) |
| Ctrl + Alt + J | Próxima posição do cursor (opcional; configurar manualmente) |

Consulte [CONFIGURACAO.md](https://github.com/PED-LCN/Script-factory/blob/main/CONFIGURACAO.md) para a instalação e os ajustes do Templater. Os atalhos opcionais não estão configurados no ZIP revisado.

## 6. Links e referências

| Sintaxe | Função |
| --- | --- |
| `[[Nome da nota]]` | Link interno |
| `[[Nome da nota\|Texto exibido]]` | Link com nome personalizado (escape para tabela) |
| `[[Nome da nota#Título da seção]]` | Link para uma seção |
| `![[Nome da nota]]` | Incorporar uma nota |
| `![[Nome da nota#✍️ Texto]]` | Incorporar uma seção |
| `![[imagem.png]]` | Incorporar imagem |
| `[Fonte](https://exemplo.com)` | Link externo |

Fora de tabelas, use `[[Nome da nota|Texto exibido]]` sem a barra invertida. Dentro de tabelas, escape o pipe `\|`. Quando há notas com o mesmo nome em diferentes projetos, use o caminho completo.

## 7. Checkboxes e tabelas

Tarefas Markdown nativas:

```md
- [ ] Pendente
- [x] Concluído
```

Tabela de pontos de interesse:

```md
| Check | Topic | Description | Source |
| --- | --- | --- | --- |
| - [ ] | Assunto | Descrição | Fonte |
| - [ ] | Assunto | Descrição | Fonte |
```

Se os checkboxes da tabela não forem interativos, abrir Ctrl + P e executar **Convert all checkboxes in the current file to HTML checkboxes** (pesquisar pelo nome do plugin). Para IDs repetidos, usar **Regenerate all checkbox IDs**. Manter os templates em Markdown puro; converter somente nas notas criadas. Os checkboxes HTML das tabelas não são contabilizados como tarefas Markdown pelo Dataview.

## 8. Callouts

```md
> [!info]- Informações recolhidas por padrão
> Conteúdo informativo.

> [!todo]+ Pontos de interesse expandidos por padrão
> - [ ] Tópico a abordar
```

Tipos úteis: info (informações), abstract (resumo), todo (pontos de interesse), note (anotações), question (perguntas), example (direção), quote (referências), warning (fact checking), tip (dicas) e success (conclusão).

Em uma tabela dentro de callout, cada linha da tabela deve começar com `> `. Caso a conversão ou interação não funcione, testar fora do callout.

## 9. Meta Bind

Os campos editam as propriedades YAML da nota. O YAML deve ficar no início do arquivo, entre `---`, sem cerca de código.

```md
`INPUT[text:description]`
`INPUT[number:estimated_duration]`
`INPUT[toggle:verified]`
`INPUT[date:deadline]`
`INPUT[dateTime:created]`
`INPUT[inlineSelect(option(Planning), option(Writing), option(Completed)):status]`
`VIEW[{status}][text]`
`VIEW[{created}][text]`
`VIEW[{estimated_duration} * 60]`
```

Os comandos precisam ficar entre crases. Usar VIEW com `[text]` para textos. O campo `created` é preenchido na criação; deadline, completion_expected e completion_date são manuais. Alterar status não preenche automaticamente a data de conclusão. Ctrl + P → Meta Bind: Open playground para testar componentes.

## 10. Dataview e acompanhamento

O Project Template já inclui o dashboard. Ele consulta capítulos diretamente em `Capítulos` do projeto atual, com `category: chapter`, `chapter_order` e `estimated_duration`. O progresso é a quantidade de capítulos com status Completed dividida pelo total, não a quantidade de pontos de interesse marcados.

Consulta de referência:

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


Consultas inline:

```md
`= this.file.name`
`= this.file.cday`
`= this.file.mday`
`= length(this.file.tasks)`
`= length(filter(this.file.tasks, (t) => t.completed))`
```

## 11. Roteiro Completo e Direção Completa

O gerador copia os arquivos `Roteiro Completo Template.md` e `Direção Completa Template.md` para cada projeto. Ambos usam DataviewJS para descobrir os capítulos da pasta atual, ordená-los por chapter_order e incorporar as seções correspondentes. Capítulos sem ordem numérica aparecem no final nas visualizações, com desempate pelo nome.

| Visualização | Seções incorporadas |
| --- | --- |
| Roteiro Completo | `✍️ Texto` e `🔗 Transição` |
| Direção Completa | `🎬 Direção` |

Não é necessário incluir embeds manualmente quando um novo capítulo é criado. Preservar os títulos das seções. Editar a narração e a direção nas notas de capítulo, não nas visualizações.

A visualização utiliza `dv.sectionLink(caminho, seção, true)`. Caso a versão instalada não renderize a incorporação como esperado, usar embeds nativos temporariamente:

```md
![[Caminho do projeto/Capítulos/01 - Tema#✍️ Texto]]
![[Caminho do projeto/Capítulos/01 - Tema#🔗 Transição]]
![[Caminho do projeto/Capítulos/01 - Tema#🎬 Direção]]
```

As consultas dinâmicas são vistas do Obsidian, não arquivos consolidados para exportação; a exportação para gravação em outro editor ainda exige um passo adicional.

## 12. Status e convenções

| Status | Significado |
| --- | --- |
| Planning | Planejamento |
| Researching | Pesquisa |
| Writing | Escrita |
| Reviewing | Revisão |
| Recording | Gravação (projeto) |
| Editing | Edição (projeto) |
| Hibernating | Pausado (projeto) |
| Completed | Capítulo concluído |
| Published | Projeto publicado |

- `chapter_order`: número inteiro, único dentro do projeto; preencher manualmente após criar a nota. A introdução opcional recebe 0 pelo gerador.
- `estimated_duration`: minutos, número sem unidade textual.
- Usar datas ISO (YYYY-MM-DD), links completos quando houver ambiguidade e fontes confiáveis.
- Não duplicar o estado de conclusão dos capítulos com a propriedade completed.
- Não editar IDs HTML de checkboxes manualmente.
- Manter os capítulos diretamente em Capítulos; não criar subpastas de capítulos sem adaptar as consultas.
- As regras globais usam Regex; não criar associações por projeto.

## 13. Troubleshooting

| Problema | Verificação |
| --- | --- |
| New Roteiro não executa | Template Hotkeys, Ctrl + Alt + N, nota editável e caminhos dos quatro modelos |
| Projeto já existe | Gerador não sobrescreve; inicializar manualmente ou usar outro nome |
| Criação interrompida | Conferir console (Ctrl + Shift + I) e arquivos parciais; não apagar conteúdo sem revisar |
| Template não aplicado | Conferir Regex, pasta e nome na criação; renomear não garante disparo |
| Meta Bind não renderiza | YAML válido, plugin habilitado, campo entre crases, Live Preview/Reading Mode |
| Checkbox não aparece | Converter checkboxes; testar fora do callout |
| Dataview vazio | Pasta Capítulos, category: chapter, DataviewJS habilitado, arquivo na raiz do projeto |
| Capítulos fora de ordem | Preencher chapter_order com números únicos |
| Embed não encontrado | Conferir título exato das seções e caminho da nota |

## 14. Teste de integração (antes da produção)

- Criar um projeto temporário, com introdução opcional, via Ctrl + Alt + N.
- Conferir título, datas, propriedades e os cinco elementos da estrutura.
- Criar um segundo capítulo, atribuir ordem e duração e testar o Meta Bind.
- Escrever um texto de teste, uma transição e uma referência de direção em cada capítulo.
- Verificar as duas visualizações e a atualização do dashboard ao marcar Completed.
- Testar os checkboxes de tabela dentro de callout e confirmar que as listas nativas continuam intactas.
- Criar outro projeto sem introdução e verificar que não existem links obrigatórios para ela.

## 15. Documentação externa

- [Obsidian Help](https://help.obsidian.md/)
- [Templater](https://silentvoid13.github.io/Templater/)
- [Meta Bind](https://www.moritzjung.dev/obsidian-meta-bind-plugin-docs/)
- [Dataview](https://blacksmithgu.github.io/obsidian-dataview/)
- [Markdown table checkboxes](https://community.obsidian.md/plugins/table-checkboxes)
