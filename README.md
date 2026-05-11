# TaskGrid — Gestão de Obras

Plataforma web para controle de obras: Forma, Argamassa, Projetos, PDFs e Dashboard em tempo real.

---

## 📁 Estrutura de arquivos

```
/
├── index.html        ← Landing page (página inicial)
├── app.html          ← Sistema TaskGrid (planilhas, dashboard, docs)
└── README.md
```

> ⚠️ Os três arquivos devem estar na **mesma pasta (raiz do repositório)**. Não coloque em subpastas.

---

## 🚀 Deploy no GitHub Pages — passo a passo

### 1. Crie o repositório

- Acesse [github.com/new](https://github.com/new)
- Nome sugerido: `taskgrid`
- Deixe como **Public**
- **Não** marque "Add a README file" (você já tem um)
- Clique em **Create repository**

### 2. Faça upload dos arquivos

**Opção A — pela interface do GitHub (mais fácil):**

1. Na página do repositório vazio, clique em **"uploading an existing file"**
2. Arraste os três arquivos de uma vez:
   - `index.html`
   - `app.html`
   - `README.md`
3. Clique em **Commit changes**

**Opção B — via Git (terminal):**

```bash
git init
git add index.html app.html README.md
git commit -m "feat: TaskGrid inicial"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/taskgrid.git
git push -u origin main
```

### 3. Ative o GitHub Pages

1. No repositório, vá em **Settings** (engrenagem no topo)
2. No menu lateral, clique em **Pages**
3. Em **"Branch"**, selecione `main` e pasta `/ (root)`
4. Clique em **Save**

### 4. Acesse o site

Após ~1 minuto, seu site estará em:

```
https://SEU_USUARIO.github.io/taskgrid/
```

A landing page abre em `/` e o botão **"Acessar o sistema"** direciona para `/app.html`.

---

## 🔗 Navegação entre páginas

| De | Para | Botão |
|---|---|---|
| `index.html` | `app.html` | "Acessar o sistema" / "Começar grátis" |
| `app.html` | `index.html` | "← Início" (topbar) |

---

## ⚙️ Personalização

Dentro do sistema (`app.html`), clique no **botão laranja circular** no canto inferior direito para personalizar as cores da plataforma. As alterações refletem em toda a interface incluindo a grade animada de fundo.

---

## 🛠️ Tecnologias

- HTML5 + CSS3 + JavaScript puro (sem framework, sem build)
- [Chart.js 4.4](https://www.chartjs.org/) — gráficos do dashboard
- [Google Fonts](https://fonts.google.com/) — Bebas Neue, Outfit, JetBrains Mono
- Canvas API — grade animada de fundo
- IntersectionObserver — scroll reveal na landing page

---

*TaskGrid © 2025*
