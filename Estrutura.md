Estrutura do Projeto
A estrutura está dividida em cinco grandes blocos principais a partir da raiz pokedex-fullstack-mvc/:

Backend: Organizado sob a arquitetura MVC (Model-View-Controller). Contém pastas específicas para models/ (lógica de dados), controllers/ (lógica de negócio), routes/ (definição de endpoints), além de services/, config/ e middleware/.

Frontend: Estrutura voltada para a interface do usuário, contendo pages/ (arquivos HTML como dashboard.html e pokemon-details.html), css/ (estilização), js/ (lógica do cliente) e assets/ para recursos visuais.

Database: Local reservado para a persistência de dados, com subpastas para migrations/ e arquivos de script como schema.sql e seeds.sql.

Docs & Tests: Pastas dedicadas à documentação técnica (API.md, SETUP.md) e à suíte de testes (unitários, integração e E2E).

Arquivos de Raiz: Na base do projeto, encontram-se arquivos essenciais de configuração como .gitignore, README.md, package.json e o arquivo de containerização docker-compose.yml.

### backend/      → API Node.js seguindo padrão MVC
### frontend/     → Interface web do sistema
### database/     → Scripts SQL e migrations
### docs/         → Documentação técnica
### tests/        → Testes automatizados

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/79f77591-d93b-4c09-8adf-d06277e44abf" />
