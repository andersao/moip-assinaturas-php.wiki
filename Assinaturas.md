Uma assinatura permite a cobrança recorrente de um cliente(assinante) de forma automática e simples. Para criar uma nova assinatura, basta informar o plano, o cliente da assinatura e um identificador para ela. Se quiser, é possível criar o cliente e seus dados de pagamento junto com a assinatura. Para isso, recomendamos utilizar o moip-assinaturas.js.

Mais detalhes, [clique aqui](https://dev.moip.com.br/v1.5/reference#assinaturas).

**Nova instância da API Assinaturas**

```php
$subscriptions = $api->subscriptions();
```

**Criar uma assinatura**

```php
$data = ["code"=> "assinatura01",
	"amount"=> "990",
	"payment_method"=> "CREDIT_CARD",
	"plan" => [ "code" => "plan101"],
	"customer" => ["code" => "01234567"]
];

$response = $subscriptions->create($data);
```

**Lista todas assinaturas**

```php
$allSubscriptions  = $subscriptions->all();
```

**Consultar detalhes de uma assinatura**

```php
$allSubscriptions = $subscriptions->find("codigo_da_assinatura");
```