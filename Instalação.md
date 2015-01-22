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


