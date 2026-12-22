# Nova Rê

**E-commerce de moda feminina · Brasília, DF**

[Visitar a loja](https://nova-re-brasilia.netlify.app/) · [Explorar o catálogo](https://nova-re-brasilia.netlify.app/catalogo)

Um único estoque atende ao site e às vendas registradas pela equipe. A loja pode exibir referências da coleção antes da chegada das peças, sem gerar saldo nem receita fictícia.

![Catálogo da Nova Rê](imagens/catalogo.jpg)

## Da vitrine à venda

Quando uma peça é publicada com saldo, ela substitui uma amostra. Cada variação tem um código próprio por cor e tamanho. O catálogo e a gestão usam a mesma disponibilidade.

Se duas pessoas tentam vender a última unidade ao mesmo tempo, o PostgreSQL valida o saldo na própria atualização. A segunda tentativa recebe um aviso. Se a conexão cair e a equipe reenviar o mesmo lançamento, o identificador da operação evita duplicar o valor no caixa.

| Catálogo no celular | Detalhe de uma amostra | Sobre a marca |
|---|---|---|
| ![Catálogo em tela pequena](imagens/mobile.jpg) | ![Peça de referência](imagens/peca.jpg) | ![Sobre a Nova Rê](imagens/sobre.jpg) |

## Decisões técnicas

- **Next.js e TypeScript** para a vitrine responsiva, o painel e as rotas do servidor.
- **PostgreSQL e Supabase** para transações, autenticação, acesso por função e auditoria.
- **Vitest e Playwright** para testar concorrência no estoque, repetição de requisições, compras como visitante e isolamento dos pedidos.
- **E-mail** com filas separadas para acompanhamento das compras e ofertas mediante consentimento. O envio externo depende da autorização do remetente.

O repositório apresenta o projeto de [pedroskoliveira](https://github.com/pedroskoliveira). O código da loja permanece privado. As imagens e a marca pertencem aos respectivos titulares.
