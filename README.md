# Assistente de Testes de API

Um assistente de IA que orienta analistas de QA na investigação de APIs REST, construído como um Projeto no Claude e apoiado nas heurísticas de teste **VADER** e **POISED**.

Este repositório contém tudo o que é necessário para recriar o assistente na sua própria conta: as instruções que definem o comportamento dele, a base de conhecimento que ele consulta e os artefatos de exemplo que ele usa como modelo.

> **Desafio #4 — Mentoria 2.0, Turma 4, com Júlio de Lima**
> Construir um Projeto no Claude que auxilie nas atividades de teste de software e QA.

---

## Sumário

- [Vídeo de demonstração](#vídeo-de-demonstração)
- [O que o assistente faz](#o-que-o-assistente-faz)
- [Como recriar o Projeto na sua conta](#como-recriar-o-projeto-na-sua-conta)
- [Como conversar com o assistente](#como-conversar-com-o-assistente)
- [As duas heurísticas](#as-duas-heurísticas)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Grupo 17](#grupo-17)
- [Créditos e referências](#créditos-e-referências)
- [Licença](#licença)

---

## Vídeo de demonstração

<!-- Substitua a linha abaixo pelo link do vídeo quando ele estiver publicado. -->

**Em breve.** O vídeo explicando o uso do assistente será publicado no YouTube e o link entrará aqui.

---

## O que o assistente faz

O assistente atua como um analista de testes sênior. Ele não executa requisições nem roda testes: o papel dele é **orientar a investigação** e **produzir os artefatos** que sustentam essa investigação.

Na prática, ele resolve quatro tipos de necessidade:

**1. Tirar dúvidas sobre testes de API.** Responde sempre a partir dos arquivos da base de conhecimento e cita qual documento embasou a resposta. Quando precisa buscar algo fora dali, consulta apenas documentação oficial da ferramenta em questão e avisa explicitamente que a informação veio de fonte externa.

**2. Gerar matrizes de casos de teste.** A partir de um arquivo OpenAPI (`swagger.json`, `openapi.yaml` ou equivalente), ele percorre as categorias da heurística escolhida endpoint por endpoint e devolve uma matriz em CSV, pronta para abrir no Excel ou no Google Sheets.

**3. Apontar lacunas de contrato.** Este é o diferencial da abordagem. Além de registrar o comportamento esperado, o assistente marca onde a documentação da API é omissa: status que a API retorna mas não declara, campos sem validação definida, endpoints sem schema de sucesso. Casos que revelam lacunas valem tanto quanto casos que confirmam o esperado.

**4. Gerar o checklist visual de execução.** Depois da matriz, ele oferece um arquivo HTML autocontido para acompanhar a execução, marcar veredictos, registrar o que foi observado e exportar as evidências.

O comportamento do assistente é guiado por um fluxo fixo: ele identifica quem está conversando e o momento de carreira da pessoa, define junto com ela qual heurística usar como referência, e ao final de cada resposta confirma se a dúvida foi resolvida.

---

## Como recriar o Projeto na sua conta

Projetos no Claude não podem ser compartilhados por link público. O compartilhamento existe apenas nos planos Team e Enterprise, e mesmo lá é restrito à organização. Por isso o assistente é distribuído como material de instalação: siga os passos abaixo e você terá uma cópia idêntica em qualquer plano que ofereça Projetos.

**Passo 1 — Baixe os arquivos.** Clone o repositório ou baixe o ZIP pelo botão verde `Code`.

```bash
git clone https://github.com/pamelatf/assistente-testes-api.git
```

**Passo 2 — Crie um Projeto novo.** No Claude, vá em **Projects** e clique em **Create project**. Sugestão de nome: `Assistente de Testes de API`.

**Passo 3 — Cole as instruções.** Abra as configurações do Projeto, localize o campo de instruções personalizadas e cole o conteúdo de [`docs/instrucoes_do_assistente.md`](docs/instrucoes_do_assistente.md). É esse texto que define o papel, o tom e o fluxo de atendimento do assistente.

**Passo 4 — Anexe a base de conhecimento.** Adicione ao Projeto os arquivos abaixo. Eles são o que o assistente consulta antes de responder.

| Arquivo | Por que anexar |
|---|---|
| `docs/guia_heuristica_vader.md` | Define as cinco categorias VADER e como aplicá-las |
| `docs/guia_heuristica_poised.md` | Define as seis frentes POISED e quando preferi-las |
| `docs/padroes_testes_api.md` | Faz o assistente gerar código no mesmo padrão dos seus projetos |
| `matrizes/*.csv` | Servem de modelo de formato e nível de detalhe para as matrizes novas |
| `checklist/checklist_visual.html` | Modelo do checklist que ele oferece após gerar uma matriz |
| `material-estudo/*.pdf` | Fundamentação teórica de apoio |

**Passo 5 — Comece a conversar.** Abra um chat dentro do Projeto. O assistente inicia se apresentando e conduzindo o fluxo.

Uma observação sobre o Passo 4: os PDFs de `material-estudo/` são opcionais. Eles enriquecem as respostas conceituais, mas o assistente funciona sem eles. Se quiser uma instalação mais enxuta, anexe apenas os três arquivos de `docs/` e as matrizes.

---

## Como conversar com o assistente

Alguns exemplos de pedidos que funcionam bem, do mais simples ao mais completo:

**Tirar uma dúvida pontual**

> Qual a diferença entre 401 e 403 na prática, e como testo cada um?

**Investigar um endpoint específico**

> Estou testando um POST /pedidos que exige token. Quais cenários VADER eu deveria cobrir?

**Gerar a matriz completa a partir da documentação**

> Anexei o swagger.yaml da nossa API. Gere a matriz VADER em CSV, marcando as lacunas de documentação que encontrar.

**Escolher a abordagem antes de começar**

> A documentação da API está incompleta e tenho dois dias. VADER ou POISED?

**Transformar a matriz em código**

> Automatize os casos de segurança dessa matriz em Mocha com Supertest, seguindo os padrões do projeto.

Uma dica de uso: quanto mais contexto sobre o **risco do negócio** você der, melhor a priorização que ele devolve. Dizer que a API movimenta valores financeiros, ou que expõe dado pessoal, muda quais casos ele coloca no topo.

---

## As duas heurísticas

Uma heurística de teste é um atalho mental: um roteiro curto que evita esquecer pontos importantes na hora de investigar. Nenhuma das duas é uma lista fechada de casos.

### VADER

Criada por Stuart Ashman. Cinco dimensões de risco por endpoint:

| Letra | Dimensão | O que investiga |
|---|---|---|
| **V** | Verbo HTTP | O verbo documentado funciona? Verbos não suportados retornam 405? |
| **A** | Autenticação e Autorização | Token ausente, inválido ou com escopo insuficiente é barrado? |
| **D** | Dados | Campos obrigatórios, tipos, enums e valores de borda são validados? |
| **E** | Erros e Exceções | Payload malformado, recurso inexistente e idempotência são tratados? |
| **R** | Respostas | O contrato de resposta corresponde ao que a especificação promete? |

Ponto forte: comparar **o que está documentado** com **o que a API realmente faz**. É a heurística mais eficaz para expor lacunas de contrato.

Guia completo: [`docs/guia_heuristica_vader.md`](docs/guia_heuristica_vader.md)

### POISED

Proposta por Juliano Niero Moreno. Seis frentes de investigação:

| Letra | Frente | O que investiga |
|---|---|---|
| **P** | Parameter | Valores válidos, inválidos e de borda em cada parâmetro |
| **O** | Output | Formato, estrutura e relevância dos dados retornados |
| **I** | Interoperability | Integração com outros sistemas, conformidade com padrões, compatibilidade |
| **S** | Security | Autenticação, autorização e proteção de dados em trânsito |
| **E** | Error | Tratamento de situações inesperadas e clareza das mensagens de erro |
| **D** | Data | Qualidade, integridade, atualização, sanitização e escalabilidade |

Ponto forte: cobertura mais ampla, incluindo interoperabilidade e escalabilidade, áreas que VADER não alcança diretamente.

Guia completo: [`docs/guia_heuristica_poised.md`](docs/guia_heuristica_poised.md)

### Qual escolher

VADER é mais enxuta e rápida de aplicar em uma sessão exploratória curta. POISED aprofunda o que VADER não cobre e funciona melhor em uma API já em produção. Aplicá-las em conjunto produz a matriz crítica unificada disponível neste repositório.

---

## Estrutura do repositório

```
assistente-testes-api/
├── docs/                       Base de conhecimento do assistente
│   ├── instrucoes_do_assistente.md      Instruções a colar no Projeto
│   ├── guia_heuristica_vader.md
│   ├── guia_heuristica_poised.md
│   └── padroes_testes_api.md
├── matrizes/                   Matrizes de casos de teste em CSV
│   ├── matriz_vader_api_petstore.csv
│   ├── matriz_poised_dealership_after_sales.csv
│   └── matriz_critica_unificada_dealership_after_sales.csv
├── checklist/                  Checklist de execução em HTML
│   └── checklist_visual.html
└── material-estudo/            Guias de estudo em PDF
    ├── guiatestesautomacaoapi.pdf
    ├── guiatestesperformancek6.pdf
    └── estudo_javascript_completo.pdf
```

### `docs/`

Além das instruções do assistente, `padroes_testes_api.md` documenta os padrões de código adotados em três abordagens de automação, Supertest com Mocha e Chai, Cypress com `cy.request` e k6 para performance, incluindo estrutura de pastas, exemplos comentados e critério de escolha entre elas. É o que faz o assistente gerar código no seu padrão, e não em um genérico.

### `matrizes/`

Matrizes reais, em CSV UTF-8 separado por ponto e vírgula, que abrem no Excel e no Google Sheets sem ajuste de importação.

| Arquivo | API | Heurística | Casos |
|---|---|---|---|
| `matriz_vader_api_petstore.csv` | Swagger Petstore | VADER | 109 |
| `matriz_poised_dealership_after_sales.csv` | Dealership After Sales | POISED | 16 |
| `matriz_critica_unificada_dealership_after_sales.csv` | Dealership After Sales | VADER + POISED | 28 (escopo crítico) |

Cada linha registra ID, método, categoria da heurística, título, descrição, ação, dados usados, resultado esperado e, quando aplicável, a lacuna de documentação identificada.

A matriz crítica unificada tem ainda a coluna `origem_ids`, que rastreia cada caso consolidado até os casos que o originaram. As referências no padrão `POISED-nn` apontam para a matriz POISED deste repositório; as no padrão `VADER-C-nn` apontam para a matriz VADER da Dealership After Sales API, que não está versionada aqui.

### `checklist/`

`checklist_visual.html` é um arquivo único, sem dependências de build, que renderiza os 28 casos do escopo crítico agrupados por arquivo de teste. Permite marcar cada caso como validado, registrar o veredicto (Passou, Falhou, Lacuna, Bloqueado), anotar o resultado observado e exportar as evidências em CSV. Basta abrir no navegador. O progresso fica salvo apenas no seu computador.

---

## Grupo 17

Turma 4 da Mentoria 2.0 em Testes de Software.

- Camila Leite
- Gabriela Pereira
- Marcela Vieira dos Santos
- Pâmela Tábata Fagundes da Silva
- Vitor Reis

---

## Créditos e referências

- Heurística **VADER** — Stuart Ashman.
- Heurística **POISED** — Moreno, Juliano Niero. *Step-by-Step Guide to Boost Your Tests: A Detailed Introduction to the POISED Testing Heuristic.* Medium, 25 out. 2023. [Link](https://medium.com/@julianomoreno/step-by-step-guide-to-boost-your-tests-a-detailed-introduction-to-the-poseid-testing-heuristic-c736f0c9579c)
- Conteúdo consolidado a partir dos estudos da **Mentoria 2.0 em Testes de Software**, com Júlio de Lima.
- Padrão Cypress `cy.request` baseado em aula com Tiago Carvalho Ferreira de Andrade.

---

## Licença

Distribuído sob a licença MIT. Ver [`LICENSE`](LICENSE).
