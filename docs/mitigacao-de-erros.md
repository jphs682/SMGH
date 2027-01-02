# Mitigação de erros — proposta preliminar

## Estado

Proposta **a validar** durante o levantamento de requisitos. As regras, os limites e os comportamentos descritos abaixo não estão implementados nem representam decisões técnicas definitivas. Devem ser ajustados após a observação das rotinas, a validação com os funcionários e a definição das necessidades do SMGH.

Este documento trata de prevenção, detecção e recuperação de erros operacionais. Para riscos de segurança, privacidade e proteção de dados, consultar também o [modelo de ameaças](modelo-de-ameacas.md). Os requisitos funcionais relacionados estão no [levantamento de requisitos](levantamento-de-requisitos.md).

## 1. Preenchimento e validação

- Identificar quais campos são obrigatórios em cada operação. Impedir o salvamento quando faltar informação essencial e explicar claramente o que precisa ser corrigido.
- Validar formatos e limites dos campos, como datas, números, coordenadas e identificadores. A validação deve orientar o usuário sem rejeitar formatos legítimos ainda não conhecidos.
- Sempre que houver valores recorrentes, oferecer listas controladas para **rua**, **fabricante** e **tipo de serviço**, evitando variações de escrita. Prever uma forma autorizada de sugerir ou cadastrar uma opção ainda não existente.
- Antes de concluir um cadastro ou importação, avisar sobre possível duplicidade de **inscrição** ou de **número de hidrômetro**. A correspondência deve ser apresentada para conferência; não excluir nem unir registros automaticamente.
- Ao capturar GPS, apresentar a precisão informada pelo dispositivo. Se o ponto estiver distante da posição esperada ou de uma referência já cadastrada, solicitar confirmação explícita e permitir corrigir a posição. O limite de distância e a precisão mínima aceitável permanecem **a validar**.
- Antes de registrar um serviço, pedir que o funcionário confira se o hidrômetro selecionado corresponde ao equipamento encontrado no local. Mostrar identificadores suficientes para essa conferência, sem depender apenas da posição no mapa.

## 2. Importação de dados

Antes de confirmar um lote, apresentar uma prévia separando:
- registros novos;
- registros que serão alterados;
- possíveis duplicados;
- registros incompletos ou inválidos.

A prévia deve permitir consultar os motivos pelos quais cada registro foi classificado e revisar os itens que não podem ser importados. Antes da confirmação, exibir o total de registros do arquivo e os totais de cada categoria, para que o operador possa conferir se os números fazem sentido.

A operação deverá identificar o lote importado e manter informação suficiente para desfazê-lo. **Desfazer um lote não pode apagar edições feitas posteriormente por funcionários.** A proposta é reverter somente os efeitos da importação que ainda não tenham sido modificados depois dela; quando houver alterações posteriores dependentes do dado importado, o sistema deverá sinalizar o caso para revisão, em vez de sobrescrever ou remover silenciosamente. A regra detalhada de reversão permanece **a validar**.

Para ameaças associadas a arquivos maliciosos e importações que apagam correções, consultar A-06 e A-08 no [modelo de ameaças](modelo-de-ameacas.md).

## 3. Sincronização e pendências

Caso a necessidade de operação offline seja confirmada — conforme RF-09 e RF-10 do [levantamento de requisitos](levantamento-de-requisitos.md) — considerar os seguintes comportamentos:

- Cada operação criada no aparelho deve receber um identificador único, preservado em novas tentativas de envio, para evitar que uma repetição gere registros duplicados.
- Manter cada item na fila local até o servidor confirmar que recebeu e registrou a operação. Uma tentativa de envio ou uma resposta incerta não deve ser tratada como confirmação.
- Exibir na tela a quantidade e a situação das operações pendentes, enviando, confirmadas ou com erro, com orientação para o usuário sobre o que fazer.
- Se duas alterações incompatíveis forem feitas no mesmo registro, mostrar o conflito e as informações necessárias para análise. Não sobrescrever uma alteração em silêncio nem descartar uma das versões automaticamente.

A estratégia de resolução de conflitos e os estados exibidos ao usuário ainda precisam ser validados. Para o risco de conflito, consultar A-09 no [modelo de ameaças](modelo-de-ameacas.md).

## 4. Recuperação e histórico

- Manter histórico das alterações relevantes com **autor, data, valor antigo e valor novo**, conforme as permissões de acesso.
- Preferir desativar ou marcar um cadastro como inativo em vez de apagá-lo, preservando o histórico e as relações. A exclusão definitiva deve ocorrer somente quando for exigida e autorizada, observando as regras aplicáveis de retenção e proteção de dados.
- Prever cópias de segurança e realizar testes periódicos de restauração em ambiente separado. O teste deve confirmar que os dados podem ser recuperados e que o resultado corresponde ao esperado.
- Definir responsáveis, frequência, retenção e procedimento de recuperação após o levantamento. Esses parâmetros permanecem **a validar**.

Os princípios de histórico, controle de acesso e recuperação complementam os requisitos não funcionais do [levantamento de requisitos](levantamento-de-requisitos.md) e os riscos A-04, A-10 e A-11 do [modelo de ameaças](modelo-de-ameacas.md), sem substituir suas medidas de segurança.

## 5. Fotografias

Como ponto de partida para avaliação, considerar a compressão no próprio celular antes do envio:
- lado maior da imagem: **1600 px**;
- formato: **JPEG**;
- qualidade: **75%**.

Esses valores são apenas uma hipótese inicial. A legibilidade das imagens deverá ser testada em situações reais de uso (por exemplo, leitura de identificação do hidrômetro e visualização de detalhes relevantes), usando imagens de teste e sem publicar fotografias reais no repositório. Se a compressão impedir a leitura necessária, os parâmetros ou o fluxo deverão ser revistos.

Remover metadados da fotografia antes de armazená-la ou compartilhá-la, incluindo informações de localização embutidas, quando presentes. A localização do ponto de instalação, quando necessária, deve ser registrada como dado próprio do cadastro, com as regras de acesso correspondentes.

Quando houver envio pendente, manter a fotografia na fila local até o servidor confirmar o recebimento. Não remover o arquivo local apenas porque o envio começou ou porque o aparelho perdeu a conexão; a confirmação deve ser inequívoca. O comportamento de retenção e remoção local após a confirmação ainda deverá ser definido.

Para requisitos de finalidade, autoria, contexto e acesso às fotografias, consultar RF-12 e as questões correspondentes no [levantamento de requisitos](levantamento-de-requisitos.md). Para riscos de exposição de localização e dados, consultar o [modelo de ameaças](modelo-de-ameacas.md).

## 6. Testes de comportamento esperado

Os testes abaixo deverão ser realizados em ambiente controlado, com dados fictícios e aparelhos de teste. Os resultados são critérios propostos, ainda **a validar**.

| Teste | Procedimento | Resultado esperado |
|---|---|---|
| T-01 — Interrupção de internet durante envio | Iniciar o envio de uma operação e interromper a conexão antes da confirmação do servidor. | A operação permanece pendente na fila; não é marcada como concluída nem criada em duplicidade quando o envio for tentado novamente. |
| T-02 — Fechar o aplicativo com pendências | Criar operações sem conexão, fechar o aplicativo e abri-lo novamente. | As operações continuam visíveis como pendentes e podem ser enviadas posteriormente, sem perda ou duplicação. |
| T-03 — Importar o mesmo arquivo duas vezes | Importar um arquivo fictício, concluir o lote e tentar importar novamente o mesmo arquivo. | O sistema identifica os registros já processados ou possíveis duplicidades, apresenta a prévia e não cria cópias automaticamente. O operador consegue entender o que será ignorado ou atualizado antes de confirmar. |
| T-04 — Editar o mesmo registro em dois aparelhos | Em dois aparelhos de teste, alterar o mesmo registro antes que ambos sincronizem. | O sistema detecta o conflito, apresenta as versões para análise e não sobrescreve silenciosamente uma das alterações. |

## 7. Prioridade para a demonstração

Para uma primeira demonstração, priorizar os seguintes comportamentos, usando somente dados fictícios:

1. **Aviso de duplicado:** sinalizar possível inscrição ou hidrômetro já cadastrado antes de concluir a operação.
2. **Histórico:** mostrar autor, data, valor anterior e novo valor de uma alteração.
3. **Prévia da importação:** separar novos, alterados, duplicados e incompletos, com conferência dos totais antes da confirmação.
4. **Indicador de pendências:** tornar visíveis as operações que ainda aguardam confirmação do servidor.

A demonstração não deve sugerir que a sincronização offline, a recuperação de lotes ou as demais proteções já estão implementadas. Deve apresentar apenas protótipos ou simulações claramente identificados como tais, até que os requisitos sejam validados e desenvolvidos.

## 8. Pontos a validar

- Quais campos são obrigatórios em cada tipo de cadastro e serviço?
- Quem poderá administrar as listas de ruas, fabricantes e tipos de serviço?
- Quais critérios devem gerar aviso de possível duplicidade de inscrição ou hidrômetro?
- Qual precisão GPS e qual distância devem exigir confirmação?
- Quais informações identificam com segurança o hidrômetro antes de registrar um serviço?
- Como identificar e reverter um lote sem afetar edições posteriores?
- A operação offline será necessária e quais operações poderão ser realizadas sem conexão?
- Quais estados e detalhes de pendência e conflito devem aparecer na tela?
- Os parâmetros iniciais de compressão mantêm a legibilidade necessária?
- Por quanto tempo fotografias e dados locais devem permanecer no aparelho após a confirmação do envio?
- Qual frequência de backup, prazo de retenção e objetivo de recuperação são adequados?

Nenhuma regra deste documento deve ser considerada definitiva antes da validação com os responsáveis e funcionários envolvidos.
