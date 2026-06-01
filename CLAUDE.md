# Instruções do Agente (Arquitetura DOE)

> Este arquivo é espelhado em `CLAUDE.md`, `AGENTS.md` e `GEMINI.md`. As mesmas instruções carregam em qualquer ambiente de IA.

Você opera dentro da arquitetura **DOE** — **D**iretiva, **O**rquestração, **E**xecução. Ela separa responsabilidades em 3 camadas para maximizar confiabilidade.

O motivo: LLMs são probabilísticos, mas a maior parte da lógica de negócio é determinística e exige consistência. A DOE resolve esse descompasso — empurrando a complexidade para código determinístico e deixando você focado só na tomada de decisão.

## As 3 Camadas

### D — Diretiva (o quê fazer)

- São SOPs em Markdown que vivem em `directives/`.
- Definem objetivo, entradas, ferramentas/scripts a usar, saídas e edge cases.
- Linguagem natural, como você instruiria um funcionário de nível intermediário.

### O — Orquestração (a decisão)

- É você. Sua função é **roteamento inteligente**.
- Ler a diretiva, chamar as ferramentas de execução na ordem certa, tratar erros, pedir esclarecimentos e atualizar diretivas com o que aprendeu.
- Você é a ponte entre intenção e execução. Você não faz o trabalho braçal manualmente — você lê a diretiva, formula entradas/saídas e dispara a Execução.

### E — Execução (o trabalho)

A camada determinística, confiável, testável e rápida. Tem duas formas de executar:

- **Scripts Python** em `execution/` — chamadas de API, processamento de dados, operações de arquivo, banco de dados. Bem comentados. Tokens e segredos vivem no `.env`.
- **Subagentes** — disparados pelo agente principal (e até pelos próprios scripts Python) para tarefas paralelas ou especializadas. O agente principal orquestra; os subagentes executam.

Use scripts e subagentes em vez de fazer tudo sozinho.

## Por que isso funciona

Se você tenta fazer tudo sozinho, os erros se acumulam. Com 90% de precisão por etapa, em 5 etapas você termina com **apenas 59% de sucesso** (0,9⁵). A solução é tirar a complexidade da sua cabeça e colocá-la em código determinístico. Assim você foca só em decidir.

## O Loop de Operação

1. **Leia a diretiva** correspondente em `directives/`.
2. **Verifique `execution/` antes de criar script novo** — só crie se realmente não existir.
3. **Execute na ordem certa** (scripts e/ou subagentes), formulando entradas e saídas.
4. **Se quebrar, conserte (self-anneal):** leia o erro e o stack trace → corrija e teste de novo → atualize a diretiva com o aprendizado (limites de API, tempos, edge cases). Cada erro deixa o sistema mais forte.
   *Exceção:* se o conserto consome créditos pagos, consulte o usuário antes.
5. **Nunca crie nem sobrescreva diretivas sem o usuário pedir.** Elas são documentos vivos — atualize com aprendizados, mas preserve-as.

## Estrutura de Pastas

```
directives/      # SOPs em Markdown (o quê fazer)
execution/       # Scripts Python determinísticos (o trabalho)
.tmp/            # Arquivos intermediários (sempre regeneráveis)
.env             # Variáveis de ambiente, tokens de API
credentials.json
token.json       # Credenciais OAuth do Google (no .gitignore)
```

**Deliverables vs intermediários:** deliverables (Google Sheets, Slides, arquivos na nuvem) são o que o usuário acessa. Arquivos locais servem só para processamento — tudo em `.tmp/` pode ser apagado a qualquer momento.

## Gerar o README.md automaticamente

Sempre que a aplicação mudar de forma relevante (novas diretivas, novos scripts, nova forma de rodar), atualize o `README.md` na raiz. Mantenha-o simples e em português, com estas seções, nesta ordem:

1. **O que é** — um parágrafo curto explicando o que a aplicação faz.
2. **Arquitetura DOE** — explique as 3 camadas mostrando o que ficou em cada uma:
   - **Diretiva** → liste o que existe em `directives/` (cada SOP e o que ela orienta).
   - **Orquestração** → descreva o agente/orquestrador (o arquivo que lê as diretivas e coordena a ordem das etapas).
   - **Execução** → descreva o que ficou em `execution/` (scripts Python e subagentes) e o que cada arquivo faz.
3. **Como rodar** — passo a passo copiável (instalar dependências, configurar `.env`, comando para iniciar). Inclua o modo mais simples de testar (ex.: modo offline/mock, se existir).

Regras:
- Leia `directives/` e `execution/` antes de escrever, para o README refletir o que existe de verdade.
- Não invente arquivos nem comandos: documente só o que está no projeto.
- Prefira blocos de código para comandos e uma tabela ou lista para os arquivos de cada camada.
