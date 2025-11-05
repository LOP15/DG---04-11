TaskMaster - Sistema de Gerenciamento de Tarefas

Descrição
TaskMaster é uma aplicação web moderna para gerenciamento de tarefas pessoais e profissionais. O sistema permite criar, organizar e acompanhar tarefas com categorias, prioridades e prazos. Desenvolvido com React e Node.js, oferece uma interface intuitiva e responsiva para aumentar sua produtividade.

Funcionalidades
Criar, editar e excluir tarefas
Organizar tarefas por categorias personalizadas
Definir níveis de prioridade (Alta, Média, Baixa)
Estabelecer prazos e receber notificações
Buscar e filtrar tarefas
Visualizar estatísticas de produtividade
Modo escuro/claro
Sincronização automática na nuvem

Instruções de Instalação
Pré-requisitos
Antes de começar, certifique-se de ter instalado:

Node.js (versão 16 ou superior)
npm ou yarn
Git

Passos de Instalação

Clone o repositório:

bash   git clone https://github.com/seu-usuario/taskmaster.git

Navegue até o diretório do projeto:

bash   cd taskmaster

Instale as dependências do backend:

bash   cd backend
   npm install

Instale as dependências do frontend:

bash   cd ../frontend
   npm install

Configure as variáveis de ambiente:
Crie um arquivo .env na pasta backend com as seguintes variáveis:

   PORT=5000
   MONGODB_URI=sua_connection_string_mongodb
   JWT_SECRET=sua_chave_secreta
   NODE_ENV=development

Inicie o banco de dados:
Certifique-se de que o MongoDB está rodando ou use MongoDB Atlas para um banco na nuvem.
Execute o backend:

bash   cd backend
   npm run dev

Execute o frontend (em outro terminal):

bash   cd frontend
   npm start

Acesse a aplicação:
Abra seu navegador e vá para http://localhost:3000

Uso
Criando sua Primeira Tarefa

Clique no botão "+ Nova Tarefa" no canto superior direito
Preencha o título da tarefa
Adicione uma descrição (opcional)
Selecione a categoria
Defina a prioridade
Escolha a data de vencimento
Clique em "Salvar"

Organizando Tarefas
javascript// Exemplo de estrutura de uma tarefa
{
  "id": "1",
  "titulo": "Revisar código do projeto",
  "descricao": "Fazer code review do PR #42",
  "categoria": "Desenvolvimento",
  "prioridade": "Alta",
  "dataVencimento": "2025-11-10",
  "concluida": false
}
Filtrando Tarefas

Por Status: Clique nas abas "Todas", "Pendentes" ou "Concluídas"
Por Categoria: Use o menu lateral para filtrar por categoria específica
Por Prioridade: Use os filtros de prioridade no topo da lista
Por Busca: Digite palavras-chave na barra de busca

Atalhos de Teclado

Ctrl + N - Nova tarefa
Ctrl + F - Buscar tarefas
Ctrl + D - Alternar modo escuro
Enter - Salvar tarefa em edição
Esc - Cancelar edição

Tecnologias Utilizadas
Frontend

React 18
TypeScript
Tailwind CSS
React Router
Axios
React Query

Backend

Node.js
Express
MongoDB
Mongoose
JWT para autenticação
Bcrypt para criptografia

Estrutura do Projeto
taskmaster/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── utils/
│   │   └── App.js
│   └── package.json
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   └── server.js
└── README.md
Testes
Para executar os testes:
bash# Testes do backend
cd backend
npm test

# Testes do frontend
cd frontend
npm test

# Cobertura de testes
npm run test:coverage
Contribuindo
Este é um projeto pessoal e atualmente não aceita contribuições externas. No entanto, sinta-se livre para fazer um fork do repositório e adaptar o código para suas próprias necessidades.
Reportando Bugs
Se você encontrar algum bug ou problema, pode abrir uma issue no repositório com:

Descrição clara do problema
Passos para reproduzir
Comportamento esperado vs. atual
Screenshots (se aplicável)
Informações do ambiente (SO, navegador, versão)

Licença
Este projeto está licenciado sob a Licença MIT - veja o arquivo LICENSE para detalhes completos.
Autor
Lucas Henrique

Status do Projeto
Em desenvolvimento ativo - Versão atual: 1.2.0
Próximas Funcionalidades

 Integração com Google Calendar
 Aplicativo mobile (React Native)
 Compartilhamento de tarefas em equipe
 Subtarefas
 Anexos de arquivos
 Temas personalizáveis


Se este projeto te ajudou, considere dar uma estrela no repositório!
