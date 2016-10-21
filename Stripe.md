Gateway de pagamento para processamento de cartão de crédito. Para iniciar a integração com a API do stripe deve-se criar uma conta no ambiente de teste fornecido pela empresa, acessivel pelo link https://dashboard.stripe.com/, a qual ira prover uma conta de vendedor para gerenciar as suas vendas. No dashboad acessando minha conta -> apiKeys é possivel obter as chaves de acesso que são necessarias na comunicação.

# Transaction
É obrigatório passar além do cartão (CreditCard), os seguintes parâmetros:
- amount (dinheiro, float)
- currency (ex.: 'BRL')
- card (CreditCard)