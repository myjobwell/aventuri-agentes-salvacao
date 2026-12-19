# Documentos legais — sysEventos

Estes documentos se aplicam exclusivamente ao **Aplicativo do Aventuri Agentes da Salvação**.

Site estático com Termos de Uso, Política de Privacidade e instruções para encerramento de acesso e exclusão de dados. Foi preparado para hospedagem gratuita no GitHub Pages, sem etapa de compilação.

## Antes de publicar

Confirme estes dados em todas as páginas:

- responsável: **sysEventos Tecnologia e Inovação LTDA**;
- CNPJ: **64.286.395/0001-13**;
- contato: **myjobwell@gmail.com**;
- foro e endereço geral: **Rio Branco, Acre**;
- última atualização: **19 de dezembro de 2026**.

Confirme se as práticas descritas correspondem à versão atual do aplicativo e aos serviços do evento. Revise a política sempre que adicionar analytics, anúncios, pagamentos, criação de conta, formulários, permissões do aparelho ou novos prestadores.

## Publicação no GitHub Pages

O GitHub Pages publica a raiz da branch `main` do [repositório](https://github.com/myjobwell/aventuri-agentes-salvacao). Para atualizar o site, envie as alterações com `git push origin main`.

- página inicial: `https://myjobwell.github.io/aventuri-agentes-salvacao/`
- Política de Privacidade: `https://myjobwell.github.io/aventuri-agentes-salvacao/privacy.html`
- Termos de Uso: `https://myjobwell.github.io/aventuri-agentes-salvacao/terms.html`
- encerramento/exclusão: `https://myjobwell.github.io/aventuri-agentes-salvacao/account-deletion.html`

Use o link `privacy.html` no campo de Política de Privacidade da Google Play e App Store. Se a loja solicitar uma URL externa de exclusão, use `account-deletion.html`.

## Estrutura

```text
.
├── index.html
├── terms.html
├── privacy.html
├── account-deletion.html
├── 404.html
├── assets/
│   ├── styles.css
│   └── site.js
├── .nojekyll
└── robots.txt
```

## Teste local

Não é obrigatório instalar dependências. Para conferir os links em um servidor local:

```bash
python3 -m http.server 8080
```

Abra `http://localhost:8080`.

> Este material é um modelo informativo para o Aplicativo do Aventuri Agentes da Salvação e não substitui revisão jurídica profissional nem a conferência das práticas reais do servidor.
