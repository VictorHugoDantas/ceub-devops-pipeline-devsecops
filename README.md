# Pipeline de CI com camada de segurança

Trabalho da disciplina Integração DevOps (CEUB, 2026/2). Uma calculadora simples
em Node serve de cobaia para um pipeline no GitHub Actions com dois jobs:

| Job | O que faz | Quando falha |
|---|---|---|
| Lint e testes | ESLint e Jest | erro de estilo ou regra de negócio quebrada |
| Auditoria de dependências | `npm audit --audit-level=high` | dependência com vulnerabilidade alta ou crítica |

## Como testei

Fiz commits de propósito para ver o pipeline barrar. Em agosto, quebrei o lint e
depois a regra de negócio da calculadora (as execuções estão na aba Actions). Para
o job de segurança, abri um PR adicionando o `lodash@4.17.20`, que tem falha de
command injection conhecida:

![Job de auditoria barrando o PR](docs/pipeline-barrando.png)

O PR foi fechado sem merge.

Sobre o commit `b82ab26`: a chave que aparece nele é a chave de exemplo da
documentação da AWS, não uma credencial real.

## Rodando local

```
npm ci
npm run lint
npm test
npm audit --audit-level=high
```
