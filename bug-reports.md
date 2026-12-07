# Bug reports – API ServeRest

## BUG01 – Cadastro aceita senha de 1 caractere

| Campo | Valor |
|---|---|
| Endpoint | `POST /usuarios` |
| Severidade | Média |
| Prioridade | Média |
| Ambiente | https://serverest.dev |
| Caso de teste | CT09 |

**Passos para reproduzir**

1. Enviar `POST /usuarios` com o corpo:

```json
{
  "nome": "Senha Fraca",
  "email": "fraca@teste.com",
  "password": "1",
  "administrador": "false"
}
```

**Resultado esperado:** 400, com mensagem informando o tamanho mínimo da senha.

**Resultado obtido:** 201, "Cadastro realizado com sucesso". O usuário é criado e consegue fazer login com a senha "1".

**Impacto:** sem uma política mínima de senha, as contas ficam fáceis de invadir por tentativa e erro.

**Observação:** a API só valida se a senha está em branco (CT05). Não encontrei documentação de regra de tamanho mínimo, então reportei como risco de segurança.

**Evidência:** `relatorio/execucao.txt` (CT09).
