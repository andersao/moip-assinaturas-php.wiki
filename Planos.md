
***

O Plano é semelhante a um produto para o modelo de assinaturas. Um plano contém as configurações que uma assinatura vai seguir, como valor e intervalo de cobrança. Crie os planos que deseja oferecer para os seus clientes assinarem.

Para mais detalhes, [clique aqui](https://dev.moip.com.br/v1.5/reference#criar-plano).

**Nova instância da API Planos**

```php
$plans 	= $api->plans();
```

**Criar um plano**

```php
$data = ["code"=> "plan101",
	 "name"=> "Plano Especial",
	 "description"=> "Descrição do Plano Especial",
	 "amount"=> 990,
	 "setup_fee"=> 500,
	 "max_qty"=> 1,
	 "interval"=> [
		"length"=> 1,
		"unit"=> "MONTH"
	 ],
	"billing_cycles"=> 12,
	"trial"=> [
		"days"=> 30,
		"enabled"=> true,
		"hold_setup_fee"=> true
	],
	"payment_method"=> "CREDIT_CARD"
];

$response = $plans->create($data);
```

**Lista todos os planos**

```php
$allPlans = $plans->all();
```

**Consultar detalhes de um plano**

```php
$result = $plans->find("plan101");
```

**Ativar um plano**

```php
$plans->activate("plan101");
```

**Desativar um plano**

```php
$plans->deactivate("plan101");
```

**Atualizar informações de um plano**

```php
$data = ["name"=> "Plano Especial Alterado",
	 "description"=> "Descrição do Plano Especial Alterado",
	 "amount"=> 990,
	 "setup_fee"=> 500,
	 "max_qty"=> 1,
	 "interval"=> [
		"length"=> 1,
		"unit"=> "MONTH"
	 ],
	"billing_cycles"=> 6,
	"trial"=> [
		"days"=> 10,
		"enabled"=> true,
		"hold_setup_fee"=> true
	],
	"payment_method"=> "CREDIT_CARD"
];

$response = $plans->update("plan101", $data);
```