# Arquitetura preliminar

## Estado

Este documento apresenta possibilidades para investigação. Não representa uma arquitetura aprovada ou uma escolha definitiva de tecnologias.

## 1. Componentes conceituais

### Aplicação de campo
Interface utilizada em celulares para:
- Consultar hidrômetros em mapa e lista.
- Pesquisar cadastros.
- Visualizar informações do equipamento.
- Registrar localização, observações e atividades.
- Consultar dados previamente sincronizados.

### API
Camada responsável por:
- Autenticação e autorização.
- Consulta e atualização dos cadastros.
- Registro do histórico.
- Recebimento de dados importados.
- Sincronização entre dispositivos e servidor.

### Banco de dados
Armazenará os cadastros, relacionamentos, coordenadas, usuários, permissões e histórico.

### Painel administrativo
Interface para administração dos cadastros, importações, usuários, localidades e relatórios.

## 2. Tecnologias a avaliar

- **PostgreSQL:** possível banco de dados principal.
- **PostGIS:** extensão geográfica do PostgreSQL para armazenar coordenadas e executar consultas espaciais.
- **API:** tecnologia a escolher após a definição dos requisitos.
- **Aplicação móvel ou web progressiva:** avaliar compatibilidade com GPS, armazenamento local e sincronização offline.
- **Biblioteca ou serviço de mapas:** avaliar cobertura, custos, licenças e funcionamento com mapas previamente armazenados.

## 3. Fluxo conceitual

1. Um relatório gerencial autorizado é obtido e analisado.
2. Os registros são tratados e importados para uma base própria.
3. Os hidrômetros são associados às informações cadastrais disponíveis.
4. Durante uma visita, o funcionário confirma o equipamento e registra suas coordenadas.
5. O aplicativo envia as atualizações à API.
6. O sistema registra o histórico e disponibiliza os dados atualizados aos usuários autorizados.

## 4. Pontos técnicos a investigar

- Extração de tabelas de PDF e tratamento de dados inconsistentes.
- Estratégia para identificar registros e evitar duplicidades.
- Armazenamento de coordenadas e precisão do GPS.
- Estratégia de sincronização offline e resolução de conflitos.
- Armazenamento e acesso a fotografias.
- Autenticação, autorização e auditoria.
- Hospedagem, backups, monitoramento e custos operacionais.
- Licenciamento e origem dos dados cartográficos.

## 5. Diagrama conceitual

```text
Relatório gerencial
        |
        v
Tratamento e importação
        |
        v
Banco de dados geográfico <------> API
        |                            |
        |                      Aplicação de campo
        |                            |
        v                            v
Painel administrativo          GPS e mapa
                                     |
                              Registros de campo
                                     |
                                Sincronização
```

A arquitetura deverá ser revisada após a análise do relatório e a validação dos requisitos de campo.
