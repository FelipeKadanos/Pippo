# Checklist P0 - Execução MVP

## Contexto
- Prazo da entrega: `20/05/2026`
- Wireframe congelado: `docs/product-requirements.md` (seção 8), referência em `17/05/2026`
- Telas do MVP: `Home`, `Planta`, `Automação`, `Histórico`, `Perfil`, `Onboarding`
- Ajuste de escopo: `RF03` fora do escopo por enquanto

## Checklist P0 por Tela

### 1. Home
- [ ] Funcional
- [ ] Exibir status geral da planta (`Saudável`, `Atenção`, `Crítico`)
- [ ] Exibir 4 sensores: umidade, temperatura, luminosidade, nível de água
- [ ] Exibir resumo do dia
- [ ] UI
- [ ] Card destaque de status geral
- [ ] Grid consistente dos 4 sensores
- [ ] Estados visuais semânticos por status
- [ ] Dados
- [ ] Mapear leituras para view model da tela
- [ ] Tratar ausência de leitura sem quebrar layout
- [ ] Navegação
- [ ] Tap no sensor abre `Histórico` filtrado
- [ ] Atalho para `Automação`
- [ ] Erros/Estados
- [ ] Carregando (skeleton)
- [ ] Sem conexão (banner + retry)
- [ ] Erro de leitura (mensagem + atualizar)

### 2. Planta
- [ ] Funcional
- [ ] Exibir identificação da planta/dispositivo
- [ ] Exibir necessidades atuais
- [ ] Exibir crescimento semanal (pode ser bloco simples inicial)
- [ ] UI
- [ ] Card foto
- [ ] Card identificação
- [ ] Card necessidades
- [ ] Card crescimento
- [ ] Dados
- [ ] Estruturar dados básicos da planta (nome, tipo, ambiente)
- [ ] Persistir edição básica
- [ ] Navegação
- [ ] Ação de editar/salvar dados
- [ ] Erros/Estados
- [ ] Feedback de salvar com sucesso/erro

### 3. Automação
- [ ] Funcional
- [ ] Toggle de modo automático
- [ ] Regra de umidade: limite mínimo (%)
- [ ] Regra de duração de rega (segundos)
- [ ] Ação pausar automação por 24h
- [ ] UI
- [ ] Card modo automático
- [ ] Card regra de umidade
- [ ] Card agenda complementar marcado como opcional
- [ ] Dados
- [ ] Validar faixa de valores da regra
- [ ] Salvar/recuperar regra localmente
- [ ] Navegação
- [ ] Entrada via aba e via atalho da Home
- [ ] Erros/Estados
- [ ] Feedback de salvar regra
- [ ] Estado sem conexão com ação de retry

### 4. Histórico
- [ ] Funcional
- [ ] Filtros: hoje, 7 dias, 30 dias
- [ ] Card resumo: consumo de água, horas de luz, média de umidade
- [ ] Timeline de eventos
- [ ] Gráfico simples como placeholder funcional
- [ ] UI
- [ ] Filtros claros e selecionáveis
- [ ] Timeline legível por data/hora
- [ ] Dados
- [ ] Estruturar agregações mínimas para resumo
- [ ] Suportar filtro vindo de toque na Home
- [ ] Navegação
- [ ] Abrir com filtro pré-aplicado quando vier da Home
- [ ] Erros/Estados
- [ ] Sem dados no período
- [ ] Erro de leitura histórico

### 5. Perfil
- [ ] Funcional
- [ ] Exibir card usuário
- [ ] Exibir card dispositivos
- [ ] Exibir preferências
- [ ] Exibir dados de sistema
- [ ] UI
- [ ] Organização em cards por seção
- [ ] Dados
- [ ] Carregar dados básicos de perfil/dispositivo
- [ ] Navegação
- [ ] Acessar edição de preferências
- [ ] Erros/Estados
- [ ] Tratar ausência de dispositivo vinculado

### 6. Onboarding
- [ ] Funcional
- [ ] Boas-vindas
- [ ] Busca BLE
- [ ] Configuração Wi-Fi
- [ ] Configuração da planta
- [ ] Finalização levando para Home
- [ ] UI
- [ ] Fluxo em etapas com progresso claro
- [ ] Ações primária/secundária conforme PRD
- [ ] Dados
- [ ] Capturar SSID/senha com validação mínima
- [ ] Capturar nome/tipo/ambiente da planta
- [ ] Navegação
- [ ] Fluxo A completo: boas-vindas -> BLE -> Wi-Fi -> Planta -> Home
- [ ] Erros/Estados
- [ ] Permissão Bluetooth negada
- [ ] Nenhum dispositivo encontrado
- [ ] Falha no envio Wi-Fi com retry

## Checklist Transversal (P0)
- [ ] `RF03` explicitamente fora do escopo nesta entrega
- [ ] Bottom Navigation fixa nas 5 abas principais
- [ ] Estados globais implementados em telas principais
- [ ] Regras de estado da planta aplicadas de forma consistente
- [ ] Evidências práticas dos 5 pilares OOP mapeadas no código por tela/fluxo

## Ordem de Implementação
1. `Home`
2. `Planta`
3. `Automação`
4. `Histórico`
5. `Perfil`
6. `Onboarding`

