# Elo Urbano

> **O mercado local na palma da sua mão.**
> Plataforma que conecta consumidores a pequenos comerciantes, produtores e prestadores de serviço da sua região, com geolocalização e catálogo digital.

Projeto Integrador · Fatec Matão "Luiz Marchesan"
Curso / semestre: _preencher_

---

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Links](#links)
- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Arquitetura](#arquitetura)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Como rodar localmente](#como-rodar-localmente)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Endpoints da API](#endpoints-da-api)
- [Banco de dados](#banco-de-dados)
- [Deploy](#deploy)
- [Segurança](#segurança)
- [Equipe](#equipe)
- [Roadmap](#roadmap)

---

## Sobre o projeto

### O problema

Muitos pequenos negócios locais (comerciantes, produtores e prestadores de serviço) têm dificuldade de crescer porque não têm acesso a ferramentas de divulgação, tecnologia e canais de venda. As grandes empresas dominam o ambiente digital, e os pequenos dependem quase só do boca a boca. Do outro lado, os consumidores não encontram com facilidade os produtos locais e acabam recorrendo a aplicativos grandes por praticidade.

### O objetivo

Desenvolver uma plataforma de apoio a consumidores e pequenos comerciantes locais que:

- amplie a **visibilidade** do pequeno produtor;
- **conecte** quem consome a quem vende ou presta serviço, sem intermediários;
- priorize negócios **próximos** ao consumidor, usando geolocalização.

### Público-alvo

- **Fornecedores:** pequenos produtores, comerciantes e prestadores de serviço que querem divulgar melhor o negócio.
- **Clientes:** consumidores que querem encontrar produtores e serviços locais da sua cidade ou região.

### Objetivos de Desenvolvimento Sustentável

- **ODS 10 – Redução das Desigualdades:** dá aos pequenos negócios acesso a ferramentas digitais que hoje só as grandes empresas têm.
- **ODS 15 – Vida Terrestre:** incentiva o consumo local e cadeias de consumo mais curtas.

---

## Links

| Recurso | Endereço |
|---|---|
| Site (GitHub Pages) | https://elourbano.github.io/elo-urbano-api/ |
| API (Render) | https://elo-urbano-api.onrender.com |
| Status da API | https://elo-urbano-api.onrender.com/api/saude |
| Quadro de issues | https://github.com/orgs/elourbano/projects/2 |

> A API usa o plano gratuito do Render, que "dorme" sem uso. O primeiro acesso depois de um tempo parado pode levar cerca de 1 minuto.

---

## Funcionalidades

### Entregues nesta fase

- Página inicial de apresentação do projeto (problema, solução, personas e inscrição).
- **Cadastro de clientes**, com criação de login no Firebase Authentication e perfil no Firestore.
- **Cadastro de fornecedores**, com validação de CNPJ e gravação no Firestore.
- Preenchimento automático de endereço pelo CEP.
- Localização do fornecedor no mapa, com latitude e longitude automáticas.
- Captura da localização do cliente por GPS.
- Validação dos dados na API (CPF, CNPJ, e-mail, telefone, CEP, UF e coordenadas).
- Tratamento padronizado de erros, com mensagens claras para o usuário.

### Planejadas

- Login de clientes e fornecedores.
- Painel do vendedor: editar perfil e anunciar produtos.
- Catálogo digital do vendedor (localização, horários, contatos e portfólio).
- Busca por proximidade e mapa interativo com os negócios cadastrados.

### Fora do escopo desta fase

- Transações financeiras dentro do aplicativo.
- Logística e entregas.
- Gestão de pedidos.

---

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Front-end | HTML, CSS e JavaScript puro |
| API | Node.js, Express 5 |
| Banco de dados | Firebase Firestore |
| Autenticação | Firebase Authentication (e-mail e senha) |
| Acesso ao Firebase | `firebase-admin` (SDK de administrador, no servidor) |
| Outras bibliotecas | `cors`, `dotenv` |
| Serviços externos | ViaCEP (endereço pelo CEP), OpenStreetMap e Nominatim (mapa e coordenadas) |
| Hospedagem | GitHub Pages (site) e Render (API) |

---

## Arquitetura

O navegador **não fala direto com o Firebase**. Ele envia os dados para a API, e só a API grava no banco.

```
Navegador (GitHub Pages)  →  API (Render)  →  Firebase (Authentication + Firestore)
```

A API segue uma arquitetura em camadas. Cada camada tem uma única responsabilidade:

```
Rota  →  Controller  →  Service  →  Repository  →  Firebase
                          ↑
                        Model
```

| Camada | Responsabilidade |
|---|---|
| **Rota** | Liga cada endereço da API ao seu controller |
| **Controller** | Recebe a requisição, chama o Service e devolve a resposta HTTP |
| **Service** | Regras de negócio (idade mínima, CPF e CNPJ únicos, criação do login) |
| **Repository** | Única camada que acessa o Firestore e o Authentication |
| **Model** | Representa a entidade e valida o formato dos dados |
| **Middlewares e erros** | Tratamento centralizado de erros (`AppError` e `errorHandler`) |

Quando o cadastro de um cliente falha ao salvar o perfil, o Service desfaz o login que acabou de criar. Assim não ficam usuários sem perfil.

---

## Estrutura de pastas

```
elo-urbano-api/
├── docs/                          # Site publicado no GitHub Pages
│   ├── index.html                 # Página inicial
│   ├── cadastro-cliente.html      # Formulário de cliente
│   ├── cadastro-cliente.js
│   ├── cadastro-fornecedor.html   # Formulário de fornecedor
│   ├── cadastro-fornecedor.js
│   ├── cadastro.css               # Estilo dos formulários
│   ├── css/style.css              # Estilo da página inicial
│   ├── js/script.js               # Comportamento da página inicial
│   └── *.png                      # Imagens
├── src/
│   ├── app.js                     # Configuração do Express (CORS, rotas)
│   ├── config/conn.js             # Conexão com o Firebase
│   ├── routes/                    # ClienteRoutes.js, FornecedorRoutes.js
│   ├── controllers/               # ClienteController.js, FornecedorController.js
│   ├── services/                  # ClienteService.js, FornecedorService.js
│   ├── repositories/              # ClienteRepository.js, FornecedorRepository.js, AuthRepository.js
│   ├── models/                    # Cliente.js, Fornecedor.js
│   ├── middlewares/errorHandler.js
│   ├── errors/AppError.js
│   └── utils/validadores.js       # CPF, CNPJ, e-mail, datas
├── server.js                      # Ponto de entrada
├── package.json
├── .env.example                   # Modelo das variáveis de ambiente
└── .gitignore
```

---

## Como rodar localmente

### Pré-requisitos

- [Node.js](https://nodejs.org/) 18 ou superior (desenvolvido e testado na versão 22).
- Um projeto no [Firebase](https://console.firebase.google.com/).
- [Git](https://git-scm.com/) e o VS Code com a extensão **Live Server**.

### 1. Configure o Firebase

1. Crie um projeto no console do Firebase.
2. Em **Authentication → Método de login**, ative **E-mail/senha**.
3. Em **Firestore Database**, crie o banco.
4. Em **Configurações do projeto → Contas de serviço**, clique em **Gerar nova chave privada** e salve o arquivo como `serviceAccountKey.json` na raiz do projeto.
5. Nas regras do Firestore, bloqueie o acesso direto de clientes (`allow read, write: if false;`). Só a API acessa o banco.

### 2. Instale e configure

```bash
git clone https://github.com/elourbano/elo-urbano-api.git
cd elo-urbano-api
npm install
```

Crie o arquivo `.env` a partir do modelo e ajuste os valores:

```bash
# Linux / macOS
cp .env.example .env

# Windows (PowerShell)
copy .env.example .env
```

### 3. Inicie a API

```bash
npm run dev
```

Confira em http://localhost:3000/api/saude. Deve aparecer `{"status":"ok","projeto":"Elo Urbano"}`.

### 4. Abra o site

No VS Code, clique com o botão direito em `docs/index.html` e escolha **Open with Live Server**. O endereço deve começar com `127.0.0.1:5500` ou `localhost:5500`. Quando a página roda nesses endereços, ela envia os formulários para a API local (`http://localhost:3000`).

> **Importante:** não abra os arquivos HTML com duplo clique. Nesse modo o navegador bloqueia a chamada à API.

---

## Variáveis de ambiente

| Variável | Obrigatória | Descrição |
|---|---|---|
| `PORT` | Não | Porta da API. Padrão: `3000`. O Render define sozinho. |
| `FRONTEND_URL` | Sim | Lista de endereços do site que podem chamar a API (CORS), separados por vírgula. |
| `FIREBASE_SERVICE_ACCOUNT_PATH` | Uma das duas | Caminho do arquivo da chave de serviço (uso local). |
| `FIREBASE_SERVICE_ACCOUNT_JSON` | Uma das duas | Conteúdo inteiro da chave de serviço, em texto (uso em deploy). Tem prioridade sobre o caminho. |

Exemplo de `FRONTEND_URL`:

```
http://localhost:5500,http://127.0.0.1:5500,https://elourbano.github.io
```

Regras para o `FRONTEND_URL`:

- Use só o domínio, **sem barra final e sem pasta** (`https://elourbano.github.io`, e não `https://elourbano.github.io/elo-urbano-api/`).
- O navegador compara letra por letra. Se o endereço do site mudar, acrescente o novo à lista.
- Escreva como texto simples, sem colchetes nem parênteses.

---

## Endpoints da API

URL base: `https://elo-urbano-api.onrender.com`

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/api/saude` | Verifica se a API está no ar |
| `POST` | `/api/clientes` | Cadastra um cliente |
| `POST` | `/api/fornecedores` | Cadastra um fornecedor |

As rotas de cadastro só aceitam `POST`. Abertas no navegador (que faz `GET`), elas respondem "rota não encontrada".

### `POST /api/clientes`

Cria o login no Firebase Authentication e o perfil na coleção `clientes`.

```json
{
  "nomeCompleto": "Maria da Silva",
  "cpf": "529.982.247-25",
  "dataNascimento": "1995-05-10",
  "email": "maria@exemplo.com",
  "telefone": "(16) 99999-1234",
  "senha": "minhasenha123",
  "confirmarSenha": "minhasenha123",
  "cep": "15990-000",
  "cidade": "Matão",
  "estado": "SP",
  "latitude": "-21.6029",
  "longitude": "-48.3652"
}
```

| Campo | Obrigatório | Regra |
|---|---|---|
| `nomeCompleto` | Sim | Nome e sobrenome |
| `cpf` | Não | Se enviado, precisa ser válido e único |
| `dataNascimento` | Sim | Formato `AAAA-MM-DD`. Idade mínima: 18 anos |
| `email` | Sim | Válido e único |
| `telefone` | Sim | DDD + número (10 ou 11 dígitos) |
| `senha` e `confirmarSenha` | Sim | Mínimo de 8 caracteres e iguais |
| `cep` | Sim | 8 dígitos |
| `cidade` e `estado` | Sim | UF válida |
| `latitude` e `longitude` | Não | Devem ser enviadas juntas |

Resposta de sucesso (`201`):

```json
{
  "mensagem": "Conta criada com sucesso! Bem-vindo ao Elo Urbano.",
  "cliente": {
    "uid": "abc123...",
    "nomeCompleto": "Maria da Silva",
    "email": "maria@exemplo.com",
    "cidade": "Matão",
    "estado": "SP"
  }
}
```

### `POST /api/fornecedores`

Grava o fornecedor na coleção `fornecedores`. O CNPJ é o ID do documento.

```json
{
  "razaoSocial": "Padaria do João LTDA",
  "nomeFantasia": "Padaria do João",
  "cnpj": "11.222.333/0001-81",
  "inscricaoEstadual": "",
  "segmento": "Alimentação e Bebidas",
  "cep": "15910-089",
  "rua": "Rua das Flores",
  "numero": "120",
  "bairro": "Centro",
  "cidade": "Monte Alto",
  "estado": "SP",
  "pais": "Brasil",
  "latitude": "-21.2610",
  "longitude": "-48.4970",
  "responsavel": "João da Silva",
  "telefone": "(16) 3222-1234",
  "whatsapp": "",
  "email": "contato@padaria.com"
}
```

| Campo | Obrigatório | Regra |
|---|---|---|
| `razaoSocial` e `nomeFantasia` | Sim | Texto |
| `cnpj` | Sim | Válido e único. Aceita o formato numérico e o alfanumérico |
| `inscricaoEstadual` | Não | Até 20 caracteres |
| `segmento` | Sim | Um destes: Alimentação e Bebidas, Hortifruti e Orgânicos, Artesanato e Manufaturados, Serviços Gerais, Moda e Vestuário, Beleza e Estética, Tecnologia e Reparos, Saúde e Bem-estar, Outro |
| `cep`, `rua`, `numero`, `bairro`, `cidade`, `estado` | Sim | CEP com 8 dígitos e UF válida |
| `latitude` e `longitude` | Não | Devem ser enviadas juntas |
| `responsavel` | Sim | Nome do responsável |
| `telefone` | Sim | DDD + número |
| `whatsapp` | Não | Se enviado, DDD + número |
| `email` | Sim | Válido |

Resposta de sucesso (`201`):

```json
{
  "mensagem": "Fornecedor cadastrado com sucesso! Em breve entraremos em contato.",
  "fornecedor": {
    "id": "11222333000181",
    "nomeFantasia": "Padaria do João",
    "cidade": "Monte Alto",
    "estado": "SP"
  }
}
```

### Respostas de erro

Todos os erros seguem o mesmo formato:

```json
{
  "erro": "Dados inválidos.",
  "detalhes": ["CPF inválido.", "As senhas não conferem."]
}
```

| Código | Quando acontece |
|---|---|
| `400` | Dados inválidos (a lista `detalhes` explica cada problema) |
| `409` | CPF, CNPJ ou e-mail já cadastrado |
| `422` | Cliente menor de 18 anos |
| `404` | Rota não encontrada |
| `500` | Erro interno inesperado |

### Testando com curl

Todos os dados abaixo são fictícios.

```bash
# Status da API
curl https://elo-urbano-api.onrender.com/api/saude

# Envio vazio: deve devolver 400 com a lista de problemas
curl -X POST https://elo-urbano-api.onrender.com/api/fornecedores \
  -H "Content-Type: application/json" \
  -d "{}"
```

---

## Banco de dados

### Firebase Authentication

Guarda o login (e-mail e senha) dos **clientes**. A senha é armazenada com segurança pelo próprio Firebase e nunca vai para o Firestore.

### Firestore

| Coleção | ID do documento | Campos |
|---|---|---|
| `clientes` | `uid` do Authentication | `nomeCompleto`, `cpf`, `dataNascimento`, `email`, `telefone`, `cep`, `cidade`, `estado`, `localizacao` (`latitude` e `longitude`, ou `null`), `criadoEm` |
| `fornecedores` | CNPJ (somente caracteres, sem pontuação) | `razaoSocial`, `nomeFantasia`, `cnpj`, `inscricaoEstadual`, `segmento`, `cep`, `rua`, `numero`, `bairro`, `cidade`, `estado`, `pais`, `localizacao`, `responsavel`, `telefone`, `whatsapp`, `email`, `criadoEm` |

Usar o CNPJ como ID garante que não existam dois fornecedores iguais, mesmo que dois cadastros cheguem ao mesmo tempo.

---

## Deploy

### API no Render

1. Crie um **Web Service** conectado ao repositório do GitHub.
2. Configure:
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
3. Em **Environment**, cadastre as variáveis:
   - `FRONTEND_URL`, com os endereços do site (veja a seção [Variáveis de ambiente](#variáveis-de-ambiente)).
   - `FIREBASE_SERVICE_ACCOUNT_JSON`, com o conteúdo inteiro do arquivo da chave de serviço.
4. Cada `git push` na branch `main` dispara um novo deploy automático.

Alterar variáveis de ambiente no Render não exige `git push`. Basta salvar e esperar o deploy ficar **Live**.

### Site no GitHub Pages

1. No GitHub, abra **Settings → Pages**.
2. Em **Source**, escolha **Deploy from a branch**.
3. Selecione a branch `main` e a pasta **`/docs`**, e clique em **Save**.
4. O site fica em `https://elourbano.github.io/elo-urbano-api/`.

> O GitHub Pages diferencia maiúsculas de minúsculas. Os nomes dos arquivos precisam ser idênticos aos usados nos links (`cadastro-cliente.html`, e não `Cadastro-cliente.html`).

---

## Segurança

- O arquivo `serviceAccountKey.json` dá acesso total ao projeto Firebase. **Nunca o envie ao GitHub.** Ele e o `.env` já estão no `.gitignore`.
- Em produção, a chave fica só nas variáveis de ambiente do Render.
- Se uma chave for exposta, apague-a no console do Firebase (Contas de serviço) e gere outra.
- O Firestore deve ficar fechado para acesso direto. Só a API grava e lê.
- A API devolve ao site apenas os dados necessários. O CPF, por exemplo, não é devolvido.
- Esta fase usa dados fictícios para testes. Para uso real, é preciso seguir a LGPD no tratamento de dados pessoais.

---

## Equipe

| Integrante | Papel | Foco |
|---|---|---|
| Jhonatan | Engenheiro | Desenvolvimento da API, regras de negócio e integração dos formulários |
| Vinicius | Arquiteto | Arquitetura em camadas, contrato da API e modelagem do banco |
| Guilherme | Infraestrutura | Conexão com o Firebase, deploy no Render e GitHub Pages, CORS e segredos |
| Kivia | Sustentação | Repositórios de dados, monitoramento, tratamento de erros e testes |
| Eduardo | Manutenção | Padronização, dependências, documentação e ajustes de interface |

O acompanhamento das tarefas está no [quadro de issues](https://github.com/orgs/elourbano/projects/2).

---

## Roadmap

- [x] Cadastro de clientes com Firebase Authentication e Firestore
- [x] Cadastro de fornecedores com validação de CNPJ
- [x] Busca de CEP e localização no mapa
- [x] Deploy da API (Render) e do site (GitHub Pages)
- [ ] Login com Firebase Authentication e validação de token na API
- [ ] Painel do vendedor (editar perfil e anunciar produtos)
- [ ] Catálogo digital do fornecedor
- [ ] Busca por proximidade e mapa interativo
- [ ] Senha e login para fornecedores
