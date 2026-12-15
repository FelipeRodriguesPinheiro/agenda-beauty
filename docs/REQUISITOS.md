# Agenda Beauty

Sistema web de gerenciamento de agendamentos para profissionais da área da beleza.

## 1. Visão geral

O Agenda Beauty é um sistema web responsivo desenvolvido inicialmente para atender às necessidades de uma profissional da área da beleza.

O objetivo é facilitar o gerenciamento de serviços, clientes, horários, agendamentos, cancelamentos e pagamentos.

A primeira versão será desenvolvida considerando uma única profissional, mas a estrutura do sistema deverá permitir uma futura expansão para várias profissionais independentes.

## 2. Objetivos do sistema

- Facilitar o gerenciamento da agenda profissional.
- Permitir que clientes consultem serviços e horários disponíveis.
- Automatizar a confirmação de agendamentos.
- Organizar informações de clientes.
- Controlar pagamentos e valores pendentes.
- Facilitar cancelamentos e remarcações.
- Manter o histórico de atendimentos e movimentações financeiras.
- Garantir diferentes níveis de acesso conforme o perfil do usuário.

## 3. Usuários do sistema

O sistema terá dois tipos principais de usuários: profissional e cliente.

### 3.1. Profissional

Responsável pelo gerenciamento do sistema, podendo:

- Cadastrar e editar serviços.
- Gerenciar horários disponíveis.
- Consultar e administrar agendamentos.
- Cadastrar e consultar clientes.
- Registrar pagamentos e descontos.
- Cancelar agendamentos e propor remarcações.
- Consultar histórico de atendimentos.
- Gerenciar informações de sua atividade profissional.

Na primeira versão, a conta profissional será criada e autorizada de forma controlada, não sendo permitido que qualquer pessoa obtenha acesso administrativo apenas selecionando esse perfil durante um cadastro público.

### 3.2. Cliente

Poderá:

- Consultar serviços, preços e duração.
- Consultar horários disponíveis.
- Realizar agendamentos.
- Consultar seus próprios agendamentos.
- Solicitar cancelamentos.
- Receber informações e atualizações sobre seus agendamentos.

A cliente poderá criar uma conta própria ou realizar agendamentos sem precisar criar uma conta.

## 4. Requisitos funcionais

### RF01 — Gerenciamento de serviços

O sistema deverá permitir que a profissional:

- Cadastre serviços.
- Edite informações dos serviços.
- Altere preços e duração.
- Desative serviços que não deseja mais oferecer.

Cada serviço deverá possuir, no mínimo:

- Nome.
- Preço.
- Duração.

### RF02 — Gerenciamento de disponibilidade

O sistema deverá permitir que a profissional controle livremente sua disponibilidade.

A profissional poderá:

- Definir dias disponíveis e indisponíveis.
- Abrir ou bloquear dias inteiros.
- Abrir ou bloquear intervalos específicos.
- Adicionar horários extras.
- Alterar sua disponibilidade a qualquer momento.
- Criar exceções para datas específicas.
- Selecionar vários dias e aplicar a mesma configuração de horários.
- Selecionar um intervalo de datas e aplicar uma configuração aos dias desse período.
- Selecionar determinados dias da semana e repetir uma configuração durante um período definido.

O sistema deverá permitir que a profissional configure vários dias de uma só vez, evitando a necessidade de repetir manualmente a mesma operação em cada data.

O sistema deverá considerar a duração dos serviços, os agendamentos existentes e os bloqueios de horário.

### RF03 — Agendamento de serviços

O sistema deverá permitir que clientes:

- Escolham um serviço.
- Consultem datas e horários disponíveis.
- Selecionem um horário.
- Informem seus dados.
- Confirmem o agendamento.

Os agendamentos serão confirmados automaticamente após a validação e reserva do horário pelo sistema.

O sistema deverá impedir que duas clientes reservem o mesmo horário de forma simultânea.

### RF04 — Gerenciamento de clientes

O sistema deverá permitir o registro e a consulta de informações das clientes.

O agendamento poderá ser realizado com conta ou sem conta.

O sistema deverá garantir que cada cliente tenha acesso somente aos seus próprios agendamentos e informações.

### RF05 — Gerenciamento de agendamentos

A profissional deverá conseguir:

- Consultar agendamentos.
- Visualizar informações do atendimento.
- Cancelar agendamentos.
- Propor remarcações.
- Marcar atendimentos como concluídos.
- Registrar quando uma cliente não comparecer.

### RF06 — Autenticação e gerenciamento de contas

O sistema deverá permitir a autenticação de usuários por meio de suas credenciais.

Deverá existir diferenciação entre os perfis de profissional e cliente.

O sistema deverá:

- Permitir que clientes criem suas próprias contas.
- Permitir que a conta profissional seja criada e autorizada de forma controlada.
- Identificar automaticamente o perfil do usuário durante o login.
- Direcionar cada usuário para a área correspondente ao seu perfil.
- Impedir que clientes acessem funcionalidades administrativas.
- Proteger as funcionalidades da profissional contra acessos não autorizados.

### RF07 — Cancelamento pela cliente

O sistema deverá permitir que a profissional configure um prazo mínimo de antecedência para cancelamentos realizados diretamente pela cliente.

Dentro do prazo permitido, a cliente poderá cancelar o agendamento pelo sistema.

Após o prazo limite, a cliente deverá ser direcionada ao WhatsApp da profissional para conversar sobre o cancelamento.

O simples direcionamento ao WhatsApp não deverá cancelar o agendamento nem liberar o horário automaticamente.

Caso o cancelamento seja concretizado pelo WhatsApp, a profissional deverá registrá-lo no Agenda Beauty. Após esse registro, o sistema deverá cancelar o agendamento e liberar automaticamente o horário.

### RF08 — Cancelamento pela profissional

A profissional poderá cancelar qualquer agendamento quando necessário.

O sistema deverá registrar o cancelamento e atualizar a disponibilidade do horário.

### RF09 — Remarcação de agendamentos

A profissional poderá propor novas datas e horários para uma cliente.

A cliente poderá:

- Aceitar uma das alternativas propostas.
- Rejeitar todas as alternativas e conversar com a profissional pelo WhatsApp.

A cliente não deverá ser obrigada a aceitar uma alternativa.

O sistema deverá registrar o histórico das propostas e decisões.

### RF10 — Controle financeiro

O sistema deverá permitir que a profissional registre:

- Valor original do serviço.
- Descontos ou ajustes.
- Valor final combinado.
- Valores recebidos.
- Saldo restante.
- Histórico de pagamentos.
- Observações internas.

O sistema deverá permitir pagamentos totais ou parciais.

### RF11 — Acordos de pagamento

O sistema deverá permitir o registro de acordos de pagamento de duas formas:

1. Parcelas com valores e datas de vencimento individuais.
2. Controle simples dos valores recebidos e do saldo restante.

O formato deverá ser escolhido conforme o acordo realizado entre a profissional e a cliente.

### RF12 — Comunicação

O sistema deverá permitir a comunicação relacionada aos agendamentos por meio do próprio sistema e do WhatsApp.

A integração automatizada com o WhatsApp poderá ser considerada em versões futuras.

## 5. Regras de negócio

### RN01 — Alteração de serviços

Alterações no preço ou na duração de um serviço não deverão modificar agendamentos já confirmados.

Cada agendamento deverá preservar o preço e a duração acordados no momento da confirmação.

### RN02 — Preço negociado

A profissional poderá definir um valor especial para um atendimento específico sem alterar o preço padrão do serviço.

O valor negociado deverá ser considerado o valor final daquele atendimento.

### RN03 — Cálculo de valores pendentes

O saldo pendente deverá ser calculado considerando o valor final combinado, e não necessariamente o preço original do serviço.

Exemplo:

- Preço original: R$ 150,00.
- Valor negociado: R$ 120,00.
- Valor recebido: R$ 120,00.
- Saldo pendente: R$ 0,00.

Se a cliente pagar apenas R$ 60,00, o saldo pendente será de R$ 60,00.

### RN04 — Disponibilidade

Um horário somente poderá ser oferecido quando estiver dentro da disponibilidade da profissional, não estiver bloqueado e não possuir outro agendamento conflitante.

### RN05 — Conflitos de agenda

O sistema não poderá permitir agendamentos sobrepostos para a mesma profissional.

Alterações de disponibilidade que entrem em conflito com agendamentos existentes deverão ser identificadas e comunicadas à profissional.

O sistema não deverá cancelar agendamentos automaticamente nesses casos.

### RN06 — Alterações de disponibilidade em lote

As alterações de disponibilidade em lote deverão permitir aplicar configurações a vários dias, intervalos de datas ou dias específicos da semana.

O sistema deverá identificar conflitos com agendamentos existentes e respeitar exceções específicas já configuradas.

Nenhum agendamento existente deverá ser cancelado ou removido silenciosamente em decorrência de uma alteração em lote.

### RN07 — Confirmação automática

Quando uma cliente selecionar um horário disponível e o sistema validar a reserva, o agendamento deverá ser confirmado automaticamente.

### RN08 — Cancelamento fora do prazo

Quando a cliente solicitar cancelamento fora do prazo permitido, deverá ser direcionada ao WhatsApp.

O agendamento continuará confirmado até que a profissional registre o cancelamento no sistema.

### RN09 — Liberação de horários

Após o cancelamento ser registrado no sistema, o horário deverá voltar a ficar disponível automaticamente, desde que não exista outro bloqueio ou agendamento conflitante.

### RN10 — Histórico

O sistema deverá preservar o histórico de agendamentos, cancelamentos e remarcações, incluindo informações sobre quem iniciou a alteração e quando ela ocorreu.

### RN11 — Status dos agendamentos

O sistema deverá diferenciar situações como:

- Confirmado.
- Cancelado.
- Concluído.
- Não compareceu.

Um atendimento concluído não deverá ser considerado automaticamente como pago.

### RN12 — Controle de acesso

O sistema deverá controlar as permissões de acordo com o perfil do usuário.

Apenas usuários autorizados com perfil profissional poderão acessar as funcionalidades administrativas.

A identificação do perfil e a validação das permissões deverão ser realizadas pelo backend, não dependendo apenas de informações apresentadas na interface.

### RN13 — Acesso às informações

Clientes deverão consultar somente seus próprios dados e agendamentos.

A profissional deverá ter acesso às informações necessárias para administrar sua agenda e seus atendimentos.

### RN14 — Expansão futura

Embora a primeira versão atenda uma única profissional, a estrutura deverá permitir a inclusão futura de várias profissionais, mantendo os dados e agendamentos de cada uma separados.

## 6. Requisitos não funcionais

### RNF01 — Responsividade

O sistema deverá funcionar adequadamente em computadores, tablets e celulares.

### RNF02 — Segurança

O sistema deverá proteger os dados das clientes e restringir o acesso conforme o tipo de usuário.

### RNF03 — Integridade dos dados

O sistema deverá evitar inconsistências em agendamentos, pagamentos e disponibilidade.

### RNF04 — Manutenibilidade

O código deverá ser organizado em módulos, facilitando correções, manutenção e futuras expansões.

### RNF05 — Testabilidade

As principais regras de negócio deverão possuir testes automatizados.

## 7. Tecnologias escolhidas

| Camada | Tecnologia |
|---|---|
| Backend | Python + FastAPI |
| Banco de dados | PostgreSQL |
| Frontend | HTML, CSS e JavaScript |
| Testes | pytest |
| Versionamento | Git + GitHub |

## 8. Funcionalidades futuras

As funcionalidades abaixo poderão ser avaliadas após a primeira versão:

- Cadastro de várias profissionais.
- Páginas públicas individuais para cada profissional.
- Processo de cadastro e autorização de novas profissionais.
- Integração automatizada com WhatsApp Business.
- Lembretes automáticos de agendamentos.
- Integração com pagamentos online.
- Relatórios financeiros avançados.
- Recursos adicionais de gestão profissional.

## 9. Decisões pendentes

Algumas regras ainda precisarão ser definidas antes ou durante o planejamento técnico:

- Quais dados serão obrigatórios para agendamento sem conta.
- Como identificar clientes que retornam sem possuir conta.
- Por quanto tempo uma proposta de remarcação ficará válida.
- O que acontece com o agendamento original enquanto uma proposta de remarcação aguarda resposta.
- Como serão tratados reembolsos e valores pagos quando houver cancelamento.
- Quais notificações serão enviadas e em quais situações.
- Como serão tratados os registros de faltas e eventuais consequências.

---

**Status do documento:** primeira versão consolidada dos requisitos do Agenda Beauty.