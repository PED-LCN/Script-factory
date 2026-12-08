# Instalação e configuração

Este guia configura o fluxo Script Factory. Não importe o diretório `.obsidian` do vault original: ele pode conter aparência, atalhos e configurações pessoais que não fazem parte do pacote.

## 1. Copie as pastas para o vault

Depois de baixar e extrair o repositório, abra `Import Files/` e copie as duas pastas que estão dentro dela para a raiz do vault:

```text
Script Factory/
utilitários/
```

O `CONFIGURACAO.md` e as capturas ficam no repositório e não precisam ser copiados. Mantenha o caminho `utilitários/templates` e os acentos dos nomes, pois as expressões Regex dependem desses caminhos.

### Adicione o snippet CSS

Acrescente esta regra ao arquivo `.obsidian/snippets/visual.css` do vault:

```css
.script-factory .inline-title {
    display: none;
}
```

Se `visual.css` já contiver estilos, acrescente a regra sem substituir o restante do arquivo. Depois, ative o snippet em **Configurações > Aparência > Trechos de CSS**. A regra oculta o título automático apenas nas notas com a classe `script-factory`.

## 2. Instale os plugins

Em **Configurações > Plugins da comunidade > Procurar**, instale e ative:

| Plugin | Uso |
| --- | --- |
| Templater | Gerar projetos e aplicar templates |
| Dataview | Painel e visualizações consolidadas |
| Meta Bind | Campos editáveis vinculados às propriedades YAML |
| Table Checkbox Renderer | Caixas interativas em tabelas Markdown |

## 3. Configure o Templater

Em **Configurações > Templater**:

- **Template folder location:** `utilitários/templates`
- **Trigger Templater on new file creation:** ativado
- **Template matching mode:** `File Regex Templates`
- **Folder Templates:** desativado (os dois modos são mutuamente exclusivos)
- **Auto jump to cursor:** ativado, opcional
- **Enable system commands:** desativado

Adicione as regras e selecione o template correspondente:

| Regex (copie sem crases) | Template |
| --- | --- |
| `^Script Factory/[^/]+/Capítulos/.*\.md$` | `Chapters Roteiro.md` |
| `^Script Factory/[^/]+/Pesquisa/.*\.md$` | `Pesquisa-Docs Template.md` |
| `^Script Factory/[^/]+/Project\.md$` | `Project Roteiro Template.md` |

Essas expressões correspondem aos caminhos das notas dentro do vault. Evite colocar uma regra genérica como `.*` antes delas.

### Cadastre o gerador e o atalho

1. Em **Templater > Template Hotkeys**, adicione `utilitários/templates/New Roteiro.md`.
2. Em **Configurações > Teclas de atalho**, procure `Templater: Insert New Roteiro` e associe `Ctrl + Alt + N` (ou outra combinação livre).
3. Execute com uma nota editável aberta e sem texto selecionado. O gerador cria o projeto e abre `Project.md`.

## 4. Configure os demais plugins

### Dataview

Ative **Enable JavaScript Queries** e **Enable Inline JavaScript Queries**. Os painéis e as visões consolidadas usam consultas DataviewJS.

### Meta Bind

- **Preferred date format:** `YYYY-MM-DD`
- **Enable JavaScript:** desativado (não é necessário para este fluxo)
- **Excluded folders:** adicione `utilitários/templates`

Use Live Preview ou Reading view para interagir com os campos.

### Table Checkbox Renderer

Instale e ative **Table Checkbox Renderer**. Em Reading view, caixas `[ ]` e `[x]` dentro de tabelas Markdown ficam interativas; as alterações são salvas no arquivo Markdown.

## 5. Crie o primeiro projeto

1. Abra uma nota editável sem texto selecionado.
2. Execute `Ctrl + Alt + N` (ou o atalho escolhido).
3. Informe o nome do projeto e escolha se deseja criar o capítulo `00 - Introdução`.
4. O gerador cria `Project.md`, as pastas `Capítulos/` e `Pesquisa/`, além das notas `Roteiro Completo.md` e `Direção Completa.md`.
5. Crie capítulos diretamente em `Capítulos/` e notas de pesquisa em `Pesquisa/`; as regras Regex aplicam os templates.

Os capítulos precisam ficar diretamente em `Capítulos/` para aparecer nos painéis. Use um número único em `chapter_order` e informe `estimated_duration` em minutos. As notas consolidadas são visões dinâmicas para revisão.

## Solução de problemas

| Sintoma | Confira |
| --- | --- |
| O atalho não inicia o gerador | Template Hotkeys, comando associado, nota editável e ausência de seleção |
| O template não foi aplicado | Caminho e nome, regra Regex, extensão `.md` e plugin ativo |
| Campos Meta Bind aparecem como texto | Plugin ativo, YAML válido e modo Live Preview/Reading |
| O painel não mostra capítulos | `category: chapter`, caminho direto em `Capítulos/` e DataviewJS habilitado |
| Capítulos aparecem fora de ordem | Valores únicos em `chapter_order` |
| Caixas de tabela não são interativas | Table Checkbox Renderer ativo e nota em Reading view |

Documentação: [Obsidian](https://help.obsidian.md/), [Templater](https://silentvoid13.github.io/Templater/), [Dataview](https://blacksmithgu.github.io/obsidian-dataview/), [Meta Bind](https://www.moritzjung.dev/obsidian-meta-bind-plugin-docs/) e [Table Checkbox Renderer](https://github.com/dannns/obsidian-table-checkbox-renderer).
