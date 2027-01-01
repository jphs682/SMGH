# Visão geral do SMGH

## 1. Contexto

O projeto tem como objetivo desenvolver uma solução digital para mapear, localizar e gerenciar os hidrômetros instalados nas localidades atendidas pelo SISAR (Sistema Integrado de Saneamento Rural).

A proposta surgiu de uma necessidade operacional: um funcionário pode precisar atender uma localidade diferente daquela em que normalmente trabalha, seja para realizar uma manutenção, localizar um hidrômetro ou apoiar atividades relacionadas à leitura e ao faturamento.

Parte do conhecimento necessário para executar essas tarefas pode estar concentrada nos funcionários que conhecem a região. Quando há afastamentos, férias, substituições ou redistribuição de atividades, essa dependência pode dificultar a continuidade do serviço.

## 2. Problema

As informações cadastrais existentes não necessariamente permitem localizar fisicamente cada hidrômetro com facilidade. Além disso, os registros podem estar desatualizados e nem sempre existe uma localização geográfica precisa associada ao equipamento.

O projeto pretende reduzir essas dificuldades organizando as informações e registrando a localização dos hidrômetros em uma base consultável.

## 3. Proposta

Desenvolver uma aplicação com mapa geográfico interativo. Cada hidrômetro terá um cadastro associado às informações disponíveis e, quando confirmado em campo, às suas coordenadas geográficas.

Um funcionário autorizado poderá consultar os equipamentos de uma localidade, selecionar um ponto no mapa e visualizar os dados disponíveis. Durante uma visita, também poderá confirmar ou corrigir informações, registrar a localização e documentar atividades realizadas.

O conhecimento operacional passará a ser registrado de forma organizada, facilitando a continuidade do trabalho por outros funcionários.

## 4. Fonte inicial de dados

O SISAR dispõe de um sistema administrativo que mantém informações sobre associados e hidrômetros. Foi identificado que é possível solicitar um relatório gerencial com esses dados.

Esse relatório costuma ser disponibilizado em PDF, formato que será utilizado como ponto de partida para a análise. Embora possa conter informações desatualizadas, poderá ajudar a identificar os campos existentes e estruturar a primeira carga cadastral.

A importação automatizada ainda não está definida. Primeiro será necessário analisar um exemplo do relatório, verificar sua organização e avaliar a qualidade dos dados.

## 5. Funcionalidades propostas

### 5.1. Cadastro e importação
- Analisar e importar dados de relatórios gerenciais.
- Cadastrar hidrômetros e relacioná-los aos respectivos associados e ligações.
- Identificar registros duplicados, ausentes ou inconsistentes.
- Preservar a origem e a data de atualização das informações.

### 5.2. Mapeamento geográfico
- Registrar coordenadas GPS dos hidrômetros.
- Visualizar os equipamentos em mapa interativo.
- Filtrar equipamentos por localidade e situação.
- Consultar os dados do equipamento a partir do mapa.

### 5.3. Atualização em campo
- Confirmar se o hidrômetro encontrado corresponde ao cadastro.
- Atualizar a localização geográfica.
- Corrigir informações mediante permissão.
- Registrar fotografias e observações, quando necessário.
- Identificar divergências entre o cadastro e a situação encontrada.

### 5.4. Histórico de atividades
- Registrar manutenções e ocorrências.
- Identificar o funcionário responsável e a data.
- Descrever o serviço executado e o problema encontrado.
- Registrar substituições de hidrômetros sem perder o histórico anterior.

### 5.5. Operação sem conexão
Deverá ser estudada a possibilidade de:
- Baixar previamente os dados de uma localidade.
- Consultar os cadastros sem conexão com a internet.
- Registrar visitas e alterações offline.
- Sincronizar os registros quando a conexão retornar.

### 5.6. Possíveis evoluções
- Identificação por QR Code.
- Planejamento de rotas de visita.
- Distribuição de atividades entre funcionários.
- Relatórios por localidade e indicadores de atualização cadastral.

## 6. Princípios do projeto

- **Continuidade operacional:** informações importantes não devem depender exclusivamente da memória de um funcionário.
- **Qualidade cadastral:** alterações devem ter origem, data e responsável identificáveis.
- **Segurança:** cada usuário deve acessar somente os dados necessários à sua função.
- **Uso em campo:** a interface deve considerar celulares e condições de conectividade rural.
- **Evolução gradual:** decisões técnicas devem ser tomadas após o levantamento dos dados e das necessidades reais.

## 7. Situação atual

O projeto está na fase de concepção e levantamento de requisitos. Não há arquitetura definitiva nem implementação iniciada.

O próximo marco é analisar um exemplo anonimizado do relatório gerencial, identificar seus campos e compreender como os registros representam associados, ligações e hidrômetros.
