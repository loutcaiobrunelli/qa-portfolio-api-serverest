# QA Portfolio – Testes de API (ServeRest)

[![Testes de API](https://github.com/loutcaiobrunelli/qa-portfolio-api-serverest/actions/workflows/api-tests.yml/badge.svg)](https://github.com/loutcaiobrunelli/qa-portfolio-api-serverest/actions/workflows/api-tests.yml)

Testes de API REST com **Postman** e **Newman** na [ServeRest](https://serverest.dev), API pública feita para prática de testes. Ela simula uma loja virtual com usuários, login, produtos e carrinho.

## Objetivo

Validar as regras de negócio da API: cadastro e validação de usuários, autenticação com token, permissões de administrador, controle de estoque e carrinho de compras.

## O que tem aqui

| Arquivo | Conteúdo |
|---|---|
| `serverest.postman_collection.json` | Collection com 24 casos de teste e scripts de validação |
| `serverest.postman_environment.json` | Ambiente com a URL base |
| `casos-de-teste.md` | Casos de teste com resultado da execução |
| `bug-reports.md` | Defeito encontrado, com passos para reproduzir |
| `relatorio/` | Saída da execução no Newman |
| `.github/workflows/api-tests.yml` | Pipeline que roda os testes no GitHub Actions |

## Resumo da execução

- 24 casos de teste (+ 5 requisições de limpeza dos dados)
- 111 validações (asserts) executadas
- **110 passaram / 1 falhou**
- 1 defeito documentado (senha de 1 caractere é aceita no cadastro)
- Tempo médio de resposta: 172 ms

## O que é validado

- Status code e mensagens de retorno
- Campos obrigatórios e formato de e-mail
- Autenticação (token Bearer) e autorização (rota só para administrador)
- Regra de negócio do estoque: cai ao criar o carrinho e volta ao cancelar a compra
- Tempo de resposta abaixo de 2 s e resposta em JSON (em todas as requisições)
- Encadeamento de requisições com variáveis (ID e token salvos e reaproveitados)
- Massa de dados única a cada execução e limpeza no final

## Como executar

**No Postman:** importe os dois arquivos `.json`, selecione o ambiente "ServeRest - Produção" e rode a collection pelo Runner.

**No terminal (Newman):**

```bash
npx newman run serverest.postman_collection.json -e serverest.postman_environment.json
```

## Integração contínua (GitHub Actions)

A collection roda sozinha no GitHub Actions a cada push na `main`, toda segunda-feira às 8h e também sob demanda (botão "Run workflow" na aba Actions). Cada execução gera um relatório HTML do Newman, que fica disponível para download na página da execução.

O CT09 falha de propósito, porque é o bug documentado. Por isso a execução não é marcada como quebrada por ele: o resultado de cada teste aparece no log e no relatório.

## Técnicas usadas

- Teste funcional de API (caixa preta)
- Testes positivos e negativos
- Particionamento de equivalência e valores inválidos
- Teste exploratório (senha fraca, preço negativo)

## Próximos passos

- Automação de interface (Cypress) no projeto [Swag Labs](https://github.com/loutcaiobrunelli/qa-portfolio-swaglabs)

Autor: Caio Marcelo Brunelli da Silva – [LinkedIn](https://www.linkedin.com/in/caiobrunelli)
