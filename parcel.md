#### parcel
----------------------
##### $parcel [$min, $max, $rate , $transfer]

Responsável pela parcela que estará disponível no checkout para o meio de pagamento cartão de crédito

1. $min : Quantidade máxima de parcelas disponível ao pagador.
2. $max : Quantidade máxima de parcelas disponíveis ao pagador.
3. $rate : Valor de juros a.m por parcela.
4. $transfer : Caso "true" define que o valor de juros padrão do Moip será pago pelo pagador.
5. $receipt: Define o modo que o vendedor irá receber o pagamento do Moip - false = A Vista, true = Parcelado
```
$data['parcel'] = [
    ['min' => '2', 'max' => '4'],
    ['min' => '5', 'max' => '7', 'rate' => '1.00'],
    ['min' => '8', 'max' => '12', 'rate' => null, 'transfer' => true, 'receipt' => true]
];
```