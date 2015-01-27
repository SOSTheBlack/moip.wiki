#### billet
----------------------
##### $billet [$expiration, $workingDays, $instructions, $uriLogo]

1. $expiration: Data em formato "AAAA-MM-DD" ou quantidade de dias.
2. $workingDays: Caso "$expiration" seja quantidade de dias você pode definir com "true" para que seja contado em dias Ãºteis, o padrão será dias corridos.
3. $instructions: Mensagem adicionais a ser impresso no boleto, até três mensagens.
4. $urlLogo: URL de sua logomarca, dimensÃµes máximas 75px largura por 40px altura.

```
$data['billet'] = [
    'expiration'    => 3,
    'workingDays'   => false,
    'instructions'  => [
        'firstLine',
        'secondLine',
        'lastLine'
    ],
    'uriLogo' => 'http://seusite.com.br/logo.gif',
];
```