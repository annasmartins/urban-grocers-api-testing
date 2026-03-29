# Test Report and Bugs - Urban.Grocers API

## Resumo da execução
Durante a execução dos testes de API do Urban.Grocers, foram realizados 59 testes no total.

### Resultado geral
- 36 testes aprovados
- 23 testes reprovados

## Principais problemas identificados

### Kits
- Criar kit sem nome retornou `500 Internal Server Error` em vez de `400 Bad Request`
- Criar kit com nome inválido retornou `201 Created` em vez de erro de validação
- Path params inválidos em `/api/v1/kits/{id}/products` retornaram `500 Internal Server Error` ou `405 Method Not Allowed`
- Alguns cenários com body inválido retornaram `500 Internal Server Error`
- Lista vazia de produtos retornou erro inesperado em vez de tratamento adequado

### Delivery
- Requisições com `productsWeight` inválido foram aceitas com `200 OK`
- Requisições com `productsCount` inválido foram aceitas com `200 OK`
- Requisições com `deliveryTime` inválido foram aceitas com `200 OK`
- Campos string, vazios ou com valores inválidos não foram rejeitados corretamente

### Cobertura adicional
- Criação de pedido válido retornou `400 Bad Request`
- Consulta de estoque com item válido retornou `404 Not Found`

## Conclusão
A API apresentou comportamento correto em diversos cenários básicos, mas também demonstrou falhas importantes de validação e tratamento de erro em entradas inválidas. Os principais problemas encontrados impactam a confiabilidade das regras de negócio e o retorno esperado dos endpoints.

## Bugs registrados no Jira
- TS4R-1
- TS4R-2
- TS4R-3
- TS4R-4
- TS4R-5
- TS4R-6
- TS4R-7
- TS4R-8
- TS4R-9
- TS4R-10
- TS4R-11
- TS4R-12
- TS4R-13
- TS4R-14
- TS4R-15
- TS4R-16
- TS4R-17
- TS4R-18
- TS4R-19
- TS4R-20
- TS4R-21
- TS4R-22
- TS4R-23
