# Padrões de Testes de API — Referência de Código

Este documento reúne os padrões de código usados nos projetos de testes de API, para que o assistente consiga gerar exemplos novos mantendo o mesmo estilo.

---

## 1. Supertest (Mocha + Chai + Supertest)

**Repositório de referência:** `banco-api-tests`
**Quando usar:** testes funcionais diretos em Node.js, integrados ao pipeline sem depender de um runner visual.

### Estrutura de pastas
```
banco-api-tests/
├── test/
│   ├── login.test.js
│   ├── transferencia.test.js
│   └── conta.test.js
├── helpers/
│   └── autenticacao.js
├── fixtures/
│   ├── postLogin.json
│   └── postTransferencias.json
├── package.json
└── .env
```

### Padrão de um arquivo de teste
- Um arquivo `.test.js` por recurso/endpoint (`login`, `conta`, `transferencia`)
- Helper reutilizável para obter token de autenticação:
```js
const { obterToken } = require('../helpers/autenticacao');
const token = await obterToken('username', 'senha');
```
- Casos cobrem sucesso (200/201) e erro (400/401/422) para cada endpoint
- Nomenclatura dos testes em português, descrevendo o resultado esperado:
  - "Deve retornar 200 com token em string quando usar credenciais válidas"
  - "Deve retornar 400 quando o usuário não for informado"
  - "Deve retornar 401 quando for informado um usuário incorreto ou inválido"
- Relatório visual gerado com **Mochawesome**

---

## 2. Cypress (`cy.request`)

**Repositório de referência:** aula com Tiago Carvalho Ferreira de Andrade, testando a API `api-de-pets`
**Quando usar:** quando o time já usa Cypress para front-end e quer reaproveitar o mesmo runner/relatório para testes de API, sem depender de UI.

### Estrutura de pastas
```
cypress/
├── e2e/
│   └── apiDePets.cy.js
├── fixtures/
└── support/
    ├── commands.js
    └── e2e.js
```

### Padrão de um arquivo de teste
```js
/// <reference types="cypress" />

describe('Testes da API de Pets', () => {

  it('Deve retornar o status da API', () => {
    cy.request({
      url: 'http://localhost:3000/status',
      method: 'GET'
    }).then((resposta) => {
      expect(resposta.status).to.eq(200);
      expect(resposta.body.status).to.eq('Operacional');
      expect(resposta.body.version).to.eq('1.0.0');
      expect(resposta.body.database).to.deep.eq({
        "status": "Operacional",
        "maxConnections": 900
      });
    });
  });

  it('Deve cadastrar um usuário', () => {
    const usuario = `usuarioabc2${Date.now()}`;
    cy.request({
      url: 'http://localhost:3000/register',
      method: 'POST',
      body: {
        username: usuario,
        password: "123456"
      }
    }).then((resposta) => {
      expect(resposta.status).to.eq(201);
      expect(resposta.body.username).to.eq(usuario);
    });
  });

  it('Deve cadastrar um pet', () => {
    cy.request({
      url: 'http://localhost:3000/pets',
      method: 'POST',
      body: {
        name: pet,
        type: "Cão"
      },
      headers: {
        'Authorization': `Bearer ${token}`
      }
    }).then((resposta) => {
      expect(resposta.status).to.eq(201);
      expect(resposta.body.userId).to.eq(1);
      expect(resposta.body.name).to.eq(pet);
      expect(resposta.body.type).to.eq('Cão');
    });
  });

  it('Não deve realizar login com dados inválidos', () => {
    cy.request({
      url: 'http://localhost:3000/login',
      method: 'POST',
      body: {
        username: "tiago",
        password: "12345"
      },
      failOnStatusCode: false
    }).then((resposta) => {
      expect(resposta.status).to.eq(401);
      expect(resposta.body.error).to.eq('Invalid credentials');
    });
  });

});
```

### Pontos-chave do padrão Cypress
- `cy.request()` substitui o `cy.visit()` — o teste nunca abre a UI, só chama a API
- `.then((resposta) => {...})` para acessar a resposta, igual a uma promise
- `failOnStatusCode: false` é obrigatório sempre que se espera um status de erro (4xx/5xx) — sem isso o Cypress falha o teste automaticamente
- Uso de `Date.now()` para gerar dados únicos e evitar conflito de massa de teste
- `expect(...).to.deep.eq(...)` para comparar objetos inteiros, não só campos soltos

---

## 3. k6 (Testes de Performance)

**Repositório de referência:** `banco-api-performance`

### Estrutura de pastas
```
banco-api-performance/
├── config/
├── fixtures/
├── helpers/
├── tests/
└── utils/
```

### Padrão de configuração
- URL base via variável de ambiente (`baseUrl` / `BASE_URL`), nunca hardcoded
- Uso de `K6_WEB_DASHBOARD` e `K6_WEB_DASHBOARD_EXPORT` para dashboard em tempo real e exportação do relatório em HTML

---

## 4. Quando usar cada abordagem

| Abordagem | Melhor para | Relatório |
|---|---|---|
| **Supertest** | Testes funcionais de API isolados, pipeline CI puro Node.js | Mochawesome (HTML) |
| **Cypress `cy.request`** | Times que já usam Cypress no front e querem unificar runner/relatório | Cypress Test Runner |
| **k6** | Testes de carga e performance, não funcionais | Dashboard k6 (HTML) |
