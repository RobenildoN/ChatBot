# 🤖 ChatBot - Interface de Conversa Inteligente

> Uma moderna aplicação de chatbot desenvolvida com React e TypeScript, oferecendo uma interface intuitiva para interações inteligentes.

## 📋 Sobre o Projeto

O ChatBot é uma aplicação web que simula uma interface de conversa inteligente, desenvolvida como parte do curso de JavaScript da Hashtag Programação. Este projeto demonstra a construção de uma interface de usuário moderna e responsiva utilizando as tecnologias mais recentes do ecossistema JavaScript.

A aplicação permite aos usuários interagir com um sistema de chat através de uma interface amigável, com mensagens em tempo real e design responsivo que se adapta a diferentes dispositivos.

## 🛠️ Tecnologias Utilizadas

Este projeto foi desenvolvido utilizando as seguintes tecnologias:

- ⚛️ **React** - Biblioteca JavaScript para construção de interfaces de usuário
- 📝 **TypeScript** - Superset tipado de JavaScript para maior robustez do código
- 🚀 **Vite** - Ferramenta de build extremamente rápida para projetos web
- 💅 **Tailwind CSS** - Framework CSS utilitário para design rápido e customizável
- 🎨 **shadcn-ui** - Coleção de componentes reutilizáveis com design moderno

## 📁 Estrutura do Projeto

A estrutura do projeto foi organizada da seguinte forma:

```
.
├── public/          # Arquivos estáticos públicos
│   └── vite.svg     # Logo do Vite
├── src/             # Código fonte da aplicação
│   ├── assets/      # Recursos estáticos como imagens e fontes
│   ├── components/  # Componentes React reutilizáveis
│   │   ├── Chat/    # Componentes específicos do chat
│   │   │   ├── MessageList.tsx  # Lista de mensagens
│   │   │   ├── MessageInput.tsx # Campo de entrada de mensagem
│   │   │   └── ChatHeader.tsx   # Cabeçalho do chat
│   │   └── UI/      # Componentes de interface genéricos
│   ├── App.tsx      # Componente principal da aplicação
│   ├── index.css    # Estilos globais
│   ├── main.tsx     # Ponto de entrada da aplicação
│   └── vite-env.d.ts # Tipos ambientais para Vite
├── .gitignore       # Arquivos ignorados pelo Git
├── index.html       # HTML principal
├── package.json     # Dependências e scripts do projeto
├── README.md        # Documentação do projeto
├── tsconfig.json    # Configuração do TypeScript
└── vite.config.ts   # Configuração do Vite
```

### 📂 Componentes Principais

- **ChatContainer.tsx**: Componente principal que gerencia o estado do chat
- **MessageList.tsx**: Exibe as mensagens em uma interface de conversa
- **MessageInput.tsx**: Campo de texto para envio de novas mensagens
- **ChatHeader.tsx**: Cabeçalho com informações do chat e opções

## 🚀 Como Executar o Projeto

Para executar este projeto localmente, siga os passos abaixo:

### Pré-requisitos

- Node.js (versão 14 ou superior)
- npm (geralmente vem com o Node.js)

### Instalação

1. Clone o repositório:
   ```bash
   git clone <URL_DO_REPOSITORIO>
   ```

2. Navegue até o diretório do projeto:
   ```bash
   cd ChatBot
   ```

3. Instale as dependências:
   ```bash
   npm install
   ```

### Execução

Inicie o servidor de desenvolvimento:
```bash
npm run dev
```

A aplicação será aberta automaticamente no navegador padrão, geralmente em `http://localhost:5173`.

## 📦 Build e Deploy

Para criar uma versão otimizada para produção:

```bash
npm run build
```

Os arquivos otimizados estarão na pasta `dist/`, prontos para serem hospedados.

## 🤝 Contribuições

Contribuições são bem-vindas! Por favor:

1. Faça um fork do projeto
2. Crie sua feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença [MIT](LICENSE) - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 👨‍💻 Autor

Desenvolvido como parte do curso de JavaScript da Hashtag Programação.

---

Made with ❤️ by Hashtag Programação
