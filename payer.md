#### payer
----------------------
##### $value : ['name','email','payerId','identity', 'phone','billingAddress' => ['address','number','complement','city','neighborhood','state','country','zipCode','phone']]

Envia os dados do comprador, obrigatório para utilizar checkout transparente.
```
$data['payer'] = [
    'name'      => 'Nome Sobrenome',
    'email'     => 'email@cliente.com.br',
    'payerId'   => 'id_usuario',
    'billingAddress' => [
        'address'       => 'Rua do Zézinho Coração',
        'number'        => '45',
        'complement'    => 'z',
        'city'          => 'São Paulo',
        'neighborhood'  => 'Palhaço Jão',
        'state'         => 'SP',
        'country'       => 'BRA',
        'zipCode'       => '01230-000',
        'phone'         => '(11)8888-8888'
    ]
];
```