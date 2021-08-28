<details>
<summary>create service class</summary>

> this is normal class where you put your service logic

```
<?php
declare(strict_types=1);

namespace App\Facades;

class PostalCardService
{
    private $to;
    private $message;

    public function __construct($to, $message)
    {

        $this->to = $to;
        $this->message = $message;
    }

    /**
     * @param $subject
     */
    public function sayHello($subject): void
    {
        $data = [
            'subject' => $subject,
            'to' => $this->to,
            'message' => $this->message,
        ];
        dump('message sent ' . implode(',', $data));
    }

}

```
</details>  

<details>
<summary>register your service in app service provider</summary>


```
  public function boot()
    {
        $this->app->singleton( PostalCardService::class, function($app){
            return new PostalCardService('noureddine', 'some facade message');
        });
    }
```
</details>  

<details>
<summary>Create facade to resolve function and arguments</summary>


```
<?php
declare(strict_types=1);
namespace App\Facades;

class PostalCard
{
    /**
     * @param $name
     * @return mixed
     */
    public static function resolveMethod($name){
        return app()[$name];
    }

    /**
     * @param $method
     * @param $arguments
     * @return mixed
     */
    public static function __callStatic($method, $arguments)
    {
       return self::resolveMethod(PostalCardService::class)
           ->$method(...$arguments);
    }

}
```
</details>  

<details>
<summary>use the facade now and call the service function</summary>

> in route or controller

```
Route::get('/facade', function (){
    PostalCard::sayHello('arg');
});
```
</details>  

<details>
<summary>create an alias</summary>

> in config/app.php aliases arrat

```
'Card' => App\Facades\Card::class,
```
> create alias class
````
<?php
declare(strict_types=1);
namespace App\Facades;

use Illuminate\Support\Facades\Facade;


class Card extends Facade
{

    /**
     * Get the registered name of the component.
     *
     * @return string
     */
    protected static function getFacadeAccessor(): string
    {
        return PostalCardService::class;
    }
}

````
</details>  
