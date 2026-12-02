# Postman-Serverrest

Collection do Postman para testar a API [Serverest](https://serverest.dev), uma API REST gratuita criada para estudo de testes de API e automação.

Projeto de estudo com foco em testes automatizados de API: métodos HTTP, autenticação com token JWT, variáveis, assertions e cenários negativos.

## Conteúdo

A collection **Serverest Aula** reúne 9 requisições organizadas em 4 pastas:

| Pasta | Requisição | Método | Tipo |
|---|---|---|---|
| login | Login de usuários | POST | Positivo |
| login com senha invalida | Login com senha inválida | POST | Negativo |
| usuarios | Criar usuario | POST | Positivo |
| usuarios | Criar usuário com e-mail repetido | POST | Negativo |
| Produtos | Listar todos os produtos | GET | Positivo |
| Produtos | Cadastrar Produto | POST | Positivo |
| Produtos | Cadastrar produto sem token | POST | Negativo |
| Produtos | Deletar Produto | DELETE | Positivo |
| Produtos | Deletar produto inexistente | DELETE | Negativo |

## Testes automatizados

Todas as requisições têm testes na aba **Scripts (After response)**:

- Validação de status code e de mensagem da resposta
- Validação do corpo da resposta (por exemplo, a quantidade de produtos bate com o tamanho da lista)
- Validação de tempo de resposta (menos de 1s na listagem)
- Salvamento automático do token (`json_web_token`) e do ID do produto (`produto_id`) em variáveis de environment, usados pelas requisições seguintes
- Cenários negativos: senha inválida, requisição sem token, e-mail repetido e exclusão de produto inexistente

## Como usar

1. Baixe o arquivo `.json` deste repositório.
2. No Postman, clique em **Import** e selecione o arquivo.
3. Crie um **Environment** com a variável abaixo:

| Variável | Valor |
|---|---|
| BASE_URL | https://serverest.dev |

4. Selecione o environment criado no canto superior direito do Postman.
5. Execute primeiro a requisição **Login de usuários**. O token é salvo automaticamente.
6. Execute **Cadastrar Produto** antes de **Deletar Produto**, porque o ID do produto é salvo na execução do cadastro.

> O token do Serverest expira em 10 minutos. Se alguma requisição retornar 401, execute o login de novo.

> O environment não está incluído neste repositório para evitar a exposição de tokens.

## O que pratiquei

- Criação de usuários e login com geração de token JWT
- Listagem, cadastro e exclusão de produtos
- Autenticação com token nas rotas protegidas
- Variáveis de collection e de environment, incluindo valores dinâmicos (`{{$timestamp}}`)
- Escrita de assertions com `pm.test` e `pm.expect`
- Cenários negativos de API
- Organização de requisições em pastas
- Fluxo de trabalho com Git: branch, commit, Pull Request e merge

## Próximos passos

- Rodar a collection pela linha de comando com Newman
- Executar os testes automaticamente com GitHub Actions

## Tecnologias

- [Postman](https://www.postman.com/)
- [Serverest](https://serverest.dev)

## Autor

**Lucas Alves Paiva** · [LinkedIn](https://linkedin.com/in/lucas-alves-paiva-1a170a20b) · [GitHub](https://github.com/lucasalves-dev594)
