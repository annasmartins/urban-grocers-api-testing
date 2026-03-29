# Urban.Grocers - API Testing

Projeto de QA de API com Postman para Urban.Grocers, com checklist de testes, execução e resumo de bugs.

## Sobre o projeto
Este repositório apresenta um projeto prático de testes de API realizado no sistema Urban.Grocers.

A atividade teve como foco a validação de novos recursos de back-end, especialmente os endpoints relacionados a kits e serviços de entrega. Os testes foram planejados com base nos requisitos da API e executados no Postman.

## Objetivo
Validar o comportamento dos endpoints da API, cobrindo cenários positivos e negativos, registrar os resultados obtidos e documentar inconsistências encontradas.

## Escopo testado
- POST `/api/v1/kits`
- POST `/api/v1/kits/{id}/products`
- POST `/order-and-go/v1/delivery`

## Cobertura adicional executada
- POST `/api/v1/orders`
- POST `/api/v1/warehouse/check`
- POST `/api/v1/couriers/check`

## Ferramentas utilizadas
- Postman
- Jira
- Google Sheets
- API documentation / apiDoc

## Resultados gerais
- 59 testes executados
- 36 testes aprovados
- 23 testes reprovados
- 23 bugs/documentações de inconsistência registrados no Jira

## Arquivos deste repositório
- `api-checklist.md` → cobertura dos testes executados na API
- `test-report-and-bugs.md` → resumo da execução e principais falhas encontradas

## Competências demonstradas
- Teste de API
- Criação de checklist de testes
- Design de testes
- Validação de status code
- Validação de regras de negócio
- Postman
- Bug reporting
- Atenção aos detalhes

## Observação
Este projeto foi desenvolvido como atividade prática de formação em QA, com foco em testes de API, análise de respostas do sistema e documentação de bugs.
