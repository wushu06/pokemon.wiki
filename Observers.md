## Using observer to fire an event AND/OR to be consumed by listener
### create Observer which will be fired on the model boot function
```
// \App\Observers\PostObserver
class PostObserver
{
    public function created(Post $post)
    {
      //  $this->handler($post);
    }
   public function updated(Post $post)
    {
    }
    .....
```
> model
```
  protected static function booted()
    {
        parent::booted();
        self::observe(PostObserver::class);
    }

  // or
  protected static function booted()
    {
        static::created(function ($car) {
             // fire job 
             event(CarJob::dispatch($car));
            // fire event
            CarEvent::dispatch($car);
            // or
            event(new CarEvent($car));
        });
    }
```
### using listeners to consume the payload passed
> EventServiceProvider
```
 protected $listen = [
        PostEvent::class => [
            PostListener::class
        ]
    ];

  // or in boot function 
       public function boot()
    {
        Event::listen(
            PokemonEvent::class,
            [PokemonListener::class, 'handle']
        );
    }
```
> PostEvent
```
    public function __construct(Post $post)
    {
        $this->post = $post;
    }
```

## Firing events and using Listeners

### Dispatch an event and pass payload to be consumed later

```
// $this->events instance of \Illuminate\Contracts\Events\Dispatcher
$this->events->dispatch('basket.stored', $payload )
```

### Define which listener class is going to listen to the observer and consume the payload
```
// \Nour\Basket\EventServiceProvider
// \App\Providers\EventServiceProvider

  protected $listen = [
        'basket.stored' => [
            BasketListener::class,
        ]
    ];
```

### Consume (handle) the payload in the listener class
```
// \Nour\Basket\Listeners\BasketListener
 public function handle($event = null)
    {
      //  dd(unserialize($event->content));
    }
```

### new way for event discovery
- when `make:event Bar` then `make:listener Foo -e Bar` you can add to EventServiceProvider method `ShouldDiscoverEvents` and return true instead of registering your events in the $events array

## Testing
```
<?php
namespace Tests\Unit;

use App\Events\CarEvent;
use App\Models\Car;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Event;
use Illuminate\Foundation\Testing\TestCase;
use Tests\CreatesApplication;

class CarTest extends TestCase
{
    use CreatesApplication;
    use RefreshDatabase;

    private $event;

    /** @test */
    public function it_can_fire_an_event()
    {
        Event::fake([
            CarEvent::class
        ]);
        $car = Car::factory()->create();

        $this->assertDatabaseHas('cars', ['id' => $car->id]);
        Event::assertDispatched(CarEvent::class);
    }
    /** @test */
    public function it_can_listen_to_an_event()
    {
        Event::fake([
            CarEvent::class
        ]);
        $car = Car::factory()->create();
        Event::assertDispatched(function (CarEvent $event) use ($car) {
            return $event->car->id === $car->id;
        });
    }

}
```
