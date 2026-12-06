# 🛠️ Arquitetura e Especificação Técnica - Sobrou Quanto?

Este documento descreve a arquitetura técnica, o modelo de dados, a integração com o JSON Server e as regras de negócio para a aplicação **Sobrou Quanto?**, uma plataforma Single Page Application (SPA) para gestão de finanças pessoais.

## 1. Visão Geral da Arquitetura e Telas

A aplicação opera no modelo client-side, sem recarregamento de páginas, integrada a uma API REST simulada localmente via JSON Server. 

O sistema é composto pelas seguintes **Telas (Views)** principais:
1. **Login:** Autenticação do usuário e acesso ao sistema.
2. **Dashboard:** Visão geral financeira, exibindo Saldo Total, cards de Receitas/Despesas, Cotações de Moedas em tempo real e um Gráfico de Fluxo de Caixa gerado dinamicamente com base nas transações.
3. **Categorias:** Gerenciamento (CRUD) de categorias de classificação (ex: Alimentação, Moradia, Salário).
4. **Transações:** Histórico de lançamentos com filtros avançados e o **Modal de Nova Transação** (que permite inserir valor, data, descrição, selecionar a categoria e anexar comprovantes).

```mermaid
graph TD
    A[Navegador / Cliente] --> B[HTML5 + CSS3 + Vanilla JS]
    B --> C{Views SPA}
    C --> D[Login]
    C --> E[Dashboard]
    C --> F[Categorias]
    C --> G[Transações]
    G -.->|Modal| H[Nova Transação c/ Upload]
    
    B -->|Fetch REST| I[(JSON Server - db.json Local)]
    I --> J[Coleção: clientes]
    I --> K[Coleção: transacoes]
    I --> L[Coleção: categorias]
```
### 1.1. Tecnologias e Dependências

* **Framework CSS:** [Bootstrap](https://getbootstrap.com/) (`v5.3.8`)
  * **Uso:** Sistema de grid responsivo (Flexbox) e componentes prontos (Navbar, Cards, Modais, Forms, Dropdowns) via classes utilitárias e o bundle JS próprio (inclui Popper para tooltips/dropdowns). Não depende de jQuery.
  * **Inclusão:**
    * CSS: `https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css` (CDN, pronto). As cores e fontes do Design System entram pelo CSS global `app/style.css`, que é linkado logo depois (ver CSS abaixo).
    * JS: `https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js` (CDN, já inclui o Popper)
  * As versões são as mesmas do `package.json`. O CDN é usado porque o GitHub Pages não publica a pasta `node_modules` (ela está no `.gitignore`).

* **Ícones:** [Bootstrap Icons](https://icons.getbootstrap.com/) (`v1.13.1`)
  * **Uso:** Biblioteca oficial de ícones do Bootstrap. Usada no campo `icone` da entidade Categoria (ex: `bi-basket`, `bi-cash-coin`, `bi-house`) e nos demais ícones de interface.
  * **Inclusão (CDN):** `https://cdn.jsdelivr.net/npm/bootstrap-icons@1.13.1/font/bootstrap-icons.min.css`

* **Fontes:** [Plus Jakarta Sans](https://fontsource.org/fonts/plus-jakarta-sans) e [JetBrains Mono](https://fontsource.org/fonts/jetbrains-mono) via `@fontsource` (NPM)
  * **Uso:** Plus Jakarta Sans na interface e JetBrains Mono nos valores monetários e cotações (algarismos tabulares), conforme o Design System.
  * **Inclusão (CDN):** `https://cdn.jsdelivr.net/npm/@fontsource/plus-jakarta-sans@5.3.0/{400..700}.css` e `https://cdn.jsdelivr.net/npm/@fontsource/jetbrains-mono@5.3.0/{400..700}.css`

* **jQuery** (`v3.7.1`) e **jQuery Mask Plugin** (`v1.14.16`)
  * **Uso:** Só na página de Perfil. O plugin aplica a máscara `(00) 00000-0000` no telefone (`$("#telefone").mask(...)`), o jQuery atualiza o contador de caracteres da bio (`.on("input")`, `.text()`, `.toggleClass()`) e, ao salvar, mostra a data da última alteração com animação (`.hide().fadeIn(600)`).
  * **Inclusão (CDN):** `https://cdn.jsdelivr.net/npm/jquery@3.7.1/dist/jquery.min.js` e `https://cdn.jsdelivr.net/npm/jquery-mask-plugin@1.14.16/dist/jquery.mask.min.js`, carregados antes do `perfil.js`.

* **CSS:** CSS puro, sem pré-processador e sem passo de compilação
  * **Uso:** O CSS global `app/style.css` declara os Design Tokens do `docs/sdd.md` como variáveis do CSS no `:root` (`--cor-primaria`, `--fonte-base` etc.), entrega essas cores e fontes ao Bootstrap pelas variáveis dele (`--bs-body-bg`, `--bs-primary`, `--bs-btn-bg` etc.) e tem a estrutura comum (navbar, cards, formulários, estados). Cada página tem o seu próprio `.css` em `app/pages/<pagina>/`, que usa as mesmas variáveis e acrescenta só os estilos da tela.
  * **Ordem no HTML:** `bootstrap.min.css` → `app/style.css` (global) → CSS da página.

* **API Pública de Cotações:** [AwesomeAPI](https://docs.awesomeapi.com.br/api-de-moedas) (`v1`)
  * **Uso:** Consumo de cotações de moedas em tempo real para exibição no Dashboard.
  * **Endpoint:** `GET https://economia.awesomeapi.com.br/json/last/USD-BRL,EUR-BRL,BTC-BRL`

## 2. Modelo de Dados (Diagrama ER)

O Diagrama Entidade-Relacionamento (DER) abaixo representa a estrutura de dados persistida no `server/db.json`. Cada cliente enxerga apenas as próprias categorias e movimentações (filtro por `clienteId`). Nenhum valor exibido na interface é fixo no HTML: saldo, totais, percentuais, gráfico e notificações são calculados pelo JavaScript a partir destes registros.

```mermaid
erDiagram
    CLIENTE ||--o{ CATEGORIA : "cadastra"
    CLIENTE ||--o{ TRANSACAO : "registra"
    CATEGORIA |o--o{ TRANSACAO : "classifica"
    TRANSACAO ||--o| COMPROVANTE : "anexa"

    CLIENTE {
        int id PK "Gerado pelo JSON Server"
        string nome "Nome completo"
        string email "Login (único)"
        string senhaHash "SHA-256 da senha"
        string profissao "Opcional"
        string telefone "Opcional, (11) 98765-4321"
        string bio "Opcional, até 240 caracteres"
        string foto "Opcional: imagem 256x256 em Base64"
        object preferencias "Switches da US11"
        string criadoEm "Data/hora ISO"
        string atualizadoEm "Data/hora ISO"
    }

    CATEGORIA {
        int id PK "Gerado pelo JSON Server"
        int clienteId FK "Dono da categoria"
        string nome "Ex: Alimentação, Salário"
        string tipo "RECEITA ou DESPESA"
        string icone "Classe Bootstrap Icon (ex: bi-house)"
        float limite "Teto mensal (DESPESA) ou meta mensal (RECEITA)"
    }

    TRANSACAO {
        int id PK "Gerado pelo JSON Server"
        int clienteId FK "Dono da movimentação"
        int categoriaId FK "Pode ser null (categoria excluída)"
        string tipo "RECEITA ou DESPESA"
        float valor "Sempre positivo"
        string data "YYYY-MM-DD (futura = agendada)"
        string descricao "Ex: Mercado do bairro"
        string conta "Conta corrente, Pix, Cartão..."
        object comprovante "id, nome, tipo e tamanho (ou null)"
        string criadoEm "Data/hora ISO"
    }

    COMPROVANTE {
        int id PK "Gerado pelo JSON Server"
        int transacaoId FK "Movimentação dona do arquivo"
        int clienteId FK "Dono do arquivo"
        string nome "Nome original do arquivo"
        string tipo "image/jpeg, image/png ou application/pdf"
        int tamanho "Bytes (máximo 2 MB)"
        string conteudo "Arquivo em Base64 (data URL)"
    }
```

## 3. Dicionário de Dados
#### Clientes
Criados pela tela de cadastro (login.html → "Cadastre-se").

`id`: Identificador numérico gerado pelo JSON Server.

`nome`: Nome completo (validado por regex: nome e sobrenome).

`email`: E-mail de acesso, gravado em minúsculas e único no sistema.

`senhaHash`: Hash SHA-256 da senha (Web Crypto API). A senha em texto puro nunca é gravada.

`profissao`, `telefone`, `bio`: Dados do perfil (US10), editáveis em perfil.html.

`foto`: Foto de perfil reduzida para 256x256 em um `<canvas>` e salva em Base64. Sem foto, a interface mostra as iniciais do nome.

`preferencias`: `{ alertas, cotacoesAuto, lembreteComprovante }` (US11).

`criadoEm` / `atualizadoEm`: Datas usadas em "Membro desde" e "Última alteração".

> O saldo **não** é gravado: ele é sempre calculado (Receitas − Despesas) a partir das transações, para nunca ficar desatualizado.

#### Categorias
`clienteId`: Cliente dono da categoria.

`nome`: Título da categoria (não pode repetir para o mesmo tipo).

`tipo`: Entrada (RECEITA) ou saída (DESPESA).

`icone`: Classe do Bootstrap Icons (ex: bi-house).

`limite`: Para DESPESA é o teto de gastos do mês; para RECEITA é a meta de recebimento. A barra de progresso mostra (movimentado no mês ÷ limite).

#### Transações
`clienteId` / `categoriaId`: Chaves estrangeiras. Ao excluir uma categoria, as transações dela recebem `categoriaId: null` antes do DELETE, porque o JSON Server apaga em cascata os registros que apontam para o id excluído.

`tipo`: RECEITA ou DESPESA (sempre igual ao tipo da categoria).

`valor`: Valor absoluto; o sinal é definido pelo tipo.

`data`: Data no formato ISO. Despesas com data futura aparecem como "Agendada" e geram o alerta de vencimento.

`conta`: Forma de pagamento escolhida no modal.

`comprovante`: Resumo do arquivo anexado (`id`, `nome`, `tipo`, `tamanho`) ou `null`. O arquivo em si fica na coleção `comprovantes`, para a listagem de transações continuar leve.

#### Comprovantes
`transacaoId`: Transação dona do arquivo. Ao excluir a transação, o JSON Server apaga o comprovante junto (cascata).

`conteudo`: Arquivo em Base64 (data URL), lido com `FileReader`.

## 4. Rotas e Endpoints da API (JSON Server)
A API roda com `npm run api` em `http://localhost:3000`:

| Método | Rota | Uso |
|---|---|---|
| GET | `/clientes?email=:email` | Login e verificação de e-mail já cadastrado |
| POST | `/clientes` | Cadastro de conta |
| GET / PATCH | `/clientes/:id` | Carregar e editar perfil, foto, senha e preferências |
| GET | `/categorias?clienteId=:id` | Categorias do cliente |
| POST / PATCH / DELETE | `/categorias` · `/categorias/:id` | Cadastro, edição e exclusão de categorias |
| GET | `/transacoes?clienteId=:id` | Extrato, dashboard e notificações |
| POST / PATCH / DELETE | `/transacoes` · `/transacoes/:id` | Nova movimentação, edição, importação CSV e exclusão |
| GET / POST / DELETE | `/comprovantes/:id` · `/comprovantes` | Abrir, anexar e trocar comprovantes |

API pública: `GET https://economia.awesomeapi.com.br/json/last/USD-BRL,EUR-BRL,GBP-BRL` (cotações, com cache de 1 minuto no sessionStorage e tempo limite de 8 segundos).

## 5. Estrutura Inicial do Banco de Dados (db.json)
O banco começa **vazio**. Tudo o que aparece na aplicação é cadastrado pelas telas:

```JSON
{
  "clientes": [],
  "categorias": [],
  "transacoes": [],
  "comprovantes": []
}
```

## 6. Organização do JavaScript
Os scripts são **ES Modules** (`<script type="module">`), por isso a aplicação precisa ser aberta por um servidor (JSON Server ou Live Server), e não com duplo clique no arquivo.

| Arquivo | Responsabilidade |
|---|---|
| `app/service/api.service.js` | `fetch` com `async/await` para o JSON Server e a AwesomeAPI, com tratamento de erros |
| `app/index.js` | Sessão (sessionStorage/localStorage), proteção das páginas, navbar, hash da senha |
| `app/util/validacao.js` | Expressões regulares, máscaras de valor e telefone, mensagens de erro nos campos |
| `app/util/calculos.js` | Regras de negócio: saldo, totais do mês, uso do limite das categorias |
| `app/util/render.js` | Formatação (moeda, datas) e trechos de HTML reaproveitados |
| `app/service/notificacao.service.js` | Notificações do sininho geradas a partir dos dados |
| `app/util/comprovante.js` | Upload do comprovante (tipo, tamanho, arrastar e soltar) |
| `app/util/rotas.js` | Endereço de cada página (caminhos relativos, funcionam no Live Server, no JSON Server e no GitHub Pages) |
| `app/pages/<pagina>/<pagina>.js` | Código específico de cada tela, ao lado do seu `index.html` e `.css` |
