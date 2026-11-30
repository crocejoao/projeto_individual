#  Edgerunners: To the Moon

> **Be a legend.**

**Feito por um aluno SPTech**  
  João Vitor Serra Croce
      1° Semestre

> Um portal interativo inspirado no universo de *Cyberpunk: Edgerunners*.

## 📌 Sobre o projeto

**Edgerunners: To the Moon** é uma aplicação web full-stack desenvolvida como projeto individual da disciplina de Pesquisa e Inovação, do curso de Análise e Desenvolvimento de Sistemas da SPTech School.

Inspirado no anime [Cyberpunk: Edgerunners](https://www.netflix.com/title/81054853), o projeto tem como objetivo apresentar o universo da obra, seus personagens e a cidade de Night City, proporcionando uma experiência interativa tanto para quem ainda não conhece o anime quanto para os fãs.

Além das páginas informativas, a aplicação oferece uma área exclusiva para usuários cadastrados, com escolha de personagem favorito, questionário de perfil e uma dashboard com a apresentação dos resultados.

## 🎯 Objetivos

- Apresentar o universo de *Cyberpunk: Edgerunners* e seus personagens.
- Desenvolver uma aplicação web com identidade visual inspirada na estética cyberpunk.
- Implementar cadastro e autenticação de usuários.
- Permitir a escolha e alteração de personagem favorito.
- Desenvolver um quiz interativo para identificação de perfil.
- Apresentar os resultados por meio de uma dashboard integrada ao banco de dados.
- Aplicar conhecimentos de desenvolvimento front-end, back-end e modelagem de banco de dados.

## ⚡ Funcionalidades

### 🌆 Área pública

| Página | Descrição |
|---|---|
| **Home** | Apresentação do projeto, personagens David e Lucy e navegação principal. |
| **Sobre** | Informações sobre o anime, sua história e os valores representados pelo projeto. |
| **Mercenários** | Apresentação dos principais personagens da obra. |
| **Night City** | Exploração do universo e da cidade onde a história acontece. |

### 🔐 Área do usuário

| Funcionalidade | Descrição |
|---|---|
| **Cadastro** | Registro de usuário com validação dos dados e escolha de personagem favorito. |
| **Login** | Autenticação por e-mail e senha. |
| **Personagem favorito** | Escolha e alteração dinâmica do personagem favorito, com persistência no banco de dados. |
| **Quiz de perfil** | Questionário interativo com oito perguntas para identificar o perfil do usuário. |
| **Dashboard** | Apresentação dos resultados do questionário, indicadores e gráficos interativos. |

## 📊 Quiz e dashboard

Após realizar o login, o usuário pode responder ao questionário de perfil, composto por oito perguntas.

As respostas são enviadas à API e armazenadas no banco de dados. A partir delas, o sistema identifica a predominância entre os seguintes perfis:

- **Netrunner**
- **Mercenário**
- **Nômade**

Os resultados são apresentados em uma dashboard individual, que utiliza gráficos e indicadores visuais para representar a distribuição das respostas e as características predominantes do usuário.

A dashboard também apresenta informações relacionadas ao personagem favorito selecionado durante o cadastro.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| **HTML5** | Estruturação das páginas. |
| **CSS3** | Estilização, identidade visual e responsividade. |
| **JavaScript** | Validações, interatividade e comunicação com a API. |
| **Node.js** | Desenvolvimento do back-end e execução da API. |
| **MySQL** | Armazenamento e gerenciamento dos dados. |
| **Chart.js** | Construção dos gráficos da dashboard. |
| **Git e GitHub** | Versionamento e gerenciamento do código-fonte. |

## 🏗️ Arquitetura do projeto

A aplicação utiliza uma arquitetura dividida em front-end, back-end e banco de dados.

**Front-end:** responsável pela interface, navegação, formulários, questionário e apresentação dos resultados.

**Back-end:** desenvolvido em Node.js, organiza a comunicação por meio de uma API estruturada em três camadas:

- `routes`: define os endpoints e as rotas da aplicação.
- `controllers`: recebe as requisições, realiza validações e coordena as operações.
- `models`: executa as operações e consultas no banco de dados.

**Banco de dados:** desenvolvido em MySQL, armazena os dados dos usuários, personagens e resultados do questionário.

## 🗄️ Banco de dados

O banco de dados relacional é responsável pela persistência das informações utilizadas pela aplicação.

Entre os dados armazenados estão:

- Informações de cadastro dos usuários.
- Personagens disponíveis para seleção.
- Personagem favorito de cada usuário.
- Respostas e resultados do questionário.

A comunicação entre a aplicação e o banco de dados é realizada exclusivamente pelo back-end, por meio da API.

## 🌍 Objetivos de Desenvolvimento Sustentável (ODS)

O projeto também estabelece relações temáticas com os Objetivos de Desenvolvimento Sustentável da Organização das Nações Unidas (ONU).

E dentre as ODS (ONU) A décima foi a escolhida para estar representada no projeto:

| ODS | Objetivo |
|---|---|

| **ODS 10** | Redução das Desigualdades |


A relação é estabelecida principalmente por meio das críticas sociais presentes no universo cyberpunk, como desigualdade, exploração do trabalho, concentração de poder, degradação ambiental e desenvolvimento tecnológico sem responsabilidade social.

## ▶️ Como executar o projeto

### Pré-requisitos

- [Node.js](https://nodejs.org/)
- [MySQL](https://www.mysql.com/)
- Navegador moderno.

### 1. Clone o repositório

```bash
git clone https://github.com/crocejoao/projeto_individual.git
```

### 2. Acesse a pasta

```bash
cd projeto_individual
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Configure o banco de dados

Utilize o script SQL disponível em:

```text
src/database/script-edgerunners.sql
```

Configure a conexão com o MySQL de acordo com as configurações utilizadas pelo projeto.

**Importante:** não compartilhe ou versione senhas reais, credenciais ou outros dados sensíveis.

### 5. Inicie a aplicação

```bash
npm start
```

Após a inicialização, acesse a aplicação pelo endereço local disponibilizado pelo servidor.

## 🎨 Identidade visual

A interface utiliza elementos visuais inspirados na estética de *Cyberpunk: Edgerunners*, com:

- Fundo escuro e atmosfera futurista.
- Destaques em ciano e rosa neon.
- Tipografia inspirada no universo cyberpunk.
- Elementos geométricos e efeitos visuais.
- Apresentação temática dos personagens e de Night City.

## 🎓 Contexto acadêmico

**Instituição:** SPTech School  
**Curso:** Análise e Desenvolvimento de Sistemas  
**Turma:** 1ADSB — 1º semestre  
**Disciplina:** Pesquisa e Inovação  
**Modalidade:** Projeto individual  
**Ano:** 2026

---

<p align="center">
  <strong>EDGERUNNERS: TO THE MOON</strong><br>
  <em>There is no happy ending in Night City.</em>
</p>
