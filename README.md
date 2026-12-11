<p align="center">
  <img src="assets/img/readme/banner.png" alt="Cantus Faber: landing pages que trazem clientes" width="100%">
</p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-000000?style=for-the-badge&logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-000000?style=for-the-badge&logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=white">
  <img alt="Cloudflare Pages" src="https://img.shields.io/badge/Cloudflare%20Pages-963F52?style=for-the-badge&logo=cloudflare&logoColor=white">
  <img alt="Cloudflare D1" src="https://img.shields.io/badge/D1-963F52?style=for-the-badge&logo=sqlite&logoColor=white">
</p>

<h1 align="center">Cantus Faber</h1>

<p align="center">
  <b>Landing pages rápidas, claras e bem feitas para pequenos negócios.</b><br>
  Do design à publicação, sem frameworks, sem enrolação e com a LGPD em dia.
</p>

<!-- Quando o domínio estiver no ar, coloque aqui um botão para o site:
<p align="center"><a href="https://SEU-DOMINIO"><img alt="Ver o site" src="https://img.shields.io/badge/ver%20o%20site-963F52?style=for-the-badge"></a></p>
-->

---

## 👀 Prévia

<table>
  <tr>
    <td width="40%"><img src="assets/img/readme/home-desktop.png" alt="Página inicial do site"><br><sub><b>Página inicial</b></sub></td>
    <td width="40%"><img src="assets/img/readme/sobre-desktop.png" alt="Página Sobre, com tecido de cetim animado"><br><sub><b>Sobre e currículo</b> (tecido animado em canvas)</sub></td>
    <td width="20%"><img src="assets/img/readme/sobre-celular.png" alt="Página Sobre no celular"><br><sub><b>No celular</b></sub></td>
  </tr>
</table>

## ✨ Destaques

- **Identidade própria.** Preto, branco e marsala, tirados de fotos de cetim e veludo. Nada de gradiente roxo genérico.
- **Zero dependências.** HTML, CSS e JavaScript puros: cerca de **42 KB** de CSS e JS somados, sem compressão, e nenhum `node_modules` para o site rodar.
- **Movimento com propósito.** Tecido de cetim desenhado em `canvas` que reage ao mouse, revelação de seções com `clip-path`, botões magnéticos e brilho que segue o cursor. Tudo pausa fora da tela e tem versão calma para quem ativou *reduzir movimento* e para celulares mais fracos.
- **Formulário que não perde mensagem.** Clique duplo não duplica, internet caindo não apaga o que a pessoa digitou e uma resposta lenta não vira "erro" falso.
- **Privacidade de verdade.** O aviso de cookies só liga análise depois do "Aceitar", a escolha pode ser mudada no rodapé e o consentimento fica registrado com data e versão do texto.
- **Currículo imprimível.** A página [Sobre](sobre.html) vira um PDF limpo com um clique.

### 🎨 Paleta

<p>
  <img alt="m900" src="https://img.shields.io/badge/m900-1C010C-1C010C?style=flat-square">
  <img alt="m700" src="https://img.shields.io/badge/m700-3C050F-3C050F?style=flat-square">
  <img alt="m500" src="https://img.shields.io/badge/m500-4D0C0C-4D0C0C?style=flat-square">
  <img alt="marsala" src="https://img.shields.io/badge/marsala-963F52-963F52?style=flat-square">
  <img alt="marsala claro" src="https://img.shields.io/badge/marsala%20claro-D98CA0-D98CA0?style=flat-square">
</p>

As cores escuras da paleta são só fundos e brilhos. Para botões e textos usei tons mais claros, que passam no contraste de acessibilidade: texto marsala sobre preto tem **8,2:1** e branco sobre o botão marsala tem **6,7:1** (o mínimo exigido é 4,5:1).

## 🧭 Como funciona

```mermaid
flowchart LR
    V(["Visitante"]) -->|"abre o site"| P["Cloudflare Pages<br/>HTML, CSS e JS"]
    V -->|"envia o formulário"| F["API /api/contato<br/>Pages Function"]
    F --> C{"Passou nas<br/>validações?"}
    C -->|"sim"| D[("Banco D1<br/>cantusfaber-db")]
    C -->|"não"| E["Erro claro e dados<br/>mantidos na tela"]
```

| Quando... | O site... |
| --- | --- |
| a pessoa clica duas vezes em "Enviar" | grava **uma** mensagem só (chave anti-duplicidade) |
| a internet cai no envio | avisa e mantém tudo o que foi digitado |
| a resposta demora | pede para tentar de novo sem medo de duplicar |
| um robô preenche o campo-armadilha | finge que deu certo e não grava nada |
| alguém tenta mais de 8 envios na mesma hora | bloqueia por um tempo (limite por pessoa) |

## 🔐 Segurança e privacidade

| Cuidado | Como está feito |
| --- | --- |
| Validação | sempre no **servidor**; a validação da tela é só conforto |
| Banco | consultas parametrizadas (sem montar SQL com texto da pessoa) e regras `CHECK` nas tabelas |
| Origem | a API só aceita pedidos vindos do próprio site |
| Spam | campo-armadilha e limite de tentativas por hora, usando um código embaralhado (hash), nunca o IP puro |
| Segredos | nada no código nem no navegador; o `HASH_SALT` fica como *secret* no painel da Cloudflare |
| Cabeçalhos | CSP, `X-Frame-Options`, HSTS, `Permissions-Policy`, `nosniff` e `Referrer-Policy` em `_headers` |
| Erros | o visitante nunca vê detalhe técnico e os logs não guardam dados da pessoa |
| LGPD | política e termos, aviso de cookies com escolha real, só os dados necessários, 12 meses de retenção e rotina de limpeza |

## ♿ Acessibilidade

`lang="pt-BR"`, link para pular ao conteúdo, hierarquia de títulos, foco sempre visível, navegação pelo teclado, mensagens anunciadas por leitor de tela, textos de botões claros, contraste conferido e `prefers-reduced-motion` respeitado. Testado a partir de **320 px** de largura.

## 🗂️ Estrutura

```text
.
├── index.html            página inicial
├── sobre.html            apresentação e currículo
├── privacidade.html      Política de Privacidade
├── termos.html           Termos de Uso
├── 404.html              página de erro
├── _headers              cabeçalhos de segurança (Cloudflare Pages)
├── robots.txt, sitemap.xml
├── assets/
│   ├── css/style.css     todo o visual (~25 KB)
│   ├── js/app.js         interações, cookies, formulário, efeitos (~14 KB)
│   ├── js/portfolio.js   dados de planos e projetos
│   └── img/              logo, favicons e imagens do README
└── functions/
    ├── api/contato.js    recebe o formulário e grava no banco
    └── banco/            schema.sql e limpeza.sql
```

## ▶️ Rodando localmente

**Só o visual** (o formulário não envia):

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

**Completo, com a API e o banco local** (precisa de Node):

```bash
npm i -D wrangler

# arquivo temporário SÓ para teste local (já está no .gitignore, não suba)
cat > wrangler.toml <<'EOF'
name = "cantusfaber"
pages_build_output_dir = "."
compatibility_date = "2024-11-01"
[[d1_databases]]
binding = "DB"
database_name = "cantusfaber-db"
database_id = "00000000-0000-0000-0000-000000000000"
EOF

npx wrangler d1 execute cantusfaber-db --local --file=functions/banco/schema.sql
npx wrangler pages dev . --d1=DB=00000000-0000-0000-0000-000000000000
```

<details>
<summary><b>🚀 Publicar no Cloudflare Pages e ligar o banco (uma vez só)</b></summary>

<br>

1. **Criar as tabelas.** No painel da Cloudflare: *Workers & Pages → D1 → cantusfaber-db → Console*. Cole o conteúdo de `functions/banco/schema.sql` e execute. Se já existir uma tabela `contatos` de teste, apague antes com `DROP TABLE contatos;`.
2. **Ligar o banco ao site.** No projeto: *Settings → Bindings → Add → D1 database*. Nome da variável: `DB`. Banco: `cantusfaber-db`.
3. **Criar o segredo.** *Settings → Variables and Secrets*, tipo **Secret**, nome `HASH_SALT`, valor um texto longo e aleatório (`node -e "console.log(require('crypto').randomBytes(24).toString('hex'))"`). Nunca no código nem no GitHub.
4. **Publicar de novo** (`git push`). Bindings e segredos só valem depois de um novo deploy.
5. **Testar de verdade:** envie o formulário do site publicado e confira a mensagem no banco.
6. **Conferir o que não pode ficar público:** `/functions/api/contato.js` e `/functions/banco/schema.sql` devem dar 404.

Os nomes dos menus mudam de vez em quando; procure por *Bindings* e *Variables and Secrets*.

**Ler as mensagens** (Console do D1):

```sql
SELECT id, criado_em, nome, email, telefone, plano, mensagem, status
FROM contatos ORDER BY id DESC LIMIT 20;

UPDATE contatos SET status = 'respondido' WHERE id = 1;
```

Rode `functions/banco/limpeza.sql` de tempos em tempos (a política promete no máximo 12 meses).

**Mudou a Política de Privacidade?** Atualize `POLITICA_VERSAO` em `functions/api/contato.js` e `VER` no bloco de cookies do `assets/js/app.js`.

</details>

<details>
<summary><b>🛫 Checklist antes de divulgar (uso interno, pode apagar depois)</b></summary>

<br>

- [ ] Trocar `[DOMINIO]` pelo endereço real em todas as páginas, `robots.txt` e `sitemap.xml`
- [ ] Trocar `[RAZÃO SOCIAL]`, `[CNPJ]` e `[CIDADE/UF]` (rodapés, política e termos)
- [ ] Revisão da Política de Privacidade e dos Termos por advogado de direito digital
- [ ] Banco ligado, segredo `HASH_SALT` criado e formulário testado no site publicado
- [ ] Abrir no celular de verdade e conferir o aviso de cookies em janela anônima
- [ ] Ligar monitoramento (aviso se o site cair) e saber voltar para a versão anterior
- [ ] 2FA ligado no GitHub, Cloudflare, domínio e e-mail
- [ ] Domínio com renovação automática

</details>

## 👤 Autor

**Carlos Eduardo**, estudante de Engenharia de Software e fundador da Cantus Faber. Conheça a [página Sobre](sobre.html).

📬 [cantusfaber@gmail.com](mailto:cantusfaber@gmail.com) · [Instagram](https://instagram.com/cantusfaber) · [LinkedIn](https://linkedin.com/company/cantus-faber)

## 📄 Licença

© 2026 Cantus Faber. Todos os direitos reservados. O código e as imagens deste repositório não podem ser copiados ou reutilizados sem autorização.
