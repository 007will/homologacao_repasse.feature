# language: pt
Funcionalidade: Homologação de repasses judiciais com validação LGPD
  Como homologador de negócio (não técnico)
  Quero validar os critérios de aceitação em linguagem clara
  Para aprovar a liberação de repasses em conformidade com a LGPD

  Contexto:
    Dado que o homologador domina as regras de negócio dos repasses judiciais
    E não possui formação técnica em programação
    E o sistema FinCourt é crítico e movimenta valores de milhões ou bilhões

  Cenário: Aprovar repasse com dados pessoais mascarados na tela
    Dado que o homologador acessa a tela de detalhes do repasse
    Quando o sistema exibe o CPF do beneficiário
    Então o CPF deve aparecer mascarado (***.***.***-**)
    E deve haver botão "Revelar dado" com registro de auditoria
    E o homologador deve conseguir aprovar o repasse sem ver o dado completo

  Cenário: Bloquear repasse com dado pessoal sem base legal
    Dado que um repasse possui beneficiário sem base legal registrada
    Quando o homologador tenta aprovar o repasse
    Então o sistema deve bloquear a ação
    E deve exibir mensagem: "Repasse bloqueado: base legal ausente (LGPD Art. 7º)"
    E deve registrar a tentativa no log de auditoria

  Cenário: Validar retenção de dados após liquidação do repasse
    Dado que um repasse foi liquidado há mais de 5 anos
    Quando o processo de expurgo é executado
    Então os dados pessoais associados devem ser anonimizados
    E o histórico financeiro deve ser mantido para fins de auditoria
    E o homologador deve receber relatório de expurgo para conferência

  Cenário: Homologar critério BDD de forma colaborativa
    Dado que a squad de QA criou um cenário BDD para o repasse
    Quando o homologador revisa o cenário em linguagem Gherkin
    Então deve conseguir entender o critério sem conhecimento técnico
    E pode sugerir ajustes no quadro Kanban
    E a aprovação deve ser registrada no card do Trello
