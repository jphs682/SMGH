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

### Hidrômetro
Representa o equipamento instalado ou anteriormente instalado em uma ligação.
- Identificador interno próprio do SMGH.
- Número de série ou identificação física.
- Ligação relacionada.
- Situação.
- Data de instalação e retirada, quando conhecidas.
- Coordenadas geográficas confirmadas em campo.

### Atividade
Representa uma visita, manutenção ou ocorrência.
- Identificador interno.
- Hidrômetro ou ligação relacionada.
- Tipo de atividade.
- Data.
- Funcionário responsável.
- Descrição e observações.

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
- Um hidrômetro pode possuir várias atividades registradas.
- Um usuário pode registrar várias atividades.

## 3. Identificadores

O sistema deverá possuir identificadores internos estáveis. Não é recomendável utilizar o número físico do hidrômetro como única chave, pois o equipamento pode ser substituído e seu número pode mudar.

Também será necessário identificar quais códigos do sistema administrativo podem ser preservados como referências externas.

## 4. Dados geográficos

As coordenadas devem representar a localização confirmada do equipamento, e não apenas a residência ou o endereço do associado.

Deverão ser avaliados:
- Latitude e longitude.
- Sistema de referência geográfica.
- Precisão informada pelo dispositivo.
- Data da coleta.
- Usuário responsável pela confirmação.
- Possibilidade de correção posterior, mantendo histórico.

## 5. Próximo passo

Revisar este modelo após analisar o relatório gerencial e esclarecer como o sistema administrativo representa associado, ligação, localidade e hidrômetro.
