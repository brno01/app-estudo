# app-estudo

[![ci](https://github.com/brno01/app-estudo/actions/workflows/ci.yml/badge.svg)](https://github.com/brno01/app-estudo/actions/workflows/ci.yml)
[![security](https://github.com/brno01/app-estudo/actions/workflows/security.yml/badge.svg)](https://github.com/brno01/app-estudo/actions/workflows/security.yml)
[![licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue.svg)](LICENSE)

Projeto de estudo: o começo de uma API REST com Node.js e Express 5.

## Estado
Projeto de estudo, parado. A API sobe e responde com mensagens fixas, sem banco de dados:

- `server.js` cria o servidor HTTP na porta `PORT` (padrão 4000).
- `app.js` monta o Express: `/api/v1` (healthcheck), `/api/v1/products`, `/api/v1/orders`, `/api/v1/providers` (todas com `/:id` opcional e qualquer método) e `/api/v1/history`, que lista as operações feitas desde que o servidor subiu (só em memória).
- `router/api/v1/` encaminha cada recurso para `internal/api/v1/request.js`, que responde por método; `internal/api/v1/history.js` guarda o histórico.
- Os scripts `lint` e `test` do `package.json` chamam ESLint e Jest, mas ainda não há configuração do ESLint nem testes.

## Requisitos e instalação
- Node.js 20 ou mais novo.

```bash
npm ci
```

## Uso
```bash
node server.js          # ou: npm start (com nodemon)
curl localhost:4000/api/v1/products/especial
```

## Verificações e CI
Não há testes. As checagens locais são a de sintaxe e a de carga (resolve todos os `require` e registra as rotas):

```bash
node --check app.js && node --check server.js
node -e "require('./app')"
```

No GitHub, todo PR e todo push na `master` rodam dois workflows:
- `ci`: instala as dependências e roda as checagens de sintaxe e de carga.
- `security`: segredos, dependências vulneráveis, análise estática e os próprios workflows. Uma falha na `master` abre uma issue `security-scan`.

O `claude` é o revisor sob demanda: comentar `@claude` num PR ou numa issue, ou rodar o workflow à mão para uma auditoria que abre issues. Só o dono do repositório consegue acioná-lo.

## Estrutura
- `server.js`: ponto de entrada.
- `app.js`: aplicação Express e rotas.
- `router/api/v1/`: um roteador por recurso.
- `internal/api/v1/`: respostas por método e histórico.
- `utils/httpError.js`: erro com status HTTP.
- `scripts/`: ajudantes de release (`npm version` + push).
- `package.json`, `package-lock.json`: dependências.

## Segurança
Relate vulnerabilidades pela aba **Security** (**Report a vulnerability**), não por issue pública.

## Licença
[MIT](LICENSE)
