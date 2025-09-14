# API de Envio de E-mails para App de Programação para Dispositivos Móveis

Este projeto foi desenvolvido como parte da disciplina **Programação para Dispositivos Móveis**. Ele consiste em uma API Node.js responsável pelo envio de e-mails automáticos para usuários e instituições cadastradas em outro aplicativo da disciplina.  
Acesse o repositório [aqui](https://github.com/MatheusTKoch/DesafioDispMoveis).

## Objetivo

Automatizar o envio de notificações por e-mail para diferentes cenários do app principal, como:
- Confirmação de cadastro de instituições
- Confirmação de cadastro de voluntários
- Notificação de candidatura a vagas de voluntariado
- Notificação para instituições sobre novos voluntários

## Tecnologias Utilizadas

- **Node.js**
- **Nodemailer**: biblioteca para envio de e-mails via SMTP

## Estrutura do Projeto

- `template/`: contém os templates e funções para envio dos diferentes tipos de e-mail.
- `mail.js`: arquivo de exemplo para disparo dos e-mails.
- `config.js`: arquivo de configuração do transporte SMTP (deve ser criado pelo usuário).
- `.gitignore`: ignora o arquivo de configuração e a pasta `node_modules`.

## Configuração

1. Instale as dependências:
   ```bash
   npm install
   ```

2. Crie o arquivo `config.js` na raiz do projeto com a configuração do transporte SMTP. Exemplo:
   ```js
   // config.js
   import { createTransport } from "nodemailer"

   const transporter = createTransport({
     service: 'Gmail',
     auth: {
       user: 'seu-email@gmail.com',
       pass: 'sua-senha-ou-app-password'
     }
   });

   export default transporter;
   ```

3. Os templates de e-mail podem ser utilizados diretamente importando as funções dos arquivos em `template/`.

## Como Usar

Exemplo de envio de e-mail:
```js
import sendMailCreateInstitution from './template/mailContaInstituicao.js';

const resultado = await sendMailCreateInstitution('destinatario@email.com', 'Nome da Instituição');
console.log(resultado);
```

## Observações

- O projeto foi criado para ser integrado a outro aplicativo, não possui interface própria.
- Certifique-se de configurar corretamente o SMTP para evitar problemas de autenticação.
- Não compartilhe o arquivo `config.js` com dados sensíveis.

## Licença

Uso acadêmico para a disciplina de Programação para Dispositivos Móveis