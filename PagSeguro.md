Integração API PagSeguro

Para iniciar a integração com a API do pagseguro deve-se criar uma conta no ambiente de teste fornecido pela empresa, acessivel pelo link https://sandbox.pagseguro.uol.com.br/, a qual ira prover uma conta de vendedor para gerenciar as suas vendas e uma conta de comprador para poder testar na sua loja virtual.
Segundo passo deve se importar a biblioteca PagSeguroLibrary https://pagseguro.uol.com.br/v2/guia-de-integracao/tutorial-da-biblioteca-pagseguro-em-php.html, e configurar as suas credencias fornecidas pela API dentro do arquivo PagSeguroLibrary/config/PagSeguroConfigWrapper, as credencias são APP_KEY, APP_ID, APP_TOKEN que podem ser encontradas dentro de Sandbox no menu aplicação.
Feitas as configurações iniciais deve ser criado um arquivo que ira chamar a api passando alguns dados obrigatorios.
Seguem abaixo os dados: 

id -> identificador
description -> descrição do produto
quantity -> quantidade
amount -> valor unitário
weight -> peso em gramas