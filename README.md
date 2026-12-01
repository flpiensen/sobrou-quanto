# 💰 Sistema de Gestão - SobrouQuanto?

Este projeto tem como objetivo implementar uma aplicação web responsiva para o controle e acompanhamento de finanças pessoais. O sistema permite o cadastro de receitas e despesas, exibição do saldo acumulado em tempo real e busca automática do endereço de estabelecimentos via CEP. O frontend consome uma API local (JSON Server) para persistência das movimentações e APIs públicas para cotação de moedas e autopreenchimento de endereço.

*Autor:* Felipe Santos Iensen

---

## 📚 Documentação do Projeto

Para entender as regras de negócio, o escopo e a arquitetura técnica da aplicação, consulte os documentos abaixo:

- [Product Requirements Document (PRD)](./docs/prd.md) - Visão geral, atores e histórias de usuário.
- [Software Design Document (SDD / Architecture)](./docs/architecture.md) - Diagrama de banco de dados (DER), contratos das APIs e fluxo de dados.

---

## 🎨 Design

- [Design System](./docs/sdd.md) - Identidade visual, tipografia e paleta de cores (Design Tokens).
- [Protótipo no Stitch](https://stitch.withgoogle.com/projects/12731310984783563195) - Telas e componentes interativos gerados para a aplicação.
- [Protótipo exportado (backup navegável)](./designs/) - Telas (HTML + screenshots) exportadas do Stitch, versionadas no repositório para o caso do link do Stitch exigir login.

---

## 🛠️ Tecnologias e Dependências

### **Framework CSS**
* **[Bootstrap 5.3](https://getbootstrap.com/)**
  * **Justificativa:** Framework CSS mais adotado do mercado, com documentação extensa, grande comunidade e projeto ativo no GitHub (licença MIT). Seu sistema de grid em Flexbox resolve com facilidade a responsividade mobile/desktop do protótipo, e os componentes prontos (Navbar, Cards, Modais, Forms) cobrem os elementos identificados no protótipo do Stitch. A partir da v5 não depende mais de jQuery.
* **[Bootstrap Icons](https://icons.getbootstrap.com/)**
  * **Justificativa:** Biblioteca de ícones oficial do Bootstrap, com integração nativa — usada nos ícones de categoria (`bi-basket`, `bi-cash-coin`, etc.) e da interface como um todo.
* **[jQuery 3.7](https://jquery.com/)** e **[jQuery Mask Plugin](https://igorescobar.github.io/jQuery-Mask-Plugin/)**
  * **Justificativa:** Usados na página de Perfil: o plugin aplica a máscara do telefone enquanto a pessoa digita, e o jQuery atualiza o contador de caracteres da bio.
* **CSS puro** (sem pré-processador)
  * **Justificativa:** Projeto simples, sem passo de compilação. O Bootstrap entra pronto (`bootstrap.min.css`) e o CSS global `app/style.css` guarda os Design Tokens do `docs/sdd.md` em variáveis do CSS (`--cor-primaria` etc.), entrega essas cores ao Bootstrap pelas variáveis dele (`--bs-...`) e tem a estrutura comum. Cada página tem o seu próprio `.css` na pasta dela.

### **API Pública**
* **[AwesomeAPI (Cotações de Moedas)](https://docs.awesomeapi.com.br/api-de-moedas)**
  * **Justificativa:** Utilizada para buscar cotações de moedas em tempo real (como USD, EUR e BTC para BRL). A API agrega valor ao sistema permitindo converter valores de receitas e despesas ou exibir o saldo da conta atualizado de acordo com a variação cambial do dia, enriquecendo a gestão financeira pessoal com dados reais do mercado.

---

## 🌐 Site em Produção - GitHub Pages

- Link do projeto publicado no GitHub Pages: **https://flpiensen.github.io/sobrou-quanto/**
- No site publicado, o Bootstrap, os ícones, as fontes e o jQuery vêm de um CDN (jsDelivr), nas mesmas versões do `package.json`.
- Os dados continuam no JSON Server do computador de quem usa: deixe o `npm run api` ligado (passo 3 abaixo) para o site no ar listar e cadastrar. Na primeira vez, o navegador pode pedir permissão para o site acessar a rede local; permita.

---

## 🛠️ Como Executar o Projeto Localmente

### Pré-requisitos
- [Node.js](https://nodejs.org/) instalado na máquina.

### Passo a Passo

1. **Clonar o repositório e instalar as dependências** (o JSON Server e as bibliotecas listadas no `package.json`; as páginas carregam o Bootstrap, os ícones, as fontes e o jQuery pelo CDN):
   ```bash
   git clone https://github.com/flpiensen/sobrou-quanto.git
   cd sobrou-quanto
   npm install
   ```

2. **Abrir com o Live Server:** no VS Code, clique com o botão direito no `index.html` da raiz e escolha *Open with Live Server*. O CSS é escrito direto nos arquivos `.css` (`app/style.css` e o `.css` de cada página), sem compilação.

3. **Subir a API fake (JSON Server)** para entrar no sistema — deixe este terminal aberto:
   ```bash
   npm run api
   ```
   Os dados ficam no arquivo `server/db.json`.

   Com o JSON Server ligado, a aplicação também abre em `http://localhost:3000` (ele entrega as páginas). Sem sessão, a aplicação leva para o login (`app/pages/login/index.html`).
   No Live Server, o arquivo `.vscode/settings.json` impede que a página recarregue a cada gravação no `db.json`.

4. **Criar a conta** em "Cadastre-se gratuitamente", depois cadastrar as **categorias** e registrar as **movimentações**. O dashboard, os limites e as notificações são calculados a partir desses cadastros.

> Os scripts são ES Modules: abrir o HTML com duplo clique (`file://`) não funciona; use sempre um servidor (passo 3).

### Estrutura de pastas

Segue o padrão do projeto de exemplo da disciplina ([gerador-relatorio-medico](https://github.com/utfpr-gp/joao-lenao--gerador-relatorio-medico)): todo o código fica na pasta `app/`, cada página tem a sua pasta em `app/pages/` com o seu HTML, CSS e JS, e o que é comum a todas fica no `style.css` e no `index.js` globais, nos `service/` e nos `util/`.

```
index.html                       redireciona para app/index.html
server/db.json                   banco da API fake (JSON Server)
docs/                            prd.md, architecture.md, sdd.md
  telas/                         prints da aplicação (README)
app/
  index.html                     entrada: leva ao Dashboard ou ao login
  index.js                       JS global: sessão, navbar, notificações
  style.css                      CSS GLOBAL: Design Tokens, cores do Bootstrap e estrutura comum
  pages/
    dashboard/                   index.html + dashboard.css + dashboard.js
    login/                       index.html + login.css + login.js
      img/                       ilustração em WebP (várias larguras) + JPG de fallback
    transacoes/                  index.html + transacoes.css + transacoes.js
    categorias/                  index.html + categorias.css + categorias.js
    perfil/                      index.html + perfil.css + perfil.js
  service/
    api.service.js               fetch para o JSON Server e a AwesomeAPI
    notificacao.service.js       notificações do sininho
  util/
    calculos.js, render.js, validacao.js, comprovante.js, rotas.js
```

## 🖼️ Telas da Aplicação

| Página | Desktop | Celular |
|---|---|---|
| Login | <img src="./docs/telas/login-desktop.webp" alt="Login no desktop" width="420"> | <img src="./docs/telas/login-mobile.webp" alt="Login no celular" width="180"> |
| Dashboard | <img src="./docs/telas/dashboard-desktop.webp" alt="Dashboard no desktop" width="420"> | <img src="./docs/telas/dashboard-mobile.webp" alt="Dashboard no celular" width="180"> |
| Transações | <img src="./docs/telas/transacoes-desktop.webp" alt="Transações no desktop" width="420"> | <img src="./docs/telas/transacoes-mobile.webp" alt="Transações no celular" width="180"> |
| Categorias | <img src="./docs/telas/categorias-desktop.webp" alt="Categorias no desktop" width="420"> | <img src="./docs/telas/categorias-mobile.webp" alt="Categorias no celular" width="180"> |
| Perfil | <img src="./docs/telas/perfil-desktop.webp" alt="Perfil no desktop" width="420"> | <img src="./docs/telas/perfil-mobile.webp" alt="Perfil no celular" width="180"> |

---

## 📊 Checklist de Indicadores de Desempenho (IDs)

> **Nota:** Marque com `[x]` apenas os itens que foram efetivamente implementados na aplicação e que você domina para explicação na defesa técnica.

### RA1 - Utilizar Frameworks CSS para estilização de elementos HTML e criação de layouts responsivos
- [x] **ID01:** Prototipa interfaces adaptáveis para no mínimo os tamanhos de tela mobile e desktop, usando ferramentas de IA (Stitch) e/ou design (Figma).
- [x] **ID02:** Implementa layout responsivo com Framework CSS (Bootstrap) usando Flexbox ou Grid do próprio framework.
- [x] **ID03:** Implementa layout responsivo com CSS puro, usando Flexbox ou Grid Layout.
- [x] **ID04:** Utiliza componentes prontos de um Framework CSS (ex.: card, button) e componentes JavaScript do framework (ex.: modal, navbar).
- [x] **ID05:** Cria layout fluido usando unidades relativas (`vw`, `vh`, `%`, `em`, `rem`) no lugar de unidades fixas (`px`).
- [x] **ID06:** Aplica um Design System consistente (cores, tipografia, padrões de componentes) em toda a aplicação.
- [ ] **ID07:** Utiliza Sass (SCSS) com ou sem framework, aplicando variáveis, mixins e funções para modularizar o código.
- [x] **ID08:** Aplica tipografia responsiva (media queries mobile first) ou tipografia fluida (`clamp()` + unidades relativas).
- [x] **ID09:** Aplica técnicas de responsividade de imagens usando CSS (`object-fit`, containers com unidades relativas).
- [x] **ID10:** Otimiza imagens usando formatos modernos (WebP) e carregamento adaptativo (`srcset`, `picture`).

### RA2 - Realizar tratamento de formulários e aplicar validações customizadas no lado cliente
- [x] **ID11:** Implementa validação HTML nativa (campos obrigatórios, tipos, limites de caracteres) com mensagens de erro/sucesso no lado cliente.
- [x] **ID12:** Aplica expressões regulares (REGEX) para validações customizadas (moeda, e-mail).
- [x] **ID13:** Utiliza elementos de seleção em formulários (`checkbox`, `radio`, `select`) para coleta de dados.
- [x] **ID14:** Implementa leitura e escrita no Web Storage (`localStorage`/`sessionStorage`) para persistir dados localmente no cliente.

### RA3 - Aplicar ferramentas para otimização do processo de desenvolvimento web
- [x] **ID15:** Configura ambiente com Node.js e NPM para gerenciamento de pacotes e dependências.
- [x] **ID16:** Utiliza boas práticas de versionamento no Git / GitHub (branch `main`, uso de `.gitignore`).
- [x] **ID17:** Mantém um `README.md` padronizado, conforme template da disciplina, com checklist preenchido.
- [x] **ID18:** Organiza arquivos do projeto de forma modular, seguindo padrão de exemplo fornecido (`/docs`, `/server` e `/app` com `pages/<pagina>` — HTML, CSS e JS de cada tela —, `service/`, `util/` e o `style.css` global).
- [ ] **ID19:** Configura linters e formatadores (ESLint, Prettier) para manter qualidade e padronização do código.

### RA4 - Aplicar bibliotecas de funções e componentes em JavaScript para aprimorar a interatividade
- [x] **ID20:** Utiliza jQuery para manipulação do DOM e interatividade (eventos, animações).
- [x] **ID21:** Integra e configura um plugin jQuery relevante (ex.: jQuery Mask Plugin) ou outra biblioteca de funções.

### RA5 - Efetuar requisições assíncronas para uma API fake e APIs públicas
- [x] **ID22:** Realiza requisições assíncronas para uma API fake (JSON Server) para persistir dados de um formulário (`POST`).
- [x] **ID23:** Realiza requisições assíncronas para uma API fake para exibir e remover dados na página (`GET`, `DELETE`).
- [x] **ID24:** Realiza requisições assíncronas para APIs públicas reais (AwesomeAPI para moedas), exibindo os dados e tratando erros com `fetch` e `async/await`.
