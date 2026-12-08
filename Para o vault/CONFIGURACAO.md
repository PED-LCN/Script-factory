# Instalação e configuração

Este guia configura apenas o fluxo Script Factory. Não importe `workspace.json`, dados de outros plugins nem o diretório `.obsidian` do vault de outra pessoa.

## 1. Copie os arquivos

Na raiz do vault, copie estas duas pastas do pacote:

```text
Script Factory/
utilitários/templates/
```

O caminho dos templates deve ficar exatamente `utilitários/templates`. Acentos fazem parte dos nomes usados nos caminhos e expressões Regex.

## 2. Instale os plugins

Em **Configurações → Plugins da comunidade → Procurar**, instale e ative:

| Plugin | Usado para |
| --- | --- |
| Templater | Gerar projetos e preencher templates |
| Dataview | Dashboard e visualizações consolidadas |
| Meta Bind | Campos editáveis vinculados às propriedades YAML |
| Markdown table checkboxes | Caixas de seleção interativas dentro de tabelas |

## 3. Configure o Templater

Em **Configurações → Templater**:

- **Template folder location:** `utilitários/templates`
- **Trigger Templater on new file creation:** ativado
- **Template matching mode:** `File Regex Templates`
- **Folder Templates:** desativado (os dois modos de correspondência são mutuamente exclusivos)
- **Auto jump to cursor:** ativado, opcional
- **Enable system commands:** desativado

Adicione as regras de arquivo abaixo, selecionando o template indicado dentro de `utilitários/templates`. Preserve esta ordem se adicionar regras mais amplas depois:

| Regex (copie sem crases) | Template |
| --- | --- |
| `^Script Factory/[^/]+/Capítulos/.*\.md$` | `Chapters Roteiro.md` |
| `^Script Factory/[^/]+/Pesquisa/.*\.md$` | `Pesquisa-Docs Template.md` |
| `^Script Factory/[^/]+/Project\.md$` | `Project Roteiro Template.md` |

As expressões correspondem ao caminho da nota dentro do vault. Não acrescente uma regra genérica como `.*` antes delas.

### Registre o gerador e a hotkey

1. Em **Templater → Template Hotkeys**, adicione `utilitários/templates/New Roteiro.md`.
2. Em **Configurações → Teclas de atalho**, procure `Templater: Insert New Roteiro` e associe `Ctrl + Alt + N` (ou escolha outra combinação livre).
3. Execute com uma nota editável aberta e sem texto selecionado. O comando insere o gerador na nota ativa, que cria o projeto e abre `Project.md`.

O gerador recusa nomes inválidos e projetos já existentes. Se ocorrer uma falha durante a criação, confira possíveis arquivos parciais antes de tentar de novo.

## 4. Configure os demais plugins

### Dataview

Ative **Enable JavaScript Queries** e **Enable Inline JavaScript Queries**. Os dashboards e as visualizações consolidadas usam blocos DataviewJS; propriedades dinâmicas também usam consultas inline.

### Meta Bind

- **Preferred date format:** `YYYY-MM-DD`
- **Enable JavaScript:** desativado (não é necessário para este fluxo)
- **Excluded folders:** adicione `utilitários/templates`

Os comandos Meta Bind nos modelos ficam entre crases. Use Live Preview ou Reading Mode para interagir com os campos.

### Markdown table checkboxes

Desative **Convert checkboxes outside tables**, para não converter tarefas Markdown comuns. Os templates permanecem em Markdown puro. Se uma caixa dentro de tabela não estiver interativa, use a paleta de comandos para executar **Convert all checkboxes in the current file to HTML checkboxes** na nota criada. Não edite manualmente os IDs HTML gerados.

## 5. Crie seu primeiro projeto

1. Abra uma nota editável sem seleção.
2. Execute `Ctrl + Alt + N` (ou a hotkey escolhida).
3. Informe o nome do projeto e escolha se deseja criar o capítulo `00 - Introdução`.
4. O gerador cria `Project.md`, as pastas `Capítulos/` e `Pesquisa/`, e as notas `Roteiro Completo.md` e `Direção Completa.md`.
5. Crie capítulos diretamente dentro de `Capítulos/` e notas de pesquisa dentro de `Pesquisa/`; as regras Regex aplicam os modelos.

Capítulos precisam ficar diretamente em `Capítulos/` para aparecer nos dashboards. Defina `chapter_order` como número único e `estimated_duration` em minutos. O roteiro e a direção consolidados são visualizações dinâmicas para revisão, não arquivos prontos para exportação.

## Solução de problemas

| Sintoma | Confira |
| --- | --- |
| A hotkey não inicia o gerador | Template Hotkeys, atalho da paleta, nota editável e seleção de texto |
| O template não foi aplicado | Caminho/nome exato da pasta, regra Regex, extensão `.md` e plugin ativo |
| Campos Meta Bind aparecem como texto | Plugin ativo, YAML válido no começo da nota e modo Live Preview/Reading |
| Dashboard não mostra capítulos | `category: chapter`, caminho direto `Capítulos/` e DataviewJS habilitado |
| Capítulos aparecem fora de ordem | Preencha `chapter_order` com números únicos |
| Caixas de tabela não clicam | Converta-as na nota criada pelo comando do plugin |
| Erro ao gerar projeto | Abra o console (Ctrl + Shift + I) e verifique caminhos e arquivos parciais |

Documentação: [Obsidian](https://help.obsidian.md/), [Templater](https://silentvoid13.github.io/Templater/), [Dataview](https://blacksmithgu.github.io/obsidian-dataview/) e [Meta Bind](https://www.moritzjung.dev/obsidian-meta-bind-plugin-docs/).
