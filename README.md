<h1 align="center">Biblioteca de Mangás</h1>

<p align="center">
  Aplicação completa para catalogar e ler mangás: uma API REST em FastAPI e um site de leitura em React, com catálogo, ranking, leitor de capítulos e área de administrador.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi" alt="FastAPI" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-funcional-brightgreen?style=for-the-badge" alt="Funcional" />
  <a href="https://github.com/ViktorHSO/biblioteca-de-mangas/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/ViktorHSO/biblioteca-de-mangas/ci.yml?branch=main&style=for-the-badge&label=CI" alt="CI" /></a>
</p>

<p align="center">
  <a href="https://biblioteca-de-mangas.onrender.com"><b>Abrir o site</b></a>
  &nbsp;·&nbsp;
  <a href="https://biblioteca-de-mangas-api.onrender.com/docs"><b>Documentação da API (Swagger)</b></a>
</p>

> **Projeto funcional:** a API e o site de leitura estão completos e testados. As próximas melhorias estão em [Próximos passos](#proximos-passos).

> O site e a API estão no plano gratuito do Render: se ninguém acessou nos últimos 15 minutos, a primeira visita pode levar uns 30 segundos para carregar.

<p align="center">
  <img src="docs/screenshots/home.png" alt="Página inicial com banner de destaques, novos capítulos e séries em alta" width="900" />
</p>

---

## Sobre o projeto

O **Biblioteca de Mangás** é um projeto pessoal criado para organizar e consultar uma coleção de mangás: título, autor, gênero, sinopse, status de leitura (quero ler / lendo / concluído) e os capítulos de cada obra.

O visual segue o estilo dos sites de leitura de mangá: página inicial com destaques e lançamentos, catálogo com filtros, ranking e um leitor de capítulos em rolagem vertical. Qualquer pessoa pode navegar e ler; só o administrador cadastra e edita.

O objetivo é praticar o desenvolvimento de uma aplicação completa, do banco de dados à interface, com atenção a segurança, testes e organização de código — servindo também como projeto de portfólio.

## Funcionalidades

**Site (React)**
- Página inicial com banner de destaques, novos capítulos, séries em alta e adicionadas recentemente
- Catálogo com busca, filtros (gênero, status, tipo), ordenação e paginação guardados na URL
- Busca rápida com o atalho **Ctrl+K**, navegável pelo teclado
- Ranking das séries mais vistas e página de lançamentos
- Leitor de capítulos em rolagem vertical, com anterior/próximo pelas setas **← →** e progresso de leitura salvo
- Área do administrador: cadastro, edição e exclusão de mangás e capítulos, com a capa e as páginas escolhidas do computador ou por link
- Site em **português, inglês e espanhol**: seletor de idioma no cabeçalho (a escolha fica salva no navegador)
- Layout responsivo com menu para celular, carregamento com *skeletons* e avisos de sucesso/erro

**API (FastAPI)**
- CRUD completo de mangás e capítulos (1:N), com as páginas de imagem de cada capítulo
- Envio de capas (até 5 MB) e de páginas de capítulos (até 10 MB cada, em lotes), em JPG, PNG ou WEBP, com o tipo conferido pelo conteúdo do arquivo
- Busca com filtros combináveis (título, autor, gênero, status, tipo), ordenação e paginação
- Título e sinopse traduzíveis por mangá e gêneros traduzidos automaticamente, no idioma do cabeçalho `Accept-Language`
- Ranking por visualizações, destaques, mangás atualizados, lançamentos e lista de gêneros
- Login de administrador com JWT: leitura pública, escrita protegida
- Servidor **MCP** em `/mcp` ([fastapi-mcp](https://github.com/tadata-org/fastapi_mcp)): assistentes de IA compatíveis podem consultar o catálogo e cadastrar mangás e capítulos
- Testes automatizados com pytest (SQLite e MySQL/MariaDB)
- Documentação automática via Swagger

## Capturas de tela

<table>
  <tr>
    <td width="50%"><b>Catálogo com busca e filtros</b><br /><img src="docs/screenshots/catalogo.png" alt="Catálogo de séries com busca, filtros de gênero, status e tipo e ordenação" /></td>
    <td width="50%"><b>Página do mangá</b><br /><img src="docs/screenshots/manga.png" alt="Página de um mangá com capa, gêneros, sinopse e lista de capítulos" /></td>
  </tr>
  <tr>
    <td><b>Busca rápida (Ctrl+K)</b><br /><img src="docs/screenshots/busca-rapida.png" alt="Janela de busca rápida com resultados enquanto se digita" /></td>
    <td><b>Ranking das séries mais vistas</b><br /><img src="docs/screenshots/ranking.png" alt="Ranking com posição, capa, gêneros e visualizações" /></td>
  </tr>
  <tr>
    <td><b>Área do administrador: capa enviada do computador</b><br /><img src="docs/screenshots/cadastro.png" alt="Formulário de edição do mangá com a capa escolhida do computador e pré-visualização" /></td>
    <td align="center"><b>No celular</b><br /><img src="docs/screenshots/celular.png" alt="Página inicial no celular" width="150" /></td>
  </tr>
</table>

<sub>As capas que aparecem nas imagens pertencem aos respectivos autores e editoras e foram usadas apenas para demonstrar a interface.</sub>

## Tecnologias utilizadas

**Back-end**
- [Python](https://www.python.org/)
- [FastAPI](https://fastapi.tiangolo.com/)
- [SQLAlchemy](https://www.sqlalchemy.org/) (ORM)
- [Pydantic](https://docs.pydantic.dev/) (validação de dados)
- [MySQL](https://www.mysql.com/) (banco de dados)
- [PyJWT](https://pyjwt.readthedocs.io/) + [bcrypt](https://pypi.org/project/bcrypt/) (autenticação)
- [SlowAPI](https://slowapi.readthedocs.io/) (limite de requisições)
- [fastapi-mcp](https://github.com/tadata-org/fastapi_mcp) (servidor MCP a partir das rotas da API)
- [pytest](https://docs.pytest.org/) (testes)

**Front-end**
- [React](https://react.dev/) 19
- [Vite](https://vite.dev/) (build e servidor de desenvolvimento)
- [Tailwind CSS](https://tailwindcss.com/) v4 (estilos)
- [React Router](https://reactrouter.com/) (rotas)
- [Axios](https://axios-http.com/) (requisições à API)
- [ESLint](https://eslint.org/) com as regras de hooks do React

## Estrutura do projeto

```
biblioteca-de-mangas/
├── backend/
│   ├── app/
│   │   ├── main.py          # ponto de entrada da API
│   │   ├── mcp.py           # servidor MCP (ferramentas expostas e autenticação)
│   │   ├── database.py      # conexão com o MySQL
│   │   ├── criar_admin.py   # script para criar o administrador
│   │   ├── core/            # configurações, segurança (JWT/bcrypt) e rate limit
│   │   ├── models/          # tabelas (SQLAlchemy)
│   │   ├── schemas/         # validação de dados (Pydantic)
│   │   ├── routers/         # rotas da API
│   │   └── crud/            # funções de acesso ao banco
│   ├── migrations/          # scripts SQL para atualizar um banco já existente
│   ├── uploads/             # capas e páginas enviadas pelo site (criada sozinha, fora do Git)
│   ├── tests/               # testes automatizados (pytest)
│   ├── .env.example         # modelo das variáveis de ambiente
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── api/             # chamadas à API (axios, token e sessão expirada)
│   │   ├── components/      # peças reaproveitáveis (cards, formulários, busca rápida...)
│   │   ├── context/         # login do administrador e avisos (toasts)
│   │   ├── hooks/           # carregamento de dados e atalho Ctrl+K
│   │   ├── pages/           # uma página por rota
│   │   └── utils/           # datas, números, URL e opções compartilhadas
│   └── .env.example         # endereço da API
└── docs/screenshots/        # imagens deste README
```

## Como rodar o projeto

### Com Docker (mais rápido)

Com o [Docker](https://www.docker.com/) instalado, um comando sobe o MySQL, a API e o site:

```bash
copy .env.example .env     # Windows (Mac/Linux: cp .env.example .env)
# preencha a SECRET_KEY no .env (o comando para gerar está no próprio arquivo)
docker compose up --build
```

- Site: `http://localhost:5173`
- API e Swagger: `http://localhost:8000/docs`

Para criar o administrador, com os containers rodando:

```bash
docker compose exec api python -m app.criar_admin
```

O banco e as imagens enviadas ficam em volumes do Docker e continuam lá depois de `docker compose down`. Para apagar tudo, use `docker compose down -v`.

### Sem Docker

#### Pré-requisitos
- Python 3.12+
- MySQL rodando localmente
- Node.js (para o front-end)

#### Back-end

```bash
cd backend
python -m venv venv
venv\Scripts\activate      # Windows
# source venv/bin/activate   # Mac/Linux

pip install -r requirements.txt
```

Crie o banco no MySQL:

```sql
CREATE DATABASE biblioteca_mangas;
```

Copie o modelo de variáveis de ambiente e preencha os valores:

```bash
copy .env.example .env     # Windows
# cp .env.example .env     # Mac/Linux
```

A `SECRET_KEY` pode ser gerada com:

```bash
python -c "import secrets; print(secrets.token_urlsafe(64))"
```

> A API não inicia sem uma `SECRET_KEY` segura. O arquivo `.env` fica fora do Git.

Se o banco já existia antes desta versão, rode o script `backend/migrations/001_estilo_olympus_e_admin.sql` (ele só adiciona colunas e tabelas, sem apagar dados).

As traduções (`002_traducoes.sql`) são aplicadas sozinhas quando a API inicia: a tabela `manga_traducoes` é criada e os mangás já cadastrados ficam marcados como escritos em espanhol. O script existe para quem preferir rodar à mão.

Crie o administrador (a senha é digitada sem aparecer na tela):

```bash
python -m app.criar_admin
```

Para usar como capa as imagens de uma pasta, com o nome do arquivo igual ao título do mangá (maiúsculas e acentos não importam):

```bash
python -m app.importar_capas "C:\caminho\da\pasta"
```

As capas e páginas enviadas pelo site ficam em `backend/uploads/` (fora do Git).

Rode a API:

```bash
uvicorn app.main:app --reload
```

A documentação interativa (Swagger) fica disponível em `http://127.0.0.1:8000/docs`. Para testar as rotas protegidas por lá, faça login em `POST /auth/login`, copie o `access_token` e cole no botão **Authorize**.

#### Testes

```bash
pip install -r requirements-dev.txt
pytest
```

Os testes usam um banco SQLite temporário, sem tocar no MySQL.

#### Front-end

```bash
cd frontend
npm install
copy .env.example .env     # Windows (Mac/Linux: cp .env.example .env)
npm run dev
```

O site abre em `http://localhost:5173`. Para entrar como administrador, clique em **Entrar** e use o usuário criado com `python -m app.criar_admin`.

| Variável | Para que serve | Padrão |
|---|---|---|
| `VITE_API_URL` | Endereço da API | `http://127.0.0.1:8000` |

Outros comandos: `npm run lint` (verifica o código) e `npm run build` (gera a versão de produção em `dist/`).

### Atalhos do site

| Atalho | Onde | O que faz |
|---|---|---|
| `Ctrl` + `K` | qualquer página | Abre a busca rápida (`↑` `↓` escolhem, `Enter` abre, `Esc` fecha) |
| `←` / `→` | leitor | Capítulo anterior / próximo |

## Endpoints principais

A coluna **Auth** indica as rotas que exigem login de administrador (`Authorization: Bearer <token>`)

| Método | Rota | Auth | Descrição |
|---|---|:---:|---|
| POST | `/auth/login` |  | Login do administrador (retorna o token JWT) |
| GET | `/auth/me` | Sim | Dados do administrador logado |
| GET | `/mangas/` |  | Lista mangás (filtros, ordenação e paginação) |
| GET | `/mangas/ranking` |  | Mais vistos |
| GET | `/mangas/destaques` |  | Mangás em destaque |
| GET | `/mangas/atualizados` |  | Mangás com capítulo novo, com os 2 últimos capítulos |
| GET | `/mangas/generos` |  | Lista de gêneros cadastrados |
| GET | `/mangas/{id}` |  | Mangá com a lista de capítulos |
| GET | `/mangas/{id}/edicao` | Sim | Mangá como foi cadastrado (texto original + traduções) |
| POST | `/mangas/` | Sim | Cadastra um mangá |
| PUT | `/mangas/{id}` | Sim | Atualiza um mangá |
| POST | `/mangas/{id}/capa` | Sim | Envia a imagem da capa (`multipart/form-data`, campo `arquivo`) |
| DELETE | `/mangas/{id}` | Sim | Remove um mangá (e seus capítulos) |
| POST | `/mangas/{id}/visualizar` |  | Conta uma visualização |
| GET | `/capitulos/recentes` |  | Últimos capítulos lançados (paginado) |
| GET | `/capitulos/manga/{manga_id}` |  | Capítulos de um mangá |
| GET | `/capitulos/{id}` |  | Capítulo com páginas e navegação (anterior/próximo) |
| POST | `/capitulos/` | Sim | Cadastra um capítulo |
| PUT | `/capitulos/{id}` | Sim | Atualiza um capítulo |
| PUT | `/capitulos/{id}/paginas` | Sim | Define as páginas (URLs das imagens) |
| POST | `/capitulos/{id}/paginas/arquivos` | Sim | Envia imagens de páginas, acrescentadas no fim (`multipart/form-data`, campo `arquivos`) |
| DELETE | `/capitulos/{id}` | Sim | Remove um capítulo |
| POST | `/capitulos/{id}/visualizar` |  | Conta uma leitura |

## Servidor MCP

A API também é um servidor [MCP](https://modelcontextprotocol.io) (Model Context Protocol), montado em `/mcp` com o [fastapi-mcp](https://github.com/tadata-org/fastapi_mcp). Com ele, um assistente de IA compatível (como o Claude) chama as rotas da API como ferramentas, com os mesmos schemas e validações do Swagger.

**Ferramentas expostas**

| Consulta | Cadastro e edição |
|---|---|
| `listar_mangas`, `buscar_manga`, `dados_do_manga_para_edicao`, `listar_generos`, `listar_capitulos_do_manga`, `buscar_capitulo` | `criar_manga`, `atualizar_manga`, `criar_capitulo`, `atualizar_capitulo`, `definir_paginas_do_capitulo` |

Ficam de fora o login, as exclusões, os envios de arquivo e os contadores de visualização. Capas e páginas entram por link.

**Como ligar**

1. Gere uma chave: `python -c "import secrets; print(secrets.token_urlsafe(48))"`
2. Defina a variável `MCP_API_KEY` na API (arquivo `backend/.env`, ou *Environment* no Render). Sem ela, o `/mcp` não existe.
3. No cliente MCP, use o endereço `https://<sua-api>/mcp` com o cabeçalho `Authorization: Bearer <MCP_API_KEY>`. No Claude: *Customize > Connectors > Add > Custom > Web*, e a chave em *Request headers*.

A chave dá acesso de administrador às ferramentas de escrita, então trate-a como uma senha. Para revogar, troque o valor da variável.

## Segurança

**API**
- Senhas guardadas apenas como hash **bcrypt**; login com token **JWT** assinado e com expiração.
- Servidor MCP desligado por padrão; quando ligado, exige uma chave própria (comparada em tempo constante) e expõe só uma lista fechada de rotas, sem exclusões.
- Rotas de escrita protegidas; leitura pública.
- Validação de todos os dados de entrada (tamanhos, valores permitidos, campos extras recusados).
- URLs de imagens aceitas só com `http`/`https`, bloqueando `javascript:` e `data:` (XSS).
- Upload de imagens só para o administrador, com limite de tamanho conferido antes de receber o arquivo, tipo identificado pelos primeiros bytes (SVG e outros formatos recusados) e nome aleatório gerado pela API. Num envio de várias páginas, ou entram todas, ou nenhuma; imagens removidas ou de capítulos excluídos são apagadas do disco.
- Consultas via ORM (sem SQL montado à mão) e curingas `%`/`_` escapados nas buscas.
- Limite de tentativas de login e de contagem de visualizações por IP.
- CORS restrito às origens configuradas e cabeçalhos de segurança nas respostas.
- Erros internos não expõem detalhes do servidor.
- Segredos só em variáveis de ambiente; dependências com versões fixadas e auditadas com `pip-audit` e `npm audit`.

**Site**
- Token guardado no `sessionStorage` (some ao fechar a aba) e descartado automaticamente quando a API responde 401.
- Páginas de administrador bloqueadas sem login (a proteção de verdade continua na API).
- Nenhum HTML vindo da API é injetado na página (sem `dangerouslySetInnerHTML`); imagens só de endereços `http`/`https`.
- Parâmetros lidos da URL (filtros, página) validados contra os valores aceitos antes de chegar à API.
- Imagens externas carregadas sem enviar o endereço de origem (`referrer`), e links externos com `rel="noopener noreferrer"`.

<a id="proximos-passos"></a>

## Próximos passos

- [x] Interface completa em React (estilo site de leitura, com leitor de capítulos)
- [x] Autenticação de administrador
- [x] Catálogo, ranking, lançamentos e busca rápida
- [x] Upload da imagem de capa pelo computador
- [x] Upload das páginas dos capítulos pelo computador
- [ ] Contas de leitor, com progresso de leitura sincronizado entre dispositivos
- [ ] Testes automatizados do front-end (Vitest + Testing Library)
- [x] Integração contínua (GitHub Actions rodando os testes em SQLite e MySQL, o lint e o build)
- [x] Docker Compose para subir banco, API e site com um comando
- [x] Deploy da API e do site (Render + TiDB Cloud)
- [x] Site em português, inglês e espanhol
- [x] Servidor MCP para cadastrar pelo assistente de IA

## Autor

**Victor Hugo Sousa Oliveira**

[GitHub](https://github.com/ViktorHSO)
