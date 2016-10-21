É uma API de processamento de pagamento, que possui diversos gateways como backend.

Permite utilizar uma API unificada para diversos métodos de pagamento.
Foram utilizados os seguintes gateways de backend:
- [Stripe](Stripe)
- [Paypal](Paypal)

São utilizados parâmetros padrão (entre os gateways) para diversas classes, como itens de compra (Item) e dados do cartão (CreditCard).

# Item
- name
- description
- quantity
- price

# CreditCard
- firstName
- lastName
- number
- cvv
- expiryMonth
- expiryYear
- [Outros (opcionais)](https://github.com/thephpleague/omnipay#credit-card--payment-form-input)


Home: https://github.com/thephpleague/omnipay