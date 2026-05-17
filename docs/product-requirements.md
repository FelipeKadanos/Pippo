# Product Requirements (PRD) - Pippo App Java

## 1. Contexto
Aplicativo Android em Java para monitorar e controlar a smart planter Pippo, com foco na entrega acadêmica em **20/05/2026**.

## 2. Objetivos do Produto
- Exibir o estado da planta com clareza
- Permitir ações simples de cuidado
- Registrar histórico de dados essenciais
- Entregar base sólida para evolução futura

## 3. Escopo de Telas
1. Onboarding/Conexão
2. Home
3. Planta
4. Automação
5. Histórico
6. Perfil/Dispositivos

## 4. Navegação Principal
- Bottom Navigation fixa:
  - Home
  - Planta
  - Automação
  - Histórico
  - Perfil

## 5. Requisitos Funcionais (MVP Faculdade)
- RF01: Exibir leitura de sensores principais
- RF02: Exibir estado geral da planta
- RF03: Permitir acionamento manual de rega
- RF04: Configurar regra simples de automação
- RF05: Exibir histórico resumido
- RF06: Cadastrar e visualizar dados básicos da planta

## 6. Requisitos Não Funcionais
- RNF01: Interface moderna e legível
- RNF02: Fluxo simples para usuários não técnicos
- RNF03: Resposta visual rápida
- RNF04: Código organizado para manutenção/migração

## 7. Fora de Escopo (até 20/05/2026)
- Multi-tenant completo para produtores
- IA avançada de diagnóstico
- Infraestrutura cloud complexa
- Recursos premium comerciais

## 8. Wireframe Textual Detalhado (MVP)

## Padrões Gerais
- Header padrão com nome do dispositivo, conexão e notificações
- Estados globais:
  - Carregando (skeleton)
  - Sem conexão (banner + retry)
  - Erro de leitura (mensagem + atualizar)

## 8.1 Onboarding/Conexão
### Tela 1 - Boas-vindas
- Ordem:
  - Logo Pippo
  - Título
  - Subtítulo curto
  - Botão primário: Começar
  - Botão secundário: Pular por agora (demo)

### Tela 2 - Encontrar Dispositivo
- Ordem:
  - Título
  - Lista de dispositivos BLE
  - Card do dispositivo (nome + sinal)
  - Botão Escanear novamente
  - Botão Conectar (habilita após seleção)
- Estados:
  - Escaneando
  - Nenhum dispositivo encontrado
  - Permissão Bluetooth negada

### Tela 3 - Configurar Wi-Fi
- Ordem:
  - Título
  - Campo SSID
  - Campo senha
  - Toggle Mostrar senha
  - Botão Enviar para Pippo
- Estados:
  - Enviando
  - Sucesso
  - Falha com retry

### Tela 4 - Configurar Planta
- Ordem:
  - Campo nome do dispositivo
  - Tipo de planta
  - Ambiente (interno/externo)
  - Botão Finalizar configuração
- Navegação:
  - Finalizar -> Home

## 8.2 Home
- Ordem:
  - Header
  - Card destaque: Status Geral
  - Grid com 4 sensores
  - Card Resumo do dia
  - Ações rápidas
- Cards sensores:
  - Umidade do solo
  - Temperatura ambiente
  - Luminosidade
  - Nível de água
- Ações:
  - Regar agora
  - Ver automações
- Navegação:
  - Tap em sensor -> Histórico filtrado
  - Ver automações -> Aba Automação

## 8.3 Planta
- Ordem:
  - Header
  - Card foto
  - Card identificação
  - Card necessidades atuais
  - Card crescimento semanal
- Botões:
  - Editar dados da planta
  - Salvar alterações

## 8.4 Automação
- Ordem:
  - Header
  - Card modo automático (toggle)
  - Card regra de umidade
  - Card agenda complementar (opcional)
  - Card ações manuais
- Campos de regra:
  - Limite mínimo de umidade (%)
  - Duração da rega (segundos)
- Ações:
  - Salvar regra
  - Regar agora
  - Pausar automação por 24h

## 8.5 Histórico
- Ordem:
  - Header
  - Filtros (hoje, 7 dias, 30 dias)
  - Card resumo
  - Timeline de eventos
  - Bloco de gráfico simples (pode iniciar como placeholder)
- Resumo:
  - Consumo de água
  - Horas de luz
  - Média de umidade

## 8.6 Perfil/Dispositivos
- Ordem:
  - Header
  - Card usuário
  - Card dispositivos
  - Card preferências
  - Card sistema
- Ações:
  - Adicionar novo Pippo
  - Ajustar notificações

## 9. Fluxos Críticos
- Fluxo A: Primeiro acesso
  - Boas-vindas -> BLE -> Wi-Fi -> Planta -> Home
- Fluxo B: Rega urgente
  - Home (crítico) -> Regar agora -> Confirmação -> Feedback
- Fluxo C: Ajuste de automação
  - Home -> Automação -> Editar regra -> Salvar -> Feedback

## 10. Regras de Estado da Planta
- Saudável: leituras dentro da faixa ideal
- Atenção: uma leitura fora da faixa recomendada
- Crítico: múltiplas leituras fora da faixa ou água muito baixa
- Cada estado deve mostrar:
  - Cor semântica
  - Mensagem curta
  - Ação sugerida

## 11. Notas para IA e Time
- Este arquivo é a fonte única de verdade do escopo de produto da fase Java.
- Mudanças de escopo devem ser registradas também em `docs/decisions.md`.
- Se houver conflito com outros docs, este PRD prevalece para implementação.
