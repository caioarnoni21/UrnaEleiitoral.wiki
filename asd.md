```mermaidflowchart TD
  %% Diagrama de Atividades: Gerenciar Eleição

  start([Início])
  login[Administrador realiza login]
  valida[Validar credenciais]
  criar[Selecionar opção "Criar nova eleição"]
  definir[Definir parâmetros da eleição\n(período, cargos, regras, tipo de voto)]
  cadastrar[Cadastrar candidatos e chapas]
  verificar[Verificar documentação dos candidatos]
  corrigirDocs[Solicitar correção de documentos, se necessário]
  configurar[Configurar seções eleitorais e urnas]
  publicar[Publicar edital e calendário]
  abrir[Autorizar início da votação]
  acompanhar[Monitorar andamento e incidentes]
  encerrar[Encerrar votação]
  apurar[Apurar votos e gerar resultados]
  recursos[Analisar recursos ou impugnações]
  homologar[Homologar resultado final]
  divulgar[Divulgar resultado oficial]
  arquivar[Arquivar e encerrar eleição]
  fim([Fim])

  %% Fluxos principais
  start --> login --> valida --> criar
  criar --> definir --> cadastrar --> verificar
  verificar -->|Documentos pendentes| corrigirDocs --> verificar
  verificar -->|Tudo certo| configurar --> publicar --> abrir
  abrir --> acompanhar --> encerrar --> apurar --> recursos
  recursos --> homologar --> divulgar --> arquivar --> fim```