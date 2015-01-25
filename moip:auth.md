## Definição
Com o comando `moip:auth` você define as configurações referente a autenticação na api na API do Moip

## Usando
Pelo terminal no repositório do seu projeto execute o seguinte comando
```
php artisan moip:auth
```

Feito isso você terá que:
* Definir o ambiente em que será criado e pago (caso use checkout tranparente), responda `yes` para o ambiente de produção ou `não` case use o ambiente de desenvolvimento (Sandbox)
* A conta do ambiente definido, que é chamado pelo Moip de recebedor primário
* Token de acesso a API que dentro do painel é obtido em ferramente>API MoIP>Chaves de acesso 
* Key de acesso a API que dentro do painel é obtido em ferramente>API MoIP>Chaves de acesso. Por key ser uma senha ela não é exibida no console ao ser digitado.

