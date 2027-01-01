# Modelo de ameaças preliminar

## Estado

Proposta inicial, **a validar**. Nenhuma das proteções está implementada. Deve ser revisada quando as tecnologias forem escolhidas, quando surgir uma nova função e após qualquer incidente.

## 1. O que proteger

- Dados pessoais: nome, endereço, telefone e, se forem realmente necessários, documentos.
- Localização GPS das casas e fotografias.
- Histórico de manutenções e alterações.
- Contas, senhas, chaves de criptografia e backups.

## 2. Quem ou o que pode causar dano

- Pessoa que encontra ou furta um celular.
- Usuário autorizado que consulta ou altera mais do que deveria.
- Ex-funcionário que continua com acesso.
- Atacante pela internet.
- Arquivo importado malformado ou malicioso.
- Erro humano ou falha de equipamento.

## 3. Riscos, proteções e testes

| ID | Risco | Proteção proposta | Como testar | O que ainda fica exposto |
|---|---|---|---|---|
| A-01 | Celular perdido ou furtado | Banco local criptografado, chave no Android Keystore ou Keychain, bloqueio por inatividade, revogação do aparelho | Copiar o banco do aparelho de teste e confirmar que não abre; revogar e tentar sincronizar | Celular desbloqueado nas mãos de terceiros; dados locais continuam até o bloqueio ou a próxima conexão |
| A-02 | Acesso a outra localidade | Permissão verificada no servidor; baixar só o necessário | Com um usuário de teste, pedir dados de outra localidade direto à API | Quem tem acesso legítimo ainda pode copiar o que vê |
| A-03 | Senha compartilhada ou roubada | Conta individual, segundo fator para administradores, limite de tentativas | Errar a senha várias vezes; entrar como administrador sem o segundo fator | Pessoa enganada pode entregar senha e código |
| A-04 | Ex-funcionário com acesso | Desativação imediata, expiração de sessão, revisão periódica de contas | Desativar um usuário de teste e tentar usar a sessão aberta | Dados já baixados em aparelho sem conexão |
| A-05 | Interceptação na rede | HTTPS em toda comunicação, sem aceitar certificado inválido | Tentar conectar com certificado falso em ambiente de teste | Aparelho já comprometido |
| A-06 | PDF ou CSV malicioso ou defeituoso | Processo separado, sem rede, com limites de tamanho, memória e tempo; validação dos campos | Importar arquivos fictícios quebrados e gigantes | Falhas ainda desconhecidas nas bibliotecas |
| A-07 | Fórmula escondida em campo exportado para planilha | Neutralizar valores iniciados por `=`, `+`, `-` ou `@` e caracteres de controle | Exportar um cadastro fictício com fórmula e abrir o arquivo | Comportamento varia entre programas de planilha |
| A-08 | Importação apaga correções de campo | Prévia das diferenças, confirmação, histórico e backup anterior | Importar duas versões fictícias e comparar os registros | Usuário pode aprovar a mudança errada |
| A-09 | Conflito na sincronização | Identificar versões; não sobrescrever em silêncio | Alterar o mesmo registro em dois aparelhos sem rede | Decisão manual incorreta |
| A-10 | Perda ou sequestro do banco | Backup automático, criptografado, em outro local e fora do alcance da conta do aplicativo | Restaurar em ambiente separado e comparar os registros | Perda do que mudou desde o último backup |
| A-11 | Perda da chave dos backups | Cópia de recuperação guardada separadamente, com responsáveis definidos | Restaurar usando somente a cópia de recuperação | Perda simultânea da chave e da cópia |
| A-12 | Dados reais enviados ao GitHub | `.gitignore`, revisão antes de mesclar, dados fictícios nos testes | Conferir o diff de cada pull request | Texto em `.md` ou no código não é bloqueado; `git add -f` contorna a proteção |

## 4. Prioridade

- **Antes de usar dados reais:** A-01 a A-06, A-10, A-11 e A-12.
- **Antes de liberar a importação:** A-08.
- **Antes de liberar a exportação:** A-07.
- **Antes de liberar a edição offline:** A-09.

Também são condições para usar dados reais: autorização documentada, finalidade e prazo de guarda de cada campo, e um plano de resposta a incidentes.

## 5. Decisões em aberto

1. Quem é o responsável pelos dados e quem aprova os riscos que restarem?
2. Os celulares são da empresa ou pessoais? Android, iPhone ou ambos?
3. Depois de quanto tempo o aplicativo deve bloquear?
4. Por quanto tempo um aparelho pode ficar sem sincronizar antes de exigir conexão?
5. Quanto de informação é aceitável perder entre um backup e outro, e em quanto tempo o sistema precisa voltar?
6. Quais documentos pessoais podem deixar de ser coletados?

## 6. Limite deste documento

Nenhuma medida elimina todos os riscos. Cada risco que permanecer deve ser registrado e aceito por um responsável.
