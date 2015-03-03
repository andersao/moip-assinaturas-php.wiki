# Planos

[Documentação Moip](http://moiplabs.github.io/assinaturas-docs/api.html#planos) 

##Nova instância da API Planos

```php
$plans 	= $api->plans();
```

##Criar um plano

```php
$data = [
    ["code"] => "plano01"
    ["name"] => "Plano Especial"
    ["description"] => "Descrição do Plano Especial"
    ["amount"] => 990
    ["setup_fee"] => 500
    ["max_qty"] => 1
    ["status"] => "ACTIVE"
    ["interval"] =>
        [
            ["length"] => 1
            ["unit"] => "MONTH"
        ]

    ["billing_cycles"] => 12
    ["trial"] => 
        [
            ["days"] => 30
            ["enabled"] => 1
            ["hold_setup_fee"] => 1
        ]

];

$response = $plans->create($data);
```

##Lista todos os planos

```php
$allPlans = $plans->all();
```

##Consultar detalhes de um plano

```php
$result = $plans->find("plano01");
```

##Ativar ou desativar um plano

```php
$plans->activate("plano01");
```

```php
$plans->deactivate("plano01");
```

```php
$data = [
    ["code"] => "plano01"
    ["name"] => "Plano Especial"
    ["description"] => "Descrição do Plano Especial"
    ["amount"] => 990
    ["setup_fee"] => 500
    ["max_qty"] => 1
    ["status"] => "ACTIVE"
    ["interval"] =>
        [
            ["length"] => 1
            ["unit"] => "MONTH"
        ]

    ["billing_cycles"] => 12
    ["trial"] => 
        [
            ["days"] => 30
            ["enabled"] => 1
            ["hold_setup_fee"] => 1
        ]

];

$response = $plans->update("plano01", $data);
```