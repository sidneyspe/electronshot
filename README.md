# 🌐 ElectronShot — Site oficial (GitHub Pages)

Esta pasta é **autocontida**: é tudo que você precisa para publicar o site do
ElectronShot no GitHub Pages (`github.io`) — página, arte e o **instalador do
Windows disponível para download direto**.

| Arquivo | Papel |
|---|---|
| `index.html` | Landing page completa (funcionalidades, atalhos, download, privacidade) |
| `hero.png` | Arte do app exibida no hero |
| `ElectronShot-Setup-0.17.0.exe` | Instalador Windows (~79 MB) — baixado ao clicar em **"Baixar para Windows"** |

**SHA-256 do instalador** (publicar junto do download dá confiança ao usuário):

```
e500d441ed6d16eab6f890879d4601da8760f1d4d6a7d939f550eeb81decdf1
```

> Tamanho final do site: ~80 MB — bem abaixo do limite de **1 GB** do
> GitHub Pages. O maior arquivo (o `.exe`, ~79 MB) está abaixo do limite de
> **100 MB por arquivo** do GitHub. **Não use Git LFS**: o Pages não serve
> arquivos LFS (download só entregaria um ponteiro de texto).

---

## 🚀 Tutorial: publicar no github.io

### Pré-requisitos

- Conta no [GitHub](https://github.com)
- Git instalado (`git --version`)

### Opção A — repositório dedicado ao site (recomendada) ⭐

O conteúdo desta pasta vira o repositório inteiro. A URL final é:

> `https://SEU-USUARIO.github.io/electronshot/`

1. **Crie o repositório no GitHub**: github.com → **New repository** →
   nome `electronshot` → **Public** → *não* marque README/license → **Create**.

2. **Envie esta pasta** (no Git Bash, dentro de `github-pages/`):

   ```bash
   cd github-pages
   git init
   git add .
   git commit -m "site do ElectronShot + instalador"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/electronshot.git
   git push -u origin main
   ```

3. **Ative o Pages**: no repositório → **Settings → Pages** →
   *Build and deployment* → **Source: Deploy from a branch** →
   **Branch: `main`** + **Folder: `/ (root)`** → **Save**.

4. **Pronto!** Em 1–2 minutos o site fica no ar em
   `https://SEU-USUARIO.github.io/electronshot/`
   (acompanhe o deploy em **Actions**; um pill verde ✅ indica publicação).

   ⚠️ O push pode demorar: o `.exe` de ~79 MB sobe junto. Em internet lenta,
   prefira enviar sem o instalador e adicione-o depois num commit separado.

### Opção B — site raiz do usuário (`SEU-USUARIO.github.io`)

Se quiser a URL **sem** o `/electronshot` no final:

1. Crie o repositório com o nome exato `SEU-USUARIO.github.io`
2. Envie o conteúdo desta pasta para ele (mesmos comandos da Opção A)
3. Pages ativa sozinho; o site fica em `https://SEU-USUARIO.github.io/`

### Opção C — mirror do projeto inteiro + Pages pela pasta `/docs`

Se preferir espelhar o projeto completo no GitHub: envie o repositório todo e
configure **Settings → Pages → Deploy from a branch → main → `/docs`**. Nesse
caso o instalador não vai (ele está em `dist/`, ignorado pelo git) — o botão de
download usaria o `docs/index.html` original, que aponta para as releases do
GitLab.

---

## 🔧 Manutenção

**Trocar a versão do instalador** (ex. `0.18.0`):

1. Gere o novo: `npm run dist:win` na raiz do projeto
2. Substitua na pasta: copie `dist/ElectronShot Setup 0.18.0.exe` para cá
   renomeado para `ElectronShot-Setup-0.18.0.exe` e **apague o antigo**
3. Atualize em `index.html` os 2 links de download e o texto do badge
   (`v0.18.0`), o tamanho (`~XX MB`) e renove o **SHA-256**:
   ```bash
   powershell -NoProfile -Command "(Get-FileHash 'ElectronShot-Setup-0.18.0.exe' -Algorithm SHA256).Hash.ToLower()"
   ```
4. `git add . && git commit -m "release 0.18.0" && git push`

**Ajustar o username**: se o seu GitHub **não** for `sidneyspe`, edite o
`og:image` no topo do `index.html` para a URL correta do seu perfil.

**Link do código-fonte**: a página aponta para o GitLab
(`gitlab.com/sidneyspe/electronshot`), que é o repositório canônico. Se espelhar
o código no GitHub, troque os links "Código-fonte" e "releases" no `index.html`.

---

## ❓ Problemas comuns

| Sintoma | Causa / solução |
|---|---|
| 404 no `username.github.io/electronshot` | Pages não ativado ou repo **privado** no plano free — deixe **Public** e confira *Settings → Pages* |
| Página no ar, mas download falha (JSON/erro) | Arquivo foi commitado via **LFS** — commit o `.exe` direto (tem 79 MB, dentro do limite de 100 MB) |
| Push rejeitado (`file too large`) | Acima de 100 MB por arquivo — não deve ocorrer com o instalador atual |
| "Keep waiting" no Pages por mais de 10 min | Veja **Actions**: builds falidos mostram o motivo; re rode com *Re-run jobs* |
