<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,100:3b1220&height=140&section=header&text=Protractor%20E2E&fontSize=46&fontColor=e6edf3&fontAlignY=45&desc=Testes%20end-to-end%20do%20SGPD%20com%20Page%20Objects&descSize=16&descAlignY=72&descColor=f7768e" alt="Protractor E2E" />

<br/>

<img src="https://img.shields.io/badge/Protractor-5.x-0d1117?style=for-the-badge&logo=angular&logoColor=E23237" />
<img src="https://img.shields.io/badge/Jasmine-0d1117?style=for-the-badge&logo=jasmine&logoColor=8A4182" />
<img src="https://img.shields.io/badge/JavaScript-0d1117?style=for-the-badge&logo=javascript&logoColor=F7DF1E" />
<img src="https://img.shields.io/badge/Chrome-0d1117?style=for-the-badge&logo=googlechrome&logoColor=4285F4" />
<img src="https://img.shields.io/badge/Faker-0d1117?style=for-the-badge&logo=npm&logoColor=CB3837" />

</div>

---

## 📖 Sobre

Base de conhecimento com **testes end-to-end em [Protractor](https://www.protractortest.org/)** para o **SGPD** (Sistema de Gerenciamento de Processos e Documentos).

Os testes seguem o padrão **Page Objects**, usam **Faker** para gerar dados e rodam no **Chrome** com `directConnect`, sem precisar de um servidor Selenium.

> [!IMPORTANT]
> O Protractor foi descontinuado pela equipe do Angular em 2023. Este repositório fica como **referência de estudo**.

---

## 🧪 Suítes de teste

As specs rodam **nesta ordem**, definida no `protractor.conf.js`:

| # | Suíte | Spec |
|:-:|---|---|
| 1 | 🏠 Home | `home.spec.js` |
| 2 | 🔐 Login | `login.spec.js` |
| 3 | 👤 Permissões por Pessoa | `permissaoPessoa.spec.js` |
| 4 | 🏢 Permissões por Lotação | `permissaoLotacao.spec.js` |
| 5 | 📝 Criar Processo | `criaProcessoPage.spec.js` |
| 6 | 📎 Adicionar Anexo | `addAnexoPage.spec.js` |
| 7 | 📤 Despachar Processo | `despachaProcesso.spec.js` |
| 8 | 📦 Remessas | `remessaPage.spec.js` |

---

## 📁 Estrutura

```
Protractor/
├── specs/                 # casos de teste (*.spec.js)
├── page-objects/          # mapeamento das páginas (*.po.js)
├── helpers/               # funções e dados compartilhados
├── files/                 # arquivos usados nos testes (ex.: anexo PDF)
├── protractor.conf.js     # configuração do Protractor
└── package.json
```

---

## ✅ Pré-requisitos

- [Node.js](https://nodejs.org/) e npm
- Google Chrome
- Aplicação **SGPD** rodando localmente em `http://localhost:3000`
- Usuário de teste com:
  - **todos os perfis** do SGU no SGPD
  - permissão para **`Criar processo geral`**

---

## 🚀 Como executar

### 1. Instale o Protractor

```bash
protractor --version          # verifica se já está instalado
npm install -g protractor     # instala, se necessário
```

### 2. Atualize o WebDriver

```bash
webdriver-manager update
```

### 3. Instale as dependências

Na pasta onde está o `protractor.conf.js`:

```bash
npm install
```

### 4. Configure as credenciais de login

Adicione ao final do seu `~/.zshrc` (ou `~/.bash_profile`, se usar Bash):

```bash
export PROTRACTOR_USUARIO="seu-usuario-do-AD-de-teste"
export PROTRACTOR_SENHA="sua-senha-do-AD-de-teste"
```

Depois recarregue o arquivo:

```bash
source ~/.zshrc
```

### 5. Suba a aplicação

```bash
rails s    # inicia o SGPD na porta 3000
```

### 6. Rode os testes

```bash
protractor
```

> [!TIP]
> Para interromper a execução na primeira falha, use `PROTRACTOR_FAIL_FAST=true protractor`.

O resultado também é salvo em `resultado-protractor.json`.

---

## 🛠️ Tecnologias

| Ferramenta | Uso |
|---|---|
| [Protractor](https://www.protractortest.org/) | Framework de testes E2E |
| [Jasmine](https://jasmine.github.io/) | Estrutura dos testes (`describe` / `it`) |
| [jasmine-spec-reporter](https://github.com/bcaudan/jasmine-spec-reporter) | Saída organizada no terminal |
| [protractor-helper](https://github.com/wlsf82/protractor-helper) | Esperas e ações mais robustas |
| [Faker](https://github.com/Marak/faker.js) | Geração de dados de teste |

---

<div align="center">

Feito por **[Douglas](https://github.com/lichyot)** 🧪

<a href="https://www.linkedin.com/in/douglas-ferreira-ti/"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iIzdhYTJmNyIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOTQgMS42MzctMi4xMTUgMy4zNjgtMi4xMTUgMy42MDIgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg%3D%3D" /></a>
<a href="https://github.com/lichyot"><img src="https://img.shields.io/badge/GitHub-0d1117?style=flat-square&logo=github&logoColor=white" /></a>

</div>
