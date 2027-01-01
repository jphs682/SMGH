# Levantamento inicial de requisitos

Este documento registra necessidades identificadas até o momento. Os itens são preliminares e deverão ser validados antes da implementação.

## 1. Necessidade principal

Permitir que um funcionário autorizado localize e consulte hidrômetros de uma localidade mesmo que não conheça pessoalmente a região.

## 2. Requisitos funcionais preliminares

| ID | Requisito | Situação |
|---|---|---|
| RF-01 | Importar ou cadastrar informações de hidrômetros. | A validar |
| RF-02 | Relacionar hidrômetro, ligação, associado e localidade. | A validar |
| RF-03 | Registrar e consultar as coordenadas geográficas do ponto de instalação vinculado à ligação, independentemente do hidrômetro instalado. | A validar |
| RF-04 | Exibir pontos de instalação e hidrômetros em mapa interativo. | Proposto |
| RF-05 | Consultar dados de um hidrômetro pelo mapa ou busca. | Proposto |
| RF-06 | Atualizar informações cadastrais durante visitas. | Proposto |
| RF-07 | Registrar manutenção e ocorrências. | Proposto |
| RF-08 | Manter histórico de alterações e atividades. | Proposto |
| RF-09 | Permitir consulta de dados previamente baixados sem internet, caso a necessidade de operação offline seja confirmada. | A estudar |
| RF-10 | Sincronizar alterações feitas offline, caso esse modo de operação seja necessário. | A estudar |
| RF-11 | Filtrar equipamentos por localidade e situação. | Proposto |
| RF-12 | Registrar, consultar e gerenciar fotografias relacionadas ao hidrômetro, ao ponto de instalação ou às atividades de campo, incluindo data, autoria e contexto do registro. | A validar |
| RF-13 | Gerenciar usuários, perfis, permissões e situação de acesso, permitindo que somente pessoas autorizadas consultem ou alterem informações conforme suas atribuições. | A validar |
| RF-14 | Registrar a substituição de um hidrômetro, relacionando o equipamento retirado ao instalado, com datas, motivo e responsável quando disponíveis, preservando o histórico e a localização da ligação. | A validar |
| RF-15 | Identificar possíveis cadastros duplicados durante importações e consultas, sinalizando-os para conferência antes de qualquer unificação ou exclusão. | A validar |

## 3. Requisitos não funcionais preliminares

- A interface deve ser utilizável em dispositivos móveis.
- O sistema deve considerar conectividade limitada em áreas rurais; a necessidade de funcionamento offline ainda será avaliada.
- O acesso deve exigir autenticação.
- As permissões devem limitar consultas e alterações conforme a função do usuário.
- Alterações relevantes devem manter registro de data, responsável e conteúdo alterado.
- Dados pessoais e fotografias devem ser protegidos e tratados conforme as autorizações institucionais e a legislação aplicável.
- O sistema deve permitir cópias de segurança e recuperação dos dados.

## 4. Questões que dependem do levantamento

1. Quais colunas existem no relatório gerencial?
2. O relatório apresenta um identificador único e estável para cada associado?
3. Como o sistema administrativo identifica uma ligação?
4. O número do hidrômetro é único? Ele pode mudar quando ocorre substituição?
5. Um associado pode possuir mais de uma ligação ou hidrômetro?
6. Como as localidades são identificadas e organizadas?
7. Existem endereços, referências ou descrições que ajudem a encontrar os equipamentos?
8. Qual é a frequência de atualização do relatório?
9. Quais informações podem ser corrigidas pelos funcionários de campo?
10. Quem poderá consultar, cadastrar e alterar os dados?
11. O sistema utilizado pelo SISAR permite exportar os dados em CSV ou Excel, além de PDF? Quais formatos estão efetivamente disponíveis e mediante quais autorizações?
12. Quais fotografias precisam ser registradas, em que situações e quem poderá visualizá-las?
13. Como ocorre, na prática, a substituição de hidrômetros e quais informações são registradas sobre o equipamento retirado e o novo?
14. Quais critérios ou identificadores podem ajudar a reconhecer cadastros duplicados? Quem deverá confirmar uma possível duplicidade?
15. Quais perfis de usuário e níveis de permissão são necessários?
16. Há locais ou atividades em que a falta de conexão impede o trabalho? Quais tarefas precisam funcionar sem internet?

## 5. Premissas e cuidados

- O relatório gerencial será uma fonte inicial, não necessariamente uma fonte atualizada em tempo real.
- A disponibilidade de exportação em PDF, CSV ou Excel deverá ser confirmada; nenhum formato além dos já observados deve ser presumido.
- A localização GPS deverá ser confirmada em campo e vinculada ao ponto de instalação/ligação; não deve ser inferida apenas a partir de endereço ou nome do associado.
- O identificador interno do SMGH não deve depender exclusivamente do número físico do hidrômetro, pois equipamentos podem ser substituídos.
- Possíveis duplicidades devem ser sinalizadas para análise, sem exclusão ou fusão automática.
- Fotografias e dados pessoais exigem finalidade definida, acesso controlado e autorização aplicável.
- Não armazenar relatórios reais ou dados pessoais no repositório.
- A utilização de dados e a implantação da ferramenta dependem das autorizações institucionais necessárias.

## 6. Próxima atividade

Obter, mediante autorização, uma cópia de exemplo do relatório gerencial, ocultar os dados pessoais e analisar os campos, a organização dos registros e a possibilidade de extração. Também deverão ser levantados os procedimentos de campo com os funcionários responsáveis, sem registrar dados pessoais ou operacionais reais na documentação pública.
