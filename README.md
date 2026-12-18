# Chronos - Aplicativo Mobile (Tech Challenge Fase 4)

Aplicativo mobile em **React Native com Expo** do **Chronos**, uma plataforma de postagens de conteúdo acadêmico para docentes, estudantes e equipe de suporte. Este repositório corresponde à **Fase 4 do Tech Challenge** da pós-graduação em Desenvolvimento Mobile da FIAP e consome a API desenvolvida na [Fase 2](https://github.com/MyNameIsGustavo/TechChallengeFase2).

Para quem ainda não conhece: o usuário faz login pelo celular, navega pelo feed de postagens, pesquisa conteúdo, abre os detalhes de uma postagem, comenta e curte. Conforme o papel do usuário, o menu inferior também dá acesso ao gerenciamento de postagens e usuários e a um dashboard com gráficos.

## Funcionalidades

- **Login:** autenticação na API do Chronos, com validação do formulário por React Hook Form e Zod.
- **Feed:** lista de postagens com campo de pesquisa e visualização detalhada em modal.
- **Postagens:** listagem e formulário de criação e edição de postagens.
- **Usuários:** listagem e formulário de criação e edição de usuários.
- **Comentários e curtidas:** interação com as postagens.
- **Dashboard:** gráficos de barras, linhas e pizza com os indicadores da API.
- **Perfil:** troca da imagem do usuário pela galeria do dispositivo, usando o Expo Image Picker.
- **Navegação:** rotas públicas (login) e autenticadas, com menu inferior de abas (Feed, Postagens, Gerenciar e Dashboard).
- **Componentes reutilizáveis:** barra superior, cartões, cartões de lista, alertas, carregador, modal e postagem detalhada.

## Tecnologias

| Área | Tecnologias |
| :--- | :--- |
| Linguagem | TypeScript |
| Mobile | React Native 0.81, Expo SDK 54, React 19 |
| Navegação | React Navigation (native stack e bottom tabs) |
| Interface | React Native Paper, React Native Element Dropdown, Expo Vector Icons |
| Formulários e validação | React Hook Form, Zod, @hookform/resolvers |
| Gráficos | react-native-chart-kit, react-native-svg |
| Imagens | expo-image-picker |
| HTTP | Axios |

## Arquitetura

O projeto usa o padrão **MVVM** (Model-View-ViewModel): cada tela em \`src/app\` tem uma *View*, responsável pela interface, e um *ViewModel* (\`use...ViewModel\`), responsável pelo estado e pela lógica. Os serviços em \`src/servicos\` fazem as chamadas à API por meio da instância Axios de \`src/conexoes/chronosAPI.ts\`, e o contexto \`src/contextos/useAutenticacao.tsx\` controla a sessão do usuário.

## Estrutura do projeto

\`\`\`text
.
├── assets/images/                 # Ícone, splash e imagens
├── src/
│   ├── app/
│   │   ├── dashboard/             # Dashboard com gráficos
│   │   ├── home/                  # Feed de postagens com pesquisa
│   │   ├── login/                 # Tela de login
│   │   ├── postagens/             # Listagem e formulário de postagens
│   │   └── usuarios/              # Listagem e formulário de usuários
│   ├── componentes/               # Componentes reutilizáveis
│   ├── conexoes/chronosAPI.ts     # Cliente Axios da API
│   ├── contextos/                 # Contexto de autenticação
│   ├── enums/                     # Papéis de usuário
│   ├── modelos/                   # Modelos de dados
│   ├── rotas/                     # Rotas públicas, autenticadas, do app e menu inferior
│   ├── schemas/                   # Schemas de validação
│   └── servicos/                  # Serviços de acesso à API
├── .env                           # Variáveis de ambiente
├── App.tsx                        # Componente raiz
├── app.json                       # Configuração do Expo
├── index.ts                       # Ponto de entrada
└── package.json
\`\`\`

## Como executar

### Pré-requisitos

- Node.js e npm
- Aplicativo **Expo Go** no celular, ou um emulador Android/iOS
- A API do Chronos ([TechChallengeFase2](https://github.com/MyNameIsGustavo/TechChallengeFase2)) em execução e acessível pelo dispositivo

### Variáveis de ambiente

O arquivo \`.env\` na raiz define:

| Variável | Uso |
| :--- | :--- |
| \`EXPO_PUBLIC_API_URL\` | URL base da API do Chronos, usada pelo Axios |
| \`EXPO_PUBLIC_API_KEY\` | Chave configurada para a aplicação |
| \`EXPO_PUBLIC_SERVICE_ID\` | Identificador de serviço configurado para a aplicação |
| \`NODE_ENV\` | Ambiente de execução |

Ao usar um celular físico, informe em \`EXPO_PUBLIC_API_URL\` um endereço da API que o aparelho consiga acessar.

### Passos

\`\`\`bash
npm install
npm start
\`\`\`

Depois, leia o QR Code com o Expo Go ou use uma das opções abaixo:

| Script | Descrição |
| :--- | :--- |
| \`npm start\` | Inicia o servidor de desenvolvimento do Expo |
| \`npm run android\` | Abre no Android |
| \`npm run ios\` | Abre no iOS |
| \`npm run web\` | Abre no navegador |

## Projetos relacionados

- [TechChallengeFase2](https://github.com/MyNameIsGustavo/TechChallengeFase2): API do Chronos.
- [TechChallengeFase3](https://github.com/MyNameIsGustavo/TechChallengeFase3): frontend web do Chronos.

## Autor

Gustavo Rocha.
