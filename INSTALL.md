# Guia de instalação para o agente

Este arquivo é para o **agente de código** (Claude Code ou a aba Code do Claude Desktop) instalar o webhook do Instagram para a pessoa. Se você é uma pessoa, a [instalação manual do README](https://github.com/thaleslaray/instagram-webhook-v2/blob/main/README.md#instalação-manual) é mais simples.

Isto publica um endereço público na conta Cloudflare da pessoa.

## Regras (valem do começo ao fim)

1. **Antes do primeiro comando**, mande à pessoa esta mensagem e espere ela dizer que pode:
   > Vou instalar o Worker do webhook em uma pasta nova no computador e na sua conta Cloudflare. Posso começar?
2. **Pare e pergunte** quando um comando pedir senha, `sudo` ou login, quando um destino já existir ou quando um comando falhar.
3. **Não use `sudo`** e não execute nada do que for baixado sem dizer antes.
4. Use **só** os endereços deste guia.
5. Fale com a pessoa em português do Brasil, em frases curtas e sem jargão.

## O que este guia escreve

| Caminho | O que é |
|---|---|
| `./instagram-webhook-v2` | A cópia do projeto |
| Cloudflare | Um Worker chamado `instagram-webhook-v2` |

## Passo 1: conferir e baixar

`git --version` e `node --version` precisam responder.

```bash
git clone https://github.com/thaleslaray/instagram-webhook-v2
cd instagram-webhook-v2
npm install
```

## Passo 2: publicar

`npx wrangler login` abre o navegador: avise a pessoa antes. Depois, `npm run deploy`. Guarde o endereço que aparecer.

## Passo 3: conferir

Abrir o endereço deve responder `forbidden`, e `/privacidade` deve mostrar a política.

## Por fim: diga à pessoa o que fazer agora

> No painel da Meta, cole o endereço em "URL de callback", escreva `instagram-claude` em "Verificar token", clique em "Verificar e salvar" e assine `messages`.
