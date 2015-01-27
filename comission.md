#### comission
----------------------
##### $comission  [$reason, $receiver, $value, $percentageValue, $ratePayer]

1. $reason: Razão/Motivo ao qual o recebedor secundário receberá o valor definido
2. $receiver: Login Moip do usuario que receberá o valor
3. $value: Valor ao qual será destinado ao recebedor secundário
4. $percentageValue: Caso "true" define que valor será calculado em relação ao percentual sobre o valor total da transação
5. $ratepayer: Caso "true" define que esse recebedor secundário irá pagar a Taxa Moip com o valor recebido

```
$data['comission'] = [
    ['reason' => 'comission reason', 'receiver' => 'adm.the_black@hotmail.com', 'value' => 5.00],
    ['reason' => 'comission reason', 'receiver' => 'adm.the_black@hotmail.com', 'value' => 12.00, 'percentageValue' => true, 'ratePayer' => true]
];
```