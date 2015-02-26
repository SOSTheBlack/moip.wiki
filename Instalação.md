## Instalação Laravel 4

#### Composer
Comece adicionando o package no require do seu projeto
```
composer require sostheblack/moip
```
Tendo as dependências carregadas e instaladas em seu projeto, vamos adicionar os providers e os facades.

#### ServiceProvider
Adicionando um novo item no seu provider
```
'providers' => array(
    'Illuminate\Foundation\Providers\ArtisanServiceProvider',
    'Illuminate\Auth\AuthServiceProvider',
    ...
    'SOSTheBlack\Moip\MoipServiceProvider',
),
```
#### Facade
Adicionando um novo item no seu facade
```
'aliases' => array(
    'App'        => 'Illuminate\Support\Facades\App',
    'Artisan'    => 'Illuminate\Support\Facades\Artisan',
    ...
    'MoipApi'           => 'SOSTheBlack\Moip\Facades\Moip',
    'MoipController'    => 'SOSTheBlack\Moip\Facades\Controller',
),
```

### Configurações
Para realizar uma instalação completa basta ir no seu projeto via ssh e realizar o seguinte comando
```
php artisan moip:install
```
Com isso será feita a instalação e configuração completa em seu sistema.

Para conferir todos os comandos basta executar `php artisan moip`.
Para saber detalhes de cada um veja esse página de [Comandos](https://github.com/SOSTheBlack/moip/wiki/Comandos-e-Configura%C3%A7%C3%B5es)



