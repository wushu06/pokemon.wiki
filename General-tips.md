<details>
<summary>what is difference between bind and singelton?</summary>

>singleton will persist the class whereas bind will create a fresh class each time it is called

```
 $this->app->bind(PaymentGateway::class, function ($app){
            return new PaymentGateway('GBP');
        });      
```
</details>  

<details>
<summary>Clear cache</summary>

>clear all cache

```
 php artisan optimize:clear     
```
>other commands to clear cache
```
php artisan config:clear && php artisan cache:clear && php artisan route:clear && php artisan view:clear  && php artisan event:clear  
```
>clear cache and rebuild at same time
```
php artisan view:cache
php artisan event:cache
```
</details>  
