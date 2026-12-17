# Desafio DIO - Cyber Security: Ataques de força bruta

Nesta aula, aprendemos sobre ataques de força bruta e como senhas fracas podem comprometer o acesso a sistemas e serviços. Para entender melhor como esses ataques funcionam, estudamos a ferramenta Medusa e ambientes vulneráveis preparados para testes.

## O que é um ataque de força bruta?

Um ataque de força bruta consiste em realizar várias tentativas de autenticação para tentar descobrir uma senha. Esse tipo de ataque pode atingir serviços de rede, sistemas de login e outras aplicações que exigem usuário e senha.

Quanto mais previsível for uma senha, maior pode ser a facilidade de descobri-la. Também aprendemos sobre ataques de dicionário, que utilizam listas de senhas possíveis em vez de testar todas as combinações de caracteres.

## Ambiente de testes

- VirtualBox: programa utilizado para criar as máquinas virtuais.
- Kali Linux: sistema utilizado para estudar ferramentas de segurança.
- Metasploitable 2: máquina virtual com serviços intencionalmente vulneráveis.
- DVWA (Damn Vulnerable Web Application): aplicação web desenvolvida para o aprendizado de segurança.
- Medusa: ferramenta utilizada em testes autorizados de autenticação para entender a segurança das credenciais.

O ambiente proposto na aula utiliza uma rede host-only, permitindo a comunicação entre as máquinas virtuais e o computador principal, sem conectar os serviços vulneráveis diretamente à rede externa.

## Wordlists

As wordlists são listas contendo palavras ou possíveis senhas. Na aula, aprendemos que essas listas ajudam a entender por que senhas comuns e previsíveis representam um risco para a segurança dos sistemas.

## Ataques simulados durante a aula

### FTP

O FTP é um protocolo utilizado para a transferência de arquivos entre computadores. Alguns servidores FTP exigem um usuário e uma senha para permitir o acesso.

O objetivo deste cenário foi entender como credenciais fracas podem comprometer a autenticação de um serviço FTP. Caso uma conta seja comprometida, arquivos podem ficar expostos a pessoas não autorizadas.

Uma forma de prevenir esse problema é utilizar senhas fortes, limitar tentativas de login e utilizar alternativas seguras, como o SFTP.

### Formulário web (DVWA)

Neste cenário, estudamos como aplicações web podem ficar vulneráveis quando permitem um grande número de tentativas de login sem nenhum tipo de controle.

A DVWA permite estudar esse comportamento em um ambiente preparado para aprendizado. Com isso, conseguimos entender a importância de limitar tentativas de login e utilizar mecanismos de proteção, como autenticação em dois fatores.

### SMB e Password Spraying

O SMB é um protocolo utilizado principalmente para o compartilhamento de arquivos e outros recursos em uma rede.

Diferente de um ataque que testa várias senhas para um único usuário, o password spraying consiste em tentar uma mesma senha, ou poucas senhas, em várias contas. Esse tipo de ataque mostra o risco de utilizar senhas iguais ou muito comuns em diferentes contas de uma empresa.

Também aprendemos sobre a enumeração de usuários, que consiste na identificação de contas existentes em um sistema. A exposição desnecessária dessas informações pode aumentar os riscos de segurança.

## Como podemos identificar e prevenir esses ataques?

- Verificar registros de autenticação e identificar muitas tentativas de login malsucedidas.
- Utilizar senhas fortes e diferentes para cada conta.
- Limitar tentativas de login e aplicar bloqueios temporários quando apropriado.
- Utilizar autenticação em dois fatores quando disponível.
- Desativar serviços que não estão sendo utilizados.
- Manter os sistemas atualizados.
- Restringir o acesso aos serviços de rede.

## Registro dos testes

Para documentar os testes do laboratório, podemos registrar o serviço analisado, o comportamento das tentativas de autenticação, os resultados observados e as possíveis formas de prevenção. Capturas de tela podem ser utilizadas como evidência, desde que não exponham credenciais.

## O que aprendi

Com essa aula, consegui entender melhor como ataques de força bruta e password spraying funcionam e como a utilização de senhas fracas pode colocar um sistema em risco. Também aprendi a importância de proteger serviços de rede e monitorar tentativas de acesso para identificar possíveis ataques.
