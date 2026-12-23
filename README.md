<div align="center">

# Webhook do Instagram

**O endereço que a Meta exige para ligar as DMs do seu app, na sua própria conta Cloudflare.**

[![versão 1.0.0](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)](CHANGELOG.md)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-f38020)](https://developers.cloudflare.com/workers/)
[![licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

<img src="docs/fluxo.svg" alt="A Meta chama o Worker, que confirma a verificação, responde ok e serve as páginas de privacidade" width="760">

</div>

<details>
<summary>Sumário</summary>

- [Por que usar](#por-que-usar)
- [Aviso de risco](#aviso-de-risco)
- [O que você precisa](#o-que-você-precisa)
- [Instalar com um prompt](#instalar-com-um-prompt)
- [Instalação manual](#instalação-manual)
- [Uso](#uso)
- [Como é testado](#como-é-testado)
- [Deu errado](#deu-errado)
- [Perguntas rápidas](#perguntas-rápidas)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Limites conhecidos](#limites-conhecidos)
- [Contribuindo](#contribuindo)
- [Licença](#licença)

</details>

## Por que usar

A Meta só deixa o seu app responder DMs se a conta tiver a "Assinatura do webhook" ligada, e para isso exige um endereço que responda à verificação. Este Worker é esse endereço.

- **Não guarda nem lê os eventos:** só responde "ok", com os logs desligados.
- **Traz o que a Meta pede para publicar o app:** política de privacidade, exclusão de dados e um ícone.
- **Um clique:** o botão de deploy cria tudo na sua conta.

## Aviso de risco

> [!WARNING]
> O Worker não confere a assinatura dos eventos porque não faz nada com eles. Não acrescente gravação nem ação a partir deles sem antes conferir a assinatura da Meta. As páginas de privacidade descrevem o uso pelo dono da conta: leia e veja se vale para você antes de publicar o app.

## O que você precisa

- Conta na Cloudflare e no GitHub.
- Um app na Meta com o Instagram configurado e **publicado** (modo Live). Em desenvolvimento, a Meta só manda o aviso de mensagem de quem tem papel no app. Para publicar, a Meta exige uma URL de política de privacidade e uma categoria; a política sai deste mesmo Worker.

## Instalar com um prompt

```text
Publique o webhook do Instagram seguindo o guia
https://raw.githubusercontent.com/thaleslaray/instagram-webhook-v2/main/INSTALL.md
Leia o guia inteiro antes de rodar qualquer comando e me diga o que vai fazer.
```

> [!NOTE]
> Precisa de conta Cloudflare e Node instalado. Prefere só clicar? Veja [Instalação manual](#instalação-manual).

## Instalação manual

### Pelo botão

1. Clique no botão "Deploy to Cloudflare" abaixo.

   [![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/thaleslaray/instagram-claude/tree/main/webhook)

2. Entre na Cloudflare. Em **Git account**, escolha a sua conta do GitHub. Na primeira vez, clique em **New GitHub connection** e autorize; no GitHub, escolha **All repositories**. A Cloudflare cria uma cópia deste projeto no seu GitHub (marcar **Create private Git repository** é opcional).
3. Deixe o resto como está, inclusive o campo `VERIFY_TOKEN`, que já vem com `instagram-claude`.
4. Clique em **Deploy** e espere terminar. Copie o endereço que aparece, algo como `https://instagram-webhook.SEU-NOME.workers.dev`.
5. Abra o endereço no navegador. Se aparecer `forbidden`, está certo: é a resposta para quem não é a Meta. Se der erro 523, espere um minuto.
6. No painel da Meta (developers.facebook.com): seu app > Casos de uso > Instagram > Personalizar > "API setup with Unified login" (em alguns apps o nome é "API setup with Instagram login") > passo 3, "Configurar webhooks". Cole o endereço em "URL de callback" e escreva `instagram-claude` em "Verificar token". Clique em "Verificar e salvar".
7. Na lista de campos que aparece, assine `messages`.
8. Ainda na mesma página, no passo 2, na coluna "Assinatura do webhook", deixe a sua conta do Instagram como **Ativado**. O passo 4, "Conclua a análise do app", não precisa: app só para a sua própria conta dispensa a análise.
9. Publique o app, se ainda não publicou: menu da esquerda > **Publicar** > botão **Publicar** (em apps antigos, a chave **Modo do app** no topo, de "desenvolvimento" para **Ao vivo**). Antes, em Configurações do app > Básico, preencha a **URL da Política de Privacidade** com `SEU-ENDEREÇO/privacidade` e a **URL de exclusão de dados** com `SEU-ENDEREÇO/exclusao-de-dados`, envie como **Ícone do app** a imagem de `SEU-ENDEREÇO/icone.png` e escolha a categoria **Negócio e Páginas**. Salve: o aviso "Não qualificado para envio" tem que sumir.
10. Teste com uma DM NOVA. Mensagens que chegaram antes de ligar a assinatura não podem ser respondidas.

## Uso

Este webhook é a etapa 11 (opcional) da skill do [Instagram + Claude](https://github.com/thaleslaray/instagram-claude). Com a skill instalada, peça:

```text
/instagram-app-meta quero fazer a etapa 11, o webhook
```

## Como é testado

Não há teste automático neste repositório. A release só confere que o arquivo do Worker não tem erro de sintaxe (`node --check src/index.js`). A prova real é o passo "Verificar e salvar" no painel da Meta.

## Deu errado

| Problema | O que fazer |
|---|---|
| A Meta diz que não conseguiu validar o URL | Confira se colou o endereço inteiro, com `https`, e se escreveu `instagram-claude` em "Verificar token", tudo minúsculo. |
| O endereço mostra "Hello World" | O deploy subiu o código padrão (falha conhecida da Cloudflare). Apague o Worker e clique no botão de novo. |
| Erro 523 ou 1010 ao abrir o endereço | Espere um minuto e tente de novo. |
| A DM de outra pessoa não chega, ou a resposta para ela dá (#10) | O app está em modo de desenvolvimento. Publique o app: menu da esquerda > **Publicar** (em apps antigos, a chave **Modo do app** no topo, de "desenvolvimento" para **Ao vivo**). Depois peça uma DM nova. |
| Erro (#10) ... fora do período permitido ao responder | A mensagem chegou antes de ligar a assinatura. Peça uma DM nova. |

## Perguntas rápidas

**Custa alguma coisa?**
O plano gratuito da Cloudflare costuma bastar. Confira os limites atuais na [página de preços do Workers](https://developers.cloudflare.com/workers/platform/pricing/).

**Ele guarda minhas DMs?**
Não. Ele recebe o aviso da Meta e responde "ok", sem gravar. Os logs estão desligados.

**Um webhook serve para vários apps?**
Serve, mas cada app da Meta aceita só um endereço de callback.

**O "Verificar token" é igual para todo mundo. Tem problema?**
Não. Ele só serve para a Meta confirmar que o endereço responde. O Worker não guarda nem lê nada, então não há o que proteger. Quer outro? Troque o `VERIFY_TOKEN` em Settings > Variables and Secrets e use o mesmo na Meta.

**O que dizem as páginas de privacidade?**
Que o app é usado só pelo dono da conta para cuidar dela, que as respostas são escritas com a ajuda do Claude e aprovadas uma a uma, que o Worker não guarda nada e que, para pedir a exclusão, basta mandar uma DM para a conta. Abra `/privacidade` e `/exclusao-de-dados` no seu endereço para ler. Se você já tem uma política no seu site, pode usar a sua.

**Preciso mexer no código?**
Não.

## Estrutura do repositório

```text
src/index.js         o Worker
wrangler.jsonc       configuração da Cloudflare
INSTALL.md           guia que o agente segue no "Instalar com um prompt"
```

## Limites conhecidos

- Não lê nem guarda mensagens: para respostas automáticas ou fila de eventos, veja o `webhook-fila` do [Instagram + Claude](https://github.com/thaleslaray/instagram-claude).
- Este repositório repete a pasta `webhook/` do Instagram + Claude, e o botão de deploy usa aquela pasta, não este repositório.
- Cada app da Meta aceita um endereço de callback só.

## Contribuindo

Veja [CONTRIBUTING.md](CONTRIBUTING.md). Mudanças estão em [CHANGELOG.md](CHANGELOG.md). Para avisar de uma falha de segurança, veja [SECURITY.md](SECURITY.md).

## Licença

[MIT](LICENSE), Thales Laray. Projeto independente, sem vínculo com a Meta nem com a Cloudflare.
