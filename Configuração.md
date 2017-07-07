**#Configuração**

Se você já [instalou](https://github.com/andersao/moip-assinaturas-php/wiki/Instalação) a biblioteca no seu projeto, a configuração e o uso são bem simples.

Veja com detalhes como obter e usar suas credenciais de acesso da API Moip 
[Clicando aqui](https://dev.moip.com.br/v1.5/docs/autenticando-no-assinaturas).

```php
use Prettus\Moip\Subscription\MoipClient;
use Prettus\Moip\Subscription\Api;

$client = new MoipClient("YOUR_TOKEN","YOUR_KEY");
```

Opcionalmente você pode definir o ambiente da API que será utilizado, por padrão é assumido o ambiente de produção ( MoipClient::PRODUCTION )

```php
$client = new MoipClient("YOUR_TOKEN","YOUR_KEY", MoipClient::SANDBOX);
```

ou

```php
$client = new MoipClient("YOUR_TOKEN","YOUR_KEY", MoipClient::PRODUCTION);
```

Após configurar o seu cliente Moip, crie uma nova instância da API e pronto, já está tudo pronto para você utilizar a API do Moip.

```php
$api = new Api($client); // Prettus\Moip\Subscription\Api
```

Utilizando os recursos da Api

```php
//Obtém a instância do recurso **Customers** que está disponível na API.
$customersApi = $api->customers();

//Buscar todos os cliente cadastrados na sua conta Moip Assinaturas
$customers = $customersApi->all();
```

Os outros recursos disponíveis na API são: 

```php
$invoicesApi = $api->invoices();
```

```php
$paymentsApi = $api->payments();
```

```php
$plansApi = $api->plans();
```

```php
$preferencesApi = $api->preferences();
```

```php
$subscriptionsApi = $api->subscriptions();
```

Você pode consultar a documentação de cada um deles para verificar os métodos disponíveis.