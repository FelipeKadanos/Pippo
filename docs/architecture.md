# Arquitetura - Pippo App Java

## Stack da Fase Atual
- Plataforma: Android
- Linguagem: Java
- Padrão arquitetural: MVVM (adaptado ao escopo acadêmico)

## Camadas
- `ui`: Activities/Fragments, componentes visuais, navegação
- `domain`: entidades, regras de negócio, casos de uso
- `data`: repositórios, mapeamentos, cache local
- `integration`: comunicação com ESP32
- `common`: utilitários, constantes, contratos compartilhados

## Comunicação com ESP32
- Principal: Wi-Fi + MQTT
- Suporte: Bluetooth para configuração inicial (provisionamento)

## Decisão Técnica
- MQTT é leve e escalável para IoT
- Bluetooth simplifica o primeiro pareamento
- MCP não é protocolo de transporte para o app com ESP32 neste cenário

## OOP na Entrega
- Herança: especializações de sensor/dispositivo
- Classe abstrata: base comum para componentes de domínio
- Interface: contratos de repositório/serviço
- Encapsulamento: dados internos protegidos por acesso controlado
- Polimorfismo: múltiplas implementações do mesmo contrato

## Princípios de Projeto
- Baixo acoplamento entre UI e domínio
- Contratos bem definidos por interface
- Regras de negócio fora da camada visual

## Preparação para Migração Kotlin
- Isolar regras de negócio no `domain`
- Evitar lógica complexa em Activity/Fragment
- Reusar contratos e fluxo funcional
