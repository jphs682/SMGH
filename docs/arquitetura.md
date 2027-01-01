# Arquitetura preliminar

## Estado

Este documento apresenta possibilidades para investigação. Não representa uma arquitetura aprovada ou uma escolha definitiva de tecnologias.

## 1. Componentes conceituais

### Aplicação de campo
Interface utilizada em celulares para:
- Consultar hidrômetros e pontos de instalação em mapa e lista.
- Pesquisar cadastros.
- Visualizar informações do equipamento e da ligação.
- Registrar localização, fotografias, observações e atividades.
- Consultar dados previamente sincronizados, caso a necessidade de operação offline seja confirmada.

### API
Camada responsável por:
- Autenticação e autorização.
- Consulta e atualização dos cadastros.
- Registro do histórico.
- Recebimento de dados importados.
- Gerenciamento de referências a fotografias e anexos.
- Sincronização entre dispositivos e servidor, caso exista operação offline.

### Banco de dados
Armazenará os cadastros, relacionamentos, pontos de instalação e coordenadas, usuários, permissões e histórico. Deverá permitir relacionar substituições de hidrômetros sem perder o histórico dos equipamentos anteriores.

### Painel administrativo
Interface para administração dos cadastros, importações, usuários, localidades e relatórios, incluindo a análise de possíveis registros duplicados.

## 2. Tecnologias a avaliar

- **PostgreSQL:** possível banco de dados principal.
- **PostGIS:** extensão geográfica do PostgreSQL para armazenar coordenadas e executar consultas espaciais.
- **API:** tecnologia a escolher após a definição dos requisitos.
- **Aplicação móvel ou web progressiva:** avaliar compatibilidade com GPS, armazenamento local e sincronização offline.
- **Biblioteca ou serviço de mapas:** avaliar cobertura, custos, licenças e funcionamento com mapas previamente armazenados.

## 3. Fluxo conceitual

1. Um relatório gerencial autorizado é obtido e analisado.
2. Os registros são tratados e importados para uma base própria.
3. As ligações e os hidrômetros são associados às informações cadastrais disponíveis.
4. Durante uma visita, o funcionário confirma o ponto de instalação e registra suas coordenadas.
5. O aplicativo envia atualizações, atividades e referências a fotografias à API.
6. O sistema registra o histórico e disponibiliza os dados atualizados aos usuários autorizados.
7. Quando aplicável, alterações realizadas sem conexão são sincronizadas posteriormente.

## 4. Pontos técnicos a investigar

- Extração de tabelas de PDF e tratamento de dados inconsistentes; verificar também a disponibilidade de exportação CSV ou Excel.
- Estratégia para identificar registros e evitar duplicidades.
- Armazenamento de coordenadas e precisão do GPS, mantendo a localização associada ao ponto de instalação.
- Estratégia de sincronização offline e resolução de conflitos, caso a operação offline seja confirmada como necessária.
- Armazenamento, acesso, finalidade e retenção de fotografias.
- Autenticação, autorização, gestão de perfis e auditoria.
- Hospedagem, backups, monitoramento e custos operacionais.
- Licenciamento e origem dos dados cartográficos.

## 5. Diagrama conceitual

```text
Relatório gerencial autorizado
        |
        v
Tratamento e importação
        |
        v
Banco de dados geográfico <------> API
        |                            |
        |                      Aplicação de campo
        |                            |
        v                       GPS, mapa e fotos
Painel administrativo                |
        |                      Registros de campo
        |                            |
        +---------------------- Histórico
                                     |
                              Sincronização
                         (se operação offline
                              for necessária)
```

A arquitetura deverá ser revisada após a análise do relatório e a validação dos requisitos de campo. A presença de componentes de sincronização neste desenho é conceitual e não representa decisão de implementar operação offline.
