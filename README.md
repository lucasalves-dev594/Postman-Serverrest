# Postman-Serverrest
Collection do Postman para testar a API [Serverest](https://serverest.dev), uma API REST gratuita criada para estudo de testes de API e automação.

Projeto de estudo com foco em fundamentos de testes de API: métodos HTTP, autenticação com token JWT, uso de variáveis e organização de requisições.

## Conteúdo

A collection **Serverest Aula** reúne 5 requisições organizadas em 3 pastas:

| Pasta | Requisição | Método |
|-------|------------|--------|
| Produtos | Listar todos os produtos | `GET` |
| Produtos | Cadastrar Produto | `POST` |
| Produtos | Deletar Produto | `DELETE` |
| usuarios | Cadastrar usuário | `POST` |
| login | Login de usuários | `POST` |

## Como usar
1. Baixe o arquivo `.json` deste repositório.
2. No Postman, clique em **Import** e selecione o arquivo.
3. Crie um **Environment** com as variáveis abaixo:

| Variável | Valor |
|----------|-------|
| `BASE_URL` | `https://serverest.dev` |
| `json_web_token` | *(preenchida após o login)* |

4. Selecione o environment criado no canto superior direito do Postman.
5. Execute primeiro a requisição **Login de usuários** para obter o token.
6. Use o token nas requisições que exigem autenticação, como cadastrar e deletar produtos.

> O environment não está incluído neste repositório para evitar a exposição de tokens.

## O que pratiquei

- Criação de usuários (`POST`)
- Login e geração de token JWT (`POST`)
- Listagem, cadastro e exclusão de produtos (`GET`, `POST` e `DELETE`)
- Autenticação com token JWT nas rotas protegidas
- Variáveis de collection e de environment
- Organização de requisições em pastas

## Tecnologias

- [Postman](https://www.postman.com/)
- [Serverest](https://serverest.dev)

## Autor

**Lucas Alves Paiva**
[LinkedIn](https://linkedin.com/in/lucas-alves-paiva-1a170a20b) · [GitHub](https://github.com/lucasalves-dev594)
