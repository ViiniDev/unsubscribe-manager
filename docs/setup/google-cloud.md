# Configuração do Google Cloud

Para usar o Unsubscribe Manager, cada pessoa precisa criar o próprio projeto no Google Cloud. O código é aberto, mas não existe um serviço OAuth público e verificado por trás dele: a ferramenta roda na sua máquina e usa as suas credenciais.

## 1. Criar o projeto e ativar a Gmail API

1. Acesse o [Google Cloud Console](https://console.cloud.google.com) com a conta Gmail que vai ser analisada.
2. Crie um projeto novo (por exemplo, `unsubscribe-manager`) e deixe ele selecionado.
3. Em **APIs e serviços > Biblioteca**, procure **Gmail API** e clique em **Ativar**.

## 2. Configurar a tela de consentimento

1. Abra **Plataforma de autenticação do Google > Branding**. Se aparecer a mensagem de que a plataforma ainda não foi configurada, clique em **Começar**.
2. Preencha o nome do app, o e-mail de suporte e o e-mail de contato.
3. Em público-alvo, escolha **Externo**. Contas Gmail pessoais não podem usar o tipo interno.
4. Em **Público-alvo**, confirme que o status de publicação está **Em teste** e adicione a sua conta em **Usuários de teste**.

Não publique o app. Em teste, só os usuários da lista conseguem autorizar o acesso, que é o que eu quero para uso pessoal.

## 3. Definir o escopo

Em **Acesso a dados**, adicione somente o escopo:

`https://www.googleapis.com/auth/gmail.metadata`

Ele permite ler cabeçalhos e rótulos das mensagens, mas não o corpo, e não permite enviar, alterar ou apagar nada. O Google classifica esse escopo como restrito.

## 4. Criar o cliente OAuth

1. Em **Clientes**, clique em **Criar cliente** e escolha o tipo **App para computador**.
2. Baixe o arquivo JSON do cliente.
3. Guarde o arquivo fora da pasta do projeto. Eu uso `%USERPROFILE%\.unsubscribe-manager\client_secret.json`.

Nunca coloque esse arquivo dentro do repositório. O `.gitignore` bloqueia `client_secret*.json`, mas a regra é não depender só dele.

## Limitações do modo de teste

- No máximo 100 usuários de teste por projeto.
- A autorização dos usuários de teste expira 7 dias depois do consentimento. Depois disso, é preciso autorizar de novo.
- Publicar o app para qualquer pessoa exigiria a verificação do Google para escopos restritos, o que está fora do objetivo deste projeto.

## Referências

- [Escopos da Gmail API](https://developers.google.com/workspace/gmail/api/auth/scopes)
- [Escopos restritos](https://support.google.com/cloud/answer/13464325)
- [Status de publicação e usuários de teste](https://support.google.com/cloud/answer/15549945)
- [OAuth 2.0 para aplicativos instalados](https://developers.google.com/identity/protocols/oauth2/native-app)