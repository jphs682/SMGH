# Levantamento inicial de requisitos

Este documento registra necessidades identificadas até o momento. Os itens são preliminares e deverão ser validados antes da implementação.

## 1. Necessidade principal

Permitir que um funcionário autorizado localize e consulte hidrômetros de uma localidade mesmo que não conheça pessoalmente a região.

## 2. Requisitos funcionais preliminares

| ID | Requisito | Situação |
|---|---|---|
| RF-01 | Importar ou cadastrar informações de hidrômetros. | A validar |
| RF-02 | Relacionar hidrômetro, ligação, associado e localidade. | A validar |
| RF-03 | Registrar coordenadas geográficas do hidrômetro. | Proposto |
| RF-04 | Exibir hidrômetros em mapa interativo. | Proposto |
| RF-05 | Consultar dados de um hidrômetro pelo mapa ou busca. | Proposto |
| RF-06 | Atualizar informações cadastrais durante visitas. | Proposto |
| RF-07 | Registrar manutenção e ocorrências. | Proposto |
| RF-08 | Manter histórico de alterações e atividades. | Proposto |
| RF-09 | Permitir consulta de dados previamente baixados sem internet. | A estudar |
| RF-10 | Sincronizar alterações feitas offline. | A estudar |
| RF-11 | Filtrar equipamentos por localidade e situação. | Proposto |

## 3. Requisitos não funcionais preliminares

- A interface deve ser utilizável em dispositivos móveis.
- O sistema deve considerar conectividade limitada em áreas rurais.
- O acesso deve exigir autenticação.
- As permissões devem limitar consultas e alterações conforme a função do usuário.
- Alterações relevantes devem manter registro de data, responsável e conteúdo alterado.
- Dados pessoais devem ser protegidos e tratados conforme as autorizações institucionais e a legislação aplicável.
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

## 5. Premissas e cuidados

- O relatório gerencial será uma fonte inicial, não necessariamente uma fonte atualizada em tempo real.
- A localização GPS deverá ser confirmada em campo; não deve ser inferida apenas a partir de endereço ou nome do associado.
- O identificador interno do SMGH não deve depender exclusivamente do número físico do hidrômetro, pois equipamentos podem ser substituídos.
- Não armazenar relatórios reais ou dados pessoais no repositório.
- A utilização de dados e a implantação da ferramenta dependem das autorizações institucionais necessárias.

## 6. Próxima atividade

Obter uma cópia de exemplo do relatório gerencial, ocultar os dados pessoais e analisar os campos, a organização das páginas e a possibilidade de extração dos registros.
