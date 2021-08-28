<details>
<summary>what is difference between bind and singelton?</summary>

>singleton will persist the class whereas bind will create a fresh class each time it is called

```
 $this->app->bind(PaymentGateway::class, function ($app){
            return new PaymentGateway('GBP');
        });      
```
</details>  
