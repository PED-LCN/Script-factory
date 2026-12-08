# Script Factory para Obsidian

Um conjunto de templates e configurações para planejar, pesquisar, escrever e organizar roteiros de vídeos no Obsidian. O fluxo cria uma pasta por projeto, com painel de acompanhamento, capítulos, notas de pesquisa e visualizações dinâmicas do roteiro e da direção.

## O que vem neste pacote

- `Script Factory/`: README de uso diário e projetos de exemplo estrutural (sem conteúdo pessoal).
- `utilitários/templates/`: gerador e templates reutilizáveis.
- `CONFIGURACAO.md`: instalação manual dos plugins, regras, comandos e ajustes necessários.

> O pacote não inclui a pasta `.obsidian` do vault original. Isso evita compartilhar abas abertas, aparência, atalhos pessoais e configurações de outros fluxos. Siga `CONFIGURACAO.md` para instalar somente o necessário.

## Demonstração

As notas abaixo mostram como o fluxo organiza um projeto, do planejamento até a versão final do roteiro:

| Nota | O que demonstra |
| --- | --- |
| `Project` | Painel do projeto, metadados, andamento e capítulos |
| `00 - Introdução` | Estrutura de capítulo com informações, pesquisa, texto e transição |
| `Roteiro Completo` | Consolidação automática dos textos e transições dos capítulos |
| `Direção Completa` | Visão consolidada das orientações de direção |

Os exemplos visuais correspondem à formatação das notas no Obsidian em modo de leitura. O conteúdo de demonstração é apenas estrutural e pode ser adaptado ao seu próprio projeto.

## Requisitos

- Obsidian para desktop.
- Plugins comunitários: **Templater**, **Dataview**, **Meta Bind** e **Markdown table checkboxes**.

As versões instaladas no vault de origem quando o pacote foi preparado eram Templater 2.27.0, Dataview 0.5.68, Meta Bind 1.5.1 e Markdown table checkboxes 3.0.0. Instale versões compatíveis atuais pela comunidade do Obsidian; estas versões são apenas referência, não uma exigência de downgrade.

## Começar

1. Copie `Script Factory/` e `utilitários/templates/` para a raiz de um vault Obsidian.
2. Siga `CONFIGURACAO.md` para apontar o Templater à pasta de templates e cadastrar as regras Regex.
3. Configure a hotkey `Ctrl + Alt + N` para **Templater: Insert New Roteiro**.
4. Abra uma nota editável, sem seleção de texto, execute a hotkey e informe o nome do projeto.

Consulte `Script Factory/00- README.md` para o fluxo de trabalho após a instalação.

## Personalização

Edite os modelos em `utilitários/templates/` para ajustar campos, etapas e seções ao seu canal. Se mudar nomes de pastas, atualize em conjunto as regras Regex e as constantes no gerador `New Roteiro.md`.

## Licença

Este projeto é distribuído sob a licença MIT. Consulte `LICENSE`.
