# Segurança

## Como avisar de uma falha

**Não abra issue pública.** Use o botão **Report a vulnerability**, na aba [Security](https://github.com/thaleslaray/instagram-webhook-v2/security) deste repositório. A mensagem chega só para o mantenedor.

Diga o que acontece, como reproduzir e qual commit você publicou. **Nunca mande senha, chave ou dado de outra pessoa.**

## O que conta como falha

- O Worker guardar, registrar ou devolver o conteúdo de um evento da Meta.
- Uma página ou resposta do Worker executar código vindo do pedido (XSS).

## O que não conta

- O `VERIFY_TOKEN` ser público: ele só confirma à Meta que o endereço responde.
- Falhas da Meta ou da Cloudflare: avise o fabricante.

## Versões cobertas

Só a `main` mais recente.
