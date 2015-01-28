### Retorno
O método `MoipApi::postOrder($data)` retorna o método `MoipApi::response()`
```
stdClass Object
(
    [getXML]
    [replyXML]
    [token]
    [url]
)
```

Method | Response
-------|----------
MoipApi::response()->getXML | XML que  é enviado
MoipApi::response()->replyXML | XML de resposta
MoipApi::response()->token | Token do checkout
MoipApi::response()->url | URL do checkout