### Guia: Como Executar os Testes Automatizados _**(BACKEND)**_
Este guia descreve o processo para executar a suíte de testes automatizados do backend do projeto. Os testes foram construídos com Jest e Supertest para validar a funcionalidade da API, garantindo que as rotas, controllers e serviços operem como esperado.
###  1. Pré-requisitos
Antes de executar os testes, certifique-se de que você possui:

1. Node.js e npm instalados: Os testes rodam em um ambiente Node.js.
2. Dependências do Projeto Instaladas: Todas as dependências listadas no package.json do backend devem estar instaladas. Se for a primeira vez ou se houver novas dependências, execute o seguinte comando dentro da pasta backend :
   ```
   npm install
   ```
3. Ambiente Configurado: Um arquivo .env deve existir na pasta backend com as variáveis de ambiente necessárias, principalmente as de conexão com o banco de dados. O banco de dados deve estar acessível. 

### 2. Passo a Passo para Execução
Para rodar a suíte de testes, siga os passos abaixo:

1. Abra seu terminal ou console.
2. Navegue até a pasta backend do projeto:
   
   ```
   cd caminho/para/o/projeto/backend
   ```
3. Execute o comando de teste:
   
   ```
   npm test
   ```
###    3. O que o Comando Faz?
- O comando `npm test` aciona o script `"test": "jest"` definido no arquivo `package.json` .
- O **Jest** , nosso framework de testes, é iniciado.
- Com base no arquivo de configuração `jest.config.js` , ele procura por todos os arquivos com a terminação `.test.js` dentro da pasta `tests` , localizada na raiz do projeto.
- Os testes são executados em sequência. No nosso caso, o arquivo `tests/pokemon.test.js` será executado, validando a API de busca de Pokémon.
- Ao final, um relatório é exibido no terminal, mostrando um resumo dos resultados. 

### 4. Exemplo de Saída de Sucesso
Se todos os testes passarem, você verá uma saída parecida com esta:

```
> pokedex-backend@1.0.0 test
> jest

 PASS  ../tests/pokemon.test.js
  GET /api/pokemons/id/:id
    ✓ deve retornar 200 e os dados 
    do Pokémon (da API) (1025 ms)
    ✓ deve retornar 200 e os dados 
    do Pokémon (do cache) (158 ms)
    ✓ deve retornar 404 para um 
    Pokémon inexistente (531 ms)
    ✓ deve retornar 400 para um ID 
    inválido (22 ms)

Test Suites: 1 passed, 1 total
Tests:       4 passed, 4 total
Snapshots:   0 total
Time:        3.5 s
Ran all test suites.
```
Se algum teste falhar, o Jest fornecerá detalhes sobre a falha, incluindo qual asserção ( `expect` ) não foi atendida e a diferença entre o valor esperado e o recebido, facilitando a depuração.