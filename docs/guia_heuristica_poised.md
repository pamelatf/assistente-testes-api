# Guia da Heurística POISED — Testes de API

POISED é uma heurística voltada especificamente para testes de API, útil principalmente quando a documentação é incompleta, os requisitos não estão claros, ou há pouco tempo disponível para planejar os testes. Assim como VADER, não é um roteiro fechado de casos, mas um conjunto de frentes de investigação.

**Fonte:** Juliano Niero Moreno, *"Step-by-Step Guide to Boost Your Tests: A Detailed Introduction to the POISED Testing Heuristic"* (Medium, 2023)

## As 6 categorias

### P — Parameter (Parâmetros)
Investiga como a API lida com os parâmetros de entrada, dividida em três frentes:
- **Valores válidos**: a API aceita e processa corretamente os valores esperados de cada parâmetro?
- **Valores inválidos**: a API rejeita adequadamente caracteres não suportados, formatos incorretos ou valores fora do intervalo esperado?
- **Valores de borda**: a API se comporta corretamente nos limites mínimo e máximo aceitos, e nos pontos de transição entre eles?

### O — Output (Saída)
Investiga a resposta retornada pela API, também em três frentes:
- **Formato correto**: a resposta segue o formato especificado (JSON, XML etc.)?
- **Estrutura dos dados**: a organização da resposta está de acordo com o que a documentação promete?
- **Informação relevante**: os dados retornados realmente atendem à necessidade da requisição feita?

### I — Interoperability (Interoperabilidade)
Investiga a capacidade da API de funcionar junto a outros sistemas:
- **Integração com outros sistemas**: a API permite troca de dados e funcionalidades com outras aplicações de forma fluida?
- **Conformidade com padrões**: a API segue padrões amplamente aceitos de protocolo e formato de dados?
- **Compatibilidade**: a API funciona corretamente com diferentes versões de sistemas ou aplicações que a consomem?

### S — Security (Segurança)
Investiga a proteção da API contra acesso indevido:
- **Autenticação**: a identidade de quem faz a requisição é verificada corretamente (ex: API key, token)? Requisições sem autenticação devem retornar 401.
- **Autorização**: um usuário autenticado só acessa o que tem permissão para acessar? Acesso a recurso não permitido deve retornar 403.
- **Proteção de dados**: os dados transmitidos estão protegidos (uso de HTTPS, prevenção contra SQL injection)? Mensagens de erro não devem vazar detalhes internos (nomes de tabelas, parâmetros) que possam ser usados em um ataque.

### E — Error (Erros)
Investiga como a API lida com situações inesperadas:
- **Tratamento de situações inesperadas**: a API continua funcional diante de dados ou operações fora do previsto, sem falha crítica (ex: parâmetro obrigatório vazio deve retornar 400, não quebrar a aplicação)?
- **Mensagens de erro claras**: o erro retornado explica o que houve e, se possível, como corrigir?
- **Suporte à investigação**: existe documentação de apoio para quem for investigar um problema de uso da API?

### D — Data (Dados)
Investiga a qualidade e integridade dos dados trafegados, com cinco frentes:
- **Qualidade dos dados**: os valores retornados são coerentes (sem variações abruptas ou inconsistentes)?
- **Integridade dos dados**: os dados não são corrompidos ou alterados durante a transmissão?
- **Atualização dos dados**: a informação é atualizada com a frequência esperada, e a API indica quando foi a última atualização?
- **Sanitização dos dados**: apenas dados estritamente necessários trafegam pela API, e dados potencialmente maliciosos são tratados adequadamente?
- **Escalabilidade**: a API mantém tempo de resposta adequado sob grande volume de requisições simultâneas ou grandes volumes de dados?

## POISED x VADER — quando usar cada uma

| Heurística | Ponto forte |
|---|---|
| **VADER** | Foco em contrato da API (o que está documentado x o que a API realmente faz) — ótima para achar lacunas de documentação |
| **POISED** | Cobertura mais ampla, incluindo interoperabilidade, escalabilidade e qualidade de dados — ótima para uma visão mais completa de uma API já em produção |

As duas heurísticas se complementam: VADER é mais enxuta e rápida de aplicar em uma sessão exploratória curta; POISED aprofunda áreas que VADER não cobre diretamente, como interoperabilidade e escalabilidade.

## Referência
Moreno, Juliano Niero. *Step-by-Step Guide to Boost Your Tests: A Detailed Introduction to the POISED Testing Heuristic.* Medium, 25 out. 2023. Disponível em: https://medium.com/@julianomoreno/step-by-step-guide-to-boost-your-tests-a-detailed-introduction-to-the-poseid-testing-heuristic-c736f0c9579c
