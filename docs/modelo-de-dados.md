# Modelo de dados preliminar

## Estado

Este é um modelo conceitual inicial. Os campos, cardinalidades e identificadores ainda precisam ser validados com base no relatório gerencial e nos processos reais.

## 1. Entidades consideradas

### Localidade
Representa uma comunidade ou área atendida.
- Identificador interno.
- Nome.
- Outras referências administrativas, se disponíveis.

### Associado
Representa a pessoa vinculada ao serviço.
- Identificador interno.
- Identificador de origem no sistema administrativo, quando disponível.
- Nome e demais dados estritamente necessários.

### Ligação
Representa o vínculo da unidade consumidora com o serviço de abastecimento.
- Identificador interno.
- Identificador de origem.
- Associado relacionado.
- Localidade.
- Situação cadastral, se disponível.
- Coordenadas geográficas do ponto de instalação, quando confirmadas em campo.
- Data da coleta das coordenadas, precisão informada e responsável pela confirmação, quando disponíveis.

A localização fica vinculada à ligação/ponto de instalação, e não ao equipamento. Assim, a substituição do hidrômetro não elimina a referência geográfica do local.

### Hidrômetro
Representa o equipamento instalado ou anteriormente instalado em uma ligação.
- Identificador interno próprio do SMGH.
- Número de série ou identificação física.
- Ligação relacionada.
- Situação.
- Data de instalação e retirada, quando conhecidas.

Cada substituição deverá preservar o registro do equipamento anterior e permitir relacionar o novo hidrômetro à mesma ligação.

### Atividade
Representa uma visita, manutenção ou ocorrência.
- Identificador interno.
- Hidrômetro ou ligação relacionada.
- Tipo de atividade.
- Data.
- Funcionário responsável.
- Descrição e observações.
- Fotografias ou referências a arquivos associados, quando aplicável.

### Usuário
Representa uma pessoa autorizada a utilizar o sistema.
- Identificador interno.
- Dados de autenticação.
- Perfil e permissões.
- Situação de acesso.

### Histórico de alterações
Registra alterações relevantes nos cadastros.
- Registro afetado.
- Campo ou informação alterada.
- Valor anterior e novo valor, quando aplicável.
- Data e usuário responsável.

## 2. Relacionamentos a validar

- Uma localidade pode possuir várias ligações.
- Um associado pode estar relacionado a uma ou mais ligações; essa regra precisa ser confirmada.
- Uma ligação pode ter diferentes hidrômetros ao longo do tempo, devido a substituições.
- A localização geográfica permanece associada à ligação/ponto de instalação, mesmo quando o hidrômetro é substituído.
- Um hidrômetro pode possuir várias atividades registradas.
- Uma atividade pode possuir fotografias ou anexos, conforme regras ainda a validar.
- Um usuário pode registrar várias atividades e alterações.

## 3. Identificadores

O sistema deverá possuir identificadores internos estáveis. Não é recomendável utilizar o número físico do hidrômetro como única chave, pois o equipamento pode ser substituído e seu número pode mudar.

Também será necessário identificar quais códigos do sistema administrativo podem ser preservados como referências externas. Deverão ser investigados critérios para detectar possíveis registros duplicados sem excluir ou unificar automaticamente informações que ainda precisem de conferência.

## 4. Dados geográficos

As coordenadas devem representar o ponto de instalação vinculado à ligação, e não o hidrômetro individual nem apenas a residência ou o endereço do associado. Essa associação permite manter a localização de referência quando o equipamento é retirado e substituído.

Deverão ser avaliados:
- Latitude e longitude do ponto de instalação.
- Sistema de referência geográfica.
- Precisão informada pelo dispositivo.
- Data da coleta.
- Usuário responsável pela confirmação.
- Possibilidade de correção posterior, mantendo histórico.
- Necessidade de registrar mais de uma posição ou histórico de deslocamento do ponto, caso a ligação seja alterada.

A forma exata de representar o ponto de instalação e as situações em que sua localização precisará ser atualizada permanecem **a validar**.

## 5. Próximo passo

Revisar este modelo após analisar o relatório gerencial e esclarecer como o sistema administrativo representa associado, ligação, localidade e hidrômetro, além de observar os procedimentos de instalação e substituição em campo.
