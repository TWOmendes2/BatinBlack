# BatinBlack

Projeto de portfólio da campanha BATINBLACK 2026, da Batinga Cursos. A landing page foi desenhada para captar inscrições de uma live do ENEM e dar continuidade ao cadastro por e-mail.

## O que o código mostra

- **Captação:** formulário responsivo em HTML, CSS e JavaScript com nome, e-mail, WhatsApp, validação, consentimento e campo invisível para reduzir preenchimentos automatizados simples.
- **Atribuição:** UTMs, gclid e fbclid, quando presentes, acompanham o cadastro. O formulário guarda a versão do consentimento e um identificador da solicitação.
- **Confirmação:** na integração real, a página envia o formulário ao Google Apps Script e aguarda uma resposta vinculada ao identificador da solicitação. Só redireciona após confirmação positiva; em caso de erro ou timeout, informa o usuário.
- **Campanha:** o Apps Script grava os contatos em uma planilha do Google Sheets; a inclusão na lista do Brevo aciona a automação de e-mail configurada na ferramenta. A confirmação no navegador indica o registro do cadastro, não a entrega do e-mail.

## Rode a demonstração

```sh
python3 -m http.server 8000
```

Abra [localhost:8000](http://localhost:8000), use dados fictícios, marque o consentimento e envie. O repositório vem em modo demonstração: nenhuma informação sai do navegador, nenhuma planilha é alterada e nenhum e-mail é enviado. A confirmação indica quando foi uma simulação.

| Arquivo | Finalidade |
| --- | --- |
| `index.html` | Landing page e formulário |
| `confirmacao.html` | Confirmação e link público da transmissão |
| `privacidade.html` | Modelo de política; não é política publicada nem atestado de conformidade |
| `batinblack.png` | Identidade visual da campanha usada no estudo de caso |

## Como o front-end conversa com o Apps Script

O backend de produção e a configuração da campanha no Brevo não estão incluídos. Para conectar uma instalação própria, preencha `data-endpoint` com a URL `/exec` do seu Apps Script. O formulário envia um POST em iframe com `name`, `email`, `phone`, `consent`, `consentAt`, `consentVersion`, `requestId`, `originPage`, parâmetros de atribuição e o campo `website` (que deve ficar vazio).

Após validar os dados e confirmar a gravação, o backend precisa enviar ao front-end uma mensagem no formato:

```json
{ "type": "batinblack-lead-result", "requestId": "<mesmo ID do formulário>", "ok": true }
```

Para erro, retornar `ok: false` e uma mensagem genérica. Use a origem exata da página como destino da mensagem. O front-end aceita a resposta somente do iframe, de uma origem Apps Script esperada e com o ID pendente correspondente.

Valide consentimento e campos novamente no servidor, limite abuso e trate reenvios sem duplicar registros. Restrinja o acesso à planilha e mantenha a chave do Brevo e identificadores de produção nas configurações do servidor, nunca no HTML. Para qualquer coleta real, revise o modelo de privacidade com o responsável, inclusive prazos de retenção e canais de atendimento.

O histórico da campanha foi preservado para fins de portfólio. Este repositório não oferece cadastro para o evento nem distribui dados de leads, credenciais ou acesso à operação da Batinga.
