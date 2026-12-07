# Casos de teste – API ServeRest

Ambiente: https://serverest.dev | Ferramentas: Postman + Newman | Execução: 07/12/2026

Em todas as requisições também é validado: tempo de resposta < 2 s e resposta em JSON.

## Usuários

| ID | Cenário | Esperado | Resultado |
|---|---|---|---|
| CT01 | Cadastrar usuário administrador válido | 201, "Cadastro realizado com sucesso", retorna `_id` | ✅ Passou |
| CT02 | Cadastrar com e-mail já utilizado | 400, "Este email já está sendo usado" | ✅ Passou |
| CT03 | Cadastrar sem e-mail | 400, "email é obrigatório" | ✅ Passou |
| CT04 | Cadastrar com e-mail em formato inválido | 400, "email deve ser um email válido" | ✅ Passou |
| CT05 | Cadastrar com nome e senha em branco | 400, mensagens para nome e senha | ✅ Passou |
| CT06 | Cadastrar usuário comum (não administrador) | 201 | ✅ Passou |
| CT07 | Buscar usuário por ID | 200, dados conferem com o cadastro | ✅ Passou |
| CT08 | Buscar usuário com ID inexistente | 400, "Usuário não encontrado" | ✅ Passou |
| CT09 | Cadastrar com senha de 1 caractere (exploratório) | 400, senha recusada | ❌ Falhou: retornou 201 (ver BUG01) |

## Login

| ID | Cenário | Esperado | Resultado |
|---|---|---|---|
| CT10 | Login com administrador válido | 200, token `Bearer` | ✅ Passou |
| CT11 | Login com senha incorreta | 401, "Email e/ou senha inválidos", sem token | ✅ Passou |
| CT12 | Login com usuário comum | 200, token | ✅ Passou |

## Produtos

| ID | Cenário | Esperado | Resultado |
|---|---|---|---|
| CT13 | Cadastrar produto sem token | 401 | ✅ Passou |
| CT14 | Cadastrar produto com usuário comum | 403, "Rota exclusiva para administradores" | ✅ Passou |
| CT15 | Cadastrar produto com administrador | 201 | ✅ Passou |
| CT16 | Cadastrar produto com nome duplicado | 400, "Já existe produto com esse nome" | ✅ Passou |
| CT17 | Cadastrar produto com preço negativo | 400 | ✅ Passou |
| CT18 | Buscar produto por ID | 200, estoque 10 | ✅ Passou |

## Carrinho

| ID | Cenário | Esperado | Resultado |
|---|---|---|---|
| CT19 | Criar carrinho com 3 unidades | 201 | ✅ Passou |
| CT20 | Estoque após criar carrinho | Estoque cai de 10 para 7 | ✅ Passou |
| CT21 | Criar segundo carrinho para o mesmo usuário | 400, "Não é permitido ter mais de 1 carrinho" | ✅ Passou |
| CT22 | Excluir produto que está em carrinho | 400, exclusão bloqueada | ✅ Passou |
| CT23 | Cancelar compra | 200, estoque reabastecido | ✅ Passou |
| CT24 | Estoque após cancelar | Estoque volta para 10 | ✅ Passou |

**Total:** 24 casos, 23 passaram, 1 falhou.
