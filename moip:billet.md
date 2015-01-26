## Definição
Com o comando `moip:billet` você define as configurações referente a boleto bancário.

## Usando
Pelo terminal no repositório do seu projeto execute o seguinte comando.
```
php artisan moip:billet
```

Feito isso você terá que:
* Definir se o boleto bancário estará ativado ou desativo no checkout, caso opte por desativado, não haverá mais nada ser feito em relação a configuração do boleto bancário.
* Caso opte por ativado você terá que definir o dia de vencimento do boleto após a emissão da fatura.
* Definir se o dias serão corridos ou dias úteis.
* Se preferir você pode definir as passagens que apareceram por padrão no boleto bancário, são no total três linhas de menssagens

