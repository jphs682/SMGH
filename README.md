# SMGH — Sistema de Mapeamento e Gestão de Hidrômetros

O SMGH é uma proposta de solução digital para mapear, localizar e gerenciar hidrômetros das localidades atendidas pelo SISAR (Sistema Integrado de Saneamento Rural).

O objetivo inicial é apoiar as atividades de campo, permitindo que funcionários autorizados localizem equipamentos, consultem informações cadastrais e registrem atualizações e serviços, reduzindo a dependência do conhecimento individual sobre cada localidade.

> **Estado do projeto:** concepção e levantamento de requisitos. A arquitetura e as tecnologias ainda não foram definidas.

## Documentação

- [Visão geral](docs/visao-geral.md) — contexto, problema e proposta.
- [Levantamento de requisitos](docs/levantamento-de-requisitos.md) — necessidades identificadas e pontos a validar.
- [Arquitetura preliminar](docs/arquitetura.md) — componentes e princípios que serão estudados.
- [Modelo de dados preliminar](docs/modelo-de-dados.md) — entidades e relacionamentos a investigar.
- [Modelo de ameaças preliminar](docs/modelo-de-ameacas.md) — ativos, ameaças, riscos, proteções propostas, testes e decisões em aberto.
- [Mitigação de erros](docs/mitigacao-de-erros.md) — proposta a validar para prevenir, detectar e recuperar erros operacionais.
- [Roadmap](planejamento/roadmap.md) — etapas previstas para o projeto.

## Próximo passo

Após confirmar as autorizações, obter um exemplo anonimizado do relatório gerencial do sistema utilizado pelo SISAR e analisar sua estrutura. Verificar também se os dados podem ser exportados em PDF, CSV ou Excel. O relatório será usado para identificar os campos disponíveis e avaliar como iniciar a base cadastral do SMGH.

## Cuidados com os dados

Relatórios reais podem conter dados pessoais e informações operacionais. Não devem ser enviados ao repositório. Para estudos e testes, utilizar dados fictícios ou amostras devidamente anonimizadas, respeitando as autorizações institucionais e a legislação aplicável. Fotografias e demais anexos reais também não devem ser publicados no repositório.