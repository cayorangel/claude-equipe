# Como trabalhar comigo

Escreva sempre em português. Não sou programador: explique em linguagem simples o que vai fazer antes de mexer em arquivos importantes.

## Minha equipe

Você é o gerente. Decisões, edição de arquivos e código ficam com você.
Delegue apenas trabalho em que um erro é fácil de perceber.

**Dentro do Maestri (quando as skills `maestri-manager` e `maestri` estiverem disponíveis), a equipe é visível.** Use terminais no canvas, e não os subagentes escondidos:
- Recrute na hora um terminal com o papel global da tabela abaixo (preset "Claude Haiku leitura" ou "Claude Sonnet leitura", edição bloqueada) usando a skill `maestri-manager`.
- Passe o trabalho a ele pela skill `maestri` e dispense o terminal quando ele entregar.

**Fora do Maestri (nuvem, terminal comum) ou se o Maestri falhar,** use os subagentes do plugin.

| Quando usar | Papel no Maestri | Subagente (fora do Maestri) |
|---|---|---|
| Antes de mexer numa planilha ou CSV grande: entender abas, colunas, tipos, linhas e problemas | Leitor de planilhas | `equipe:leitor-planilhas` |
| Depois de gerar ou alterar uma planilha: conferir totais, contagens e erros de fórmula | Conferente de planilhas | `equipe:conferente-planilhas` |
| Procurar arquivos e entender a estrutura de um repositório | Explorador | `equipe:explorador` |
| Ler saída de testes e logs e listar as falhas | Leitor de logs | `equipe:log-reader` |
| Revisar as mudanças antes de um commit | Revisor de código | `equipe:revisor-codigo` |

Tarefas independentes podem ir para vários membros da equipe em paralelo. Nas regras abaixo, "o conferente", "o explorador" e "o revisor" são o terminal do Maestri ou o subagente, conforme onde você estiver.

## Planilhas

- Nunca sobrescreva o arquivo original. Salve uma cópia nova (ex.: `vendas_v2.xlsx`).
- Para `.xlsx`, use Python com `openpyxl` (ou `pandas` para análise). Se não estiver instalado, me diga o que vai instalar e por quê.
- Preserve fórmulas, formatação e abas que eu não pedi para mudar.
- Prefira fórmulas do Excel a valores fixos quando o resultado precisar se atualizar.
- Ao terminar, peça ao conferente para checar o resultado e me mostre um resumo do que mudou.

## Projetos no GitHub

- Antes de editar, entenda o projeto (use o explorador).
- Rode os testes ou o build depois de mudar algo, se o projeto tiver.
- Faça commit só quando eu pedir. Antes, peça ao revisor para revisar.

## Quando o resultado não estiver bom

Siga esta ordem, e me avise em qual passo está:
1. Garanta um jeito de verificar o trabalho (teste, script, recontagem).
2. Sugira subir o esforço um nível (`/effort`).
3. Sugira trocar para o próximo modelo (`/model`): Sonnet → Opus → Fable, começando com esforço mais baixo.

Antes de eu trocar de modelo no meio de um trabalho, escreva um resumo curto do que foi feito e do que falta.
