### Gerando Parcelas
----------------------
O método `MoipApi::parcel($parcel)` retorna um array contendo as informações de parcelas e seus respectivos valores cobrados por parcela e o valor total a ser pago referente a taxa de juros simulada

$parcel [ $login $maxParcel $rate $simulatedValue ]

1. RESQUEST.
    * $login: Login Moip do usuario.
    * $maxParcel: Máximo de parcelar a ser consultado.
    * $rate: Taxa de juros para simulação.
    * $simulatedValue: Valor pago ao qual será simulado.

```
$parcel = [
    'login'         => 'jean@comunicaweb.com.br',
    'maxParcel'     => 2,
    'rate'          => 1.99,
    'simulatedValue'=> 100
];
```

2. RESPONSE.
    * Total a ser pago.
    * Juros am.
    * Valor por parcela.

```
[1] => [
    [total] => 100.00
    [rate] => 1.99
    [value] => 100.00
]


[2] => [
    [total] => 103.00
    [rate] => 1.99
    [value] => 51.50
]
```