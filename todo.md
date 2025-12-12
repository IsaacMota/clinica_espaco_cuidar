# Clínica da Católica - Lista de Tarefas

## Configuração Base
- [x] Mudar "Dialogus" para "Clínica da Católica" em todos os componentes
- [x] Configurar Firebase (auth + firestore)
- [x] Criar AuthContext funcional

## Autenticação
- [x] Implementar login com email/senha (ClientLogin)
- [x] Implementar criar conta (ClientLogin)
- [x] Implementar login com email/senha (InternLogin)
- [x] Implementar criar conta (InternLogin)
- [x] Implementar login com email/senha (SupervisorLogin)
- [x] Implementar criar conta (SupervisorLogin)
- [x] Implementar logout em todos os perfis

## Telas do Cliente
- [x] ClientHome - Dashboard funcional
- [x] BookAppointment - Agendar consulta (salvar no Firestore)
- [x] MyAppointments - Listar agendamentos (ler do Firestore)
- [x] Activities - Atividades do cliente
- [x] SessionHistory - Histórico de sessões
- [x] ClientProfile - Perfil editável
- [x] Notifications - Notificações

## Telas do Estagiário
- [x] InternHome - Dashboard funcional
- [x] MyClients - Listar clientes (ler do Firestore)
- [x] ClientDetails - Detalhes do cliente
- [x] FormsList - Listar formulários
- [x] FormFilling - Preencher formulário (salvar no Firestore)
- [x] Supervisions - Listar supervisões
- [x] InternProfile - Perfil editável

## Telas do Supervisor
- [x] SupervisorDashboard - Dashboard com estatísticas
- [x] SupervisedInterns - Listar estagiários
- [x] InternDetails - Detalhes do estagiário
- [x] SupervisorClients - Listar todos os clientes
- [x] FormReview - Revisar formulários
- [x] SupervisorSupervisions - Gerenciar supervisões
- [x] SupervisorProfile - Perfil editável

## Finalização
- [x] Testar todas as funcionalidades
- [x] Corrigir bugs
- [x] Criar documentação
- [x] Empacotar projeto


## Correções Solicitadas (07/12/2025)
- [x] Cadastro deve salvar nome do usuário no Firestore
- [x] Dashboard deve exibir nome real do usuário logado (não "Pedro Almeida")
- [x] Foto do avatar deve ser gerada com base no ID do usuário
- [x] Funcionalidade "Novo Cliente" deve funcionar corretamente
- [x] Dados de demo só devem aparecer em modo demonstração
- [x] Cada perfil deve ser único baseado no usuário autenticado


## Novas Funcionalidades Solicitadas (07/12/2025)

### Gestão de Clientes (Estagiário e Supervisor)
- [ ] Botão "Adicionar Cliente" com duas opções:
  - [ ] Conectar Cliente Existente (pesquisar por email/CPF)
  - [ ] Cadastro Manual / Novo Cliente

### Área do Cliente
- [ ] Remover botão "Nova Sessão" dos agendamentos
- [ ] Adicionar campo para link de reunião online
- [ ] Adicionar opção Presencial/Online para cada sessão
- [ ] Criar módulo "Acompanhamento e Presenças do Paciente"
- [ ] Adicionar ferramenta "Diário de Emoções"
- [ ] Mostrar indicadores no histórico (sessões, faltas, meses, minutos)

### Área do Estagiário
- [ ] Dashboard: próximos atendimentos, tarefas, calendário
- [ ] Mover gestão de agendamentos para aba específica
- [ ] Botão "Marcar nova sessão" (apenas estagiário)
- [ ] Status do paciente: Ativo/Desligado
- [ ] Aba de presenças/faltas nos detalhes do cliente
- [ ] Botões Presença/Falta/Registrar Atendimento no histórico
- [ ] Manter apenas Anamnese e Prontuário do Cliente
- [ ] Remover Escalas, Inventários, Testes
- [ ] Campo de horário entrada/saída no perfil
- [ ] Exibir carga horária total acumulada

### Área do Supervisor
- [ ] Remover edição de formulários (apenas visualização)
- [ ] Adicionar funcionalidade "Adicionar Cliente"
