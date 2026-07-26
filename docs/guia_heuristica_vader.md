# Guia da Heurística VADER — Testes Exploratórios de API

VADER é um mnemônico usado para guiar a investigação exploratória de endpoints de API, garantindo cobertura sistemática mesmo sem um roteiro fixo de casos. Cada letra representa uma dimensão de risco a investigar em um endpoint.

## As 5 categorias

### V — Verbo HTTP
Investiga se o endpoint se comporta corretamente para o método documentado e como reage a métodos **não documentados** (ex: enviar `DELETE` em um endpoint que só documenta `GET`).
- Perguntas guia: O verbo correto funciona como esperado? Verbos não suportados retornam 405? Há verbos que deveriam existir mas não foram implementados?

### A — Autenticação e Autorização
Investiga o controle de acesso: ausência de token, token inválido/expirado, escopo insuficiente.
- Perguntas guia: O endpoint exige autenticação? O que acontece sem header `Authorization`? Um token com escopo menor é rejeitado corretamente (403)? Endpoints "públicos por design" realmente deveriam ser públicos?

### D — Dados
Investiga variações de entrada: campos obrigatórios ausentes, valores fora do enum, tipos incorretos, valores de borda (mínimo/máximo/negativo/vazio).
- Perguntas guia: O que acontece se eu omitir um campo obrigatório? Um valor fora do domínio esperado é rejeitado? Os limites documentados (ex: "até 10") são realmente respeitados?

### E — Erros e Exceções
Investiga cenários de exceção: payload malformado, recurso inexistente, condições de corrida, idempotência.
- Perguntas guia: Um JSON corrompido quebra a API? Um recurso já deletado retorna 404 consistente? Chamar a mesma ação duas vezes seguidas gera efeitos colaterais indevidos?

### R — Respostas
Investiga o contrato da resposta: schema, campos obrigatórios, headers, consistência entre o que foi documentado e o que a API realmente retorna.
- Perguntas guia: O schema de sucesso está documentado? Os campos retornados batem com o que a especificação promete? Há "lacunas de contrato" (endpoints sem nenhum status de sucesso documentado)?

## Como aplicar
1. Para cada endpoint da documentação (Swagger/OpenAPI), percorrer as 5 categorias.
2. Cada categoria costuma gerar de 2 a 4 casos de teste.
3. Registrar sempre: **ID**, **método**, **categoria VADER**, **título**, **descrição**, **ação**, **dados usados**, **resultado esperado** — e, quando aplicável, apontar a **lacuna** (o que a documentação não deixa claro).
4. Casos que revelam lacunas de documentação são tão valiosos quanto casos que confirmam comportamento esperado — ambos devem ser registrados.

## Exemplo real (endpoint `/pet`)

| ID | Método | Categoria | Título | Esperado |
|---|---|---|---|---|
| VADER-001 | POST | V | POST documentado – adicionar pet válido | 201 ou 200; lacuna: status de sucesso não documentado |
| VADER-003 | POST | A | POST sem token OAuth | 401; lacuna: não documentado |
| VADER-005 | POST | D | POST sem campo obrigatório `name` | 400 ou 405; lacuna: 400 não documentado |
| VADER-009 | POST | E | POST com JSON malformado | 400 ou 405 |
| VADER-011 | POST | R | Ausência de status de sucesso documentado | Observar e registrar como lacuna de contrato |

A matriz completa com os 109 casos aplicados à API Petstore está em [`matrizes/matriz_vader_api_petstore.csv`](../matrizes/matriz_vader_api_petstore.csv).

---

Heurística VADER criada por Stuart Ashman.
