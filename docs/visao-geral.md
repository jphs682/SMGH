# Visão geral do SMGH

## 1. Contexto

O projeto tem como objetivo desenvolver uma solução digital para mapear, localizar e gerenciar os hidrômetros instalados nas localidades atendidas pelo SISAR (Sistema Integrado de Saneamento Rural).

A proposta surgiu de uma necessidade operacional: um funcionário pode precisar atender uma localidade diferente daquela em que normalmente trabalha, seja para realizar uma manutenção, localizar um hidrômetro ou apoiar atividades relacionadas à leitura e ao faturamento.

Parte do conhecimento necessário para executar essas tarefas pode estar concentrada nos funcionários que conhecem a região. Quando há afastamentos, férias, substituições ou redistribuição de atividades, essa dependência pode dificultar a continuidade do serviço.

## 2. Problema

As informações cadastrais existentes não necessariamente permitem localizar fisicamente cada hidrômetro com facilidade. Além disso, os registros podem estar desatualizados e nem sempre existe uma localização geográfica precisa associada ao ponto de instalação.

O projeto pretende reduzir essas dificuldades organizando as informações e registrando a localização dos pontos de instalação em uma base consultável.

## 3. Proposta

Desenvolver uma aplicação com mapa geográfico interativo. Cada ligação poderá ter um ponto de instalação georreferenciado, cuja localização deverá ser confirmada em campo. O hidrômetro instalado será relacionado à ligação, permitindo preservar a localização de referência quando o equipamento for substituído.

Um funcionário autorizado poderá consultar os equipamentos de uma localidade, selecionar um ponto no mapa e visualizar os dados disponíveis. Durante uma visita, também poderá confirmar ou corrigir informações, registrar a localização e documentar atividades realizadas.

O conhecimento operacional passará a ser registrado de forma organizada, facilitando a continuidade do trabalho por outros funcionários.

## 4. Fonte inicial de dados

O SISAR dispõe de um sistema administrativo que mantém informações sobre associados e hidrômetros. Foi identificado que é possível solicitar um relatório gerencial com esses dados.

O formato disponível ainda precisa ser confirmado. O relatório poderá ser disponibilizado em PDF, e deverá ser verificado se também existe exportação em CSV ou Excel. Embora os dados possam conter informações desatualizadas, poderão ajudar a identificar os campos existentes e estruturar a primeira carga cadastral.

A importação automatizada ainda não está definida. Primeiro será necessário analisar, mediante autorização, um exemplo anonimizado do relatório, verificar sua organização e avaliar a qualidade dos dados.

## 5. Funcionalidades propostas

### 5.1. Cadastro e importação
- Analisar e importar dados de relatórios gerenciais.
- Cadastrar hidrômetros e relacioná-los aos respectivos associados e ligações.
- Identificar registros duplicados, ausentes ou inconsistentes, submetendo possíveis duplicidades à conferência.
- Preservar a origem e a data de atualização das informações.

### 5.2. Mapeamento geográfico
- Registrar coordenadas GPS do ponto de instalação vinculado à ligação.
- Manter a localização de referência da ligação quando houver substituição do hidrômetro.
- Visualizar pontos de instalação e equipamentos em mapa interativo.
- Filtrar equipamentos por localidade e situação.
- Consultar os dados do equipamento a partir do mapa.

### 5.3. Atualização em campo
- Confirmar se o hidrômetro encontrado corresponde ao cadastro.
- Confirmar ou corrigir a localização do ponto de instalação.
- Corrigir informações mediante permissão.
- Registrar fotografias e observações, quando necessário.
- Identificar divergências entre o cadastro e a situação encontrada.

### 5.4. Histórico de atividades e substituições
- Registrar manutenções e ocorrências.
- Identificar o funcionário responsável e a data.
- Descrever o serviço executado e o problema encontrado.
- Registrar substituições, relacionando o hidrômetro retirado ao instalado e preservando o histórico anterior.

### 5.5. Usuários e permissões
- Gerenciar usuários, perfis e permissões de acesso.
- Restringir consultas e alterações às atribuições autorizadas.
- Manter registro de alterações relevantes.

### 5.6. Operação sem conexão
Deverá ser estudada a necessidade de:
- Baixar previamente os dados de uma localidade.
- Consultar os cadastros sem conexão com a internet.
- Registrar visitas e alterações offline.
- Sincronizar os registros quando a conexão retornar.

A decisão sobre a necessidade de operação offline deverá ocorrer durante a modelagem e validação dos requisitos. Sua eventual implementação permanece prevista para a Etapa 5 do roadmap.

### 5.7. Possíveis evoluções
- Identificação por QR Code.
- Planejamento de rotas de visita.
- Distribuição de atividades entre funcionários.
- Relatórios por localidade e indicadores de atualização cadastral.

## 6. Princípios do projeto

- **Continuidade operacional:** informações importantes não devem depender exclusivamente da memória de um funcionário.
- **Qualidade cadastral:** alterações devem ter origem, data e responsável identificáveis.
- **Segurança:** cada usuário deve acessar somente os dados necessários à sua função.
- **Uso em campo:** a interface deve considerar celulares e condições de conectividade rural.
- **Privacidade:** relatórios, fotografias e dados pessoais devem ser utilizados somente com finalidade e autorização adequadas.
- **Evolução gradual:** decisões técnicas devem ser tomadas após o levantamento dos dados e das necessidades reais.

## 7. Situação atual

O projeto está na fase de concepção e levantamento de requisitos. Não há arquitetura definitiva nem implementação iniciada.

O próximo marco é analisar, mediante autorização, um exemplo anonimizado do relatório gerencial, identificar seus campos e compreender como os registros representam associados, ligações e hidrômetros, além de levantar as rotinas de campo.
