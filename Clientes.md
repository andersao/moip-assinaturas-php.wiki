## Clientes

[Documentação Moip](http://moiplabs.github.io/assinaturas-docs/api.html#clientes) 

##Nova instância da API Clientes

```php
$customers 	= $api->customers();
```

##Criar um cliente

```php
$data = [
	['id'] => 'cliente01',					// Id Moip do cliente.
	['ownid'] => '001',						// Id próprio do cliente. Referência externa.
	['fullname'] => 'Cliente Nome',			// Nome completo do cliente.
	['email'] => 'cliente@email.com',		// Email do cliente.
	['phone'] => [							// Telefone do cliente.
		['coutryCode'] => 55,				// DDI (código internacional) do telefone. Valores possíveis: 55.
		['areaaCode'] => 55,				// DDD (código local) do telefone.
		['number'] => 999988887				// Número do telefone.
	],
	['birthDate'] => 'AAAA-MM-DD',			// Data de nascimento do cliente.
	['taxDocument'] => [					// Documento fiscal.
		['type'] => 'CPF',					// Tipo do documento. Valores possíveis: CPF.
		['number'] => '123.123.123-35'		// Número do documento.
	],
	['shippingAddress'] => [				// Endereço de entrega do cliente.
		['street'] => 'Rua tal', 			// Logradouro do endereço.
		['streetNumber'] => '500A', 		// Número.
		['complement'] => 'AP 200', 		// Complemento do endereço.
		['district'] => 'Centro', 			// Bairro.
		['city'] => 'Alegrete', 			// Cidade.
		['state'] => 'Rio Grande do Sul',	// Estado.
		['country'] => 'BRA',				// País em formato ISO-alpha3, exemplo BRA.
		['zipCode'] => '97541-000'			// O CEP do endereço de cobrança.
	],

];

$response = $customers->create($data);
```

##Lista todos os clientes

```php
$allCustomers = $customers->all();
```

##Consultar detalhes de um cliente

```php
$allCustomers = $customers->find($customer_id);	// Id do cliente em formato de hash. String(16)
```


##Alterar um cliente
```php

//todo

$customers = $customers->update($code, $data);

```

##Atualizar informações de pagamento
```php

//todo

$billingInfo = $customers->updateBillingInfo($code, $data);

```