Integração API PAYPAL

Para iniciar a integração com a API do paypal deve-se criar uma conta no ambiente de teste fornecido pela empresa, acessivel pelo link https://www.sandbox.paypal.com, a qual ira prover uma conta de vendedor para gerenciar as suas vendas e uma conta de comprador para poder testar na sua loja virtual.
Diferente do pagseguro nesta intgração usamos uma API que integra varios meios de pagamento e está disponivel no github atraves do link https://github.com/thephpleague/omnipay nesta API varios colaboradores manten integrações com meios de pagamentos diferentes que podem ser utilizados livremente. A API do paypal disponibiliza através de seu ambiente sandbox no meu perfil -> minhas ferramentas de venda as informações necessarias para conecxao como o token, login, e senha.

Os parametros obrigatorios que devem ser enviados são:
amount -> preço da compra

currency -> moeda da compra

returnUrl -> url de retorno quando usuario fechar compra

cancelUrl -> url caso o usuario cancele a compra


Apos o checkout ser realizado a API retorna um token e um id do pagador atravéz da url de retorno os quais devem ser enviados novamente para para API.


Os parametros obrigatorios que devem ser enviados são:
amount -> preço da compra

currency -> moeda da compra

token -> token da transação retornado na url

payerid -> id do pagador retronado na url

returnUrl -> url de retorno quando usuario fechar compra

cancelUrl -> url caso o usuario cancele a compra

# Item
É obrigatório passar o código do produto:
- code