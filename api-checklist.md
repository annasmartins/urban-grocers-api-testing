# API Checklist - Urban.Grocers

## Objetivo
Validar os endpoints da API relacionados a kits e serviços de entrega, cobrindo cenários positivos e negativos.

## Ferramenta utilizada
- Postman

## 1. Kits - criação e manipulação

### POST /api/v1/kits
- [x] Criar kit válido
- [x] Criar kit sem nome
- [x] Criar kit com nome inválido (menos de 2 caracteres)

### POST /api/v1/kits/{id}/products
- [x] Adicionar produto existente a um kit
- [x] Adicionar múltiplos produtos válidos ao kit
- [x] Validar erro ao exceder 30 produtos distintos
- [x] Enviar id de produto como string
- [x] Enviar id de produto como float
- [x] Enviar id de produto com caracteres especiais
- [x] Enviar id de produto inexistente
- [x] Enviar quantity como string
- [x] Enviar quantity como float
- [x] Enviar id vazio
- [x] Enviar quantity vazio
- [x] Enviar lista vazia de produtos
- [x] Omitir campo quantity
- [x] Omitir campo id
- [x] Enviar path param id inválido como string
- [x] Enviar path param id inválido como float
- [x] Enviar path param id inválido com caracteres especiais
- [x] Enviar path param id inexistente

## 2. Serviços de entrega

### POST /order-and-go/v1/delivery
- [x] Calcular entrega com dados válidos
- [x] Validar erro para peso acima do permitido
- [x] Validar erro para quantidade acima do permitido
- [x] Validar erro para deliveryTime inválido
- [x] Validar erro para campos string em vez de número
- [x] Validar comportamento para campo vazio
- [x] Validar comportamento para valor muito longo

## 3. Cobertura adicional executada

### POST /api/v1/couriers/check
- [x] Verificar custo de entrega para múltiplos serviços

### POST /api/v1/orders
- [x] Criar pedido válido
- [x] Criar pedido sem nome

### POST /api/v1/warehouse/check
- [x] Verificar estoque com item válido
- [x] Verificar estoque com item inexistente

## Resultado geral da execução
- 59 testes executados
- 36 aprovados
- 23 reprovados

## Observação
Os testes cobriram tanto cenários positivos quanto negativos, com foco em validação de status code, consistência da resposta e aderência às regras de negócio da API.
