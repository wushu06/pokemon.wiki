### define sync connetion 
> .env
```
QUEUE_CONNECTION=database
// or 
QUEUE_CONNECTION=redis 

REDIS_CLIENT=predis

```
> app/config.php
```
 'Redis' => Illuminate\Support\Facades\Redis::class,
```

```
composer require predis
```

### define what should be queueable

> you can create a job to run the queues

> you can add ShouldQueue interface to listeners 
```
class CarListener  implements ShouldQueue
// or email
class CarEmail extends Mailable implements ShouldQueue
```
> you can dispatch a job anywhere
```
Route::get('/dispatch', function (){
   dispatch( function (){
      logger('job dispatched');
      // or use a job class 
      event(CarJob::dispatch($car));
   });
});
```

### now dispatch doesnt work instantly (we need worker to process the job)

```
php artisan queue:work

```

### create table if you are using database connection

```
php artisan queue:table
php artisan migrate
```

### run the job in the background
```
php artisan queue:work &
// 
jobs -l
// to log job 
php artisan queue:work > storage/logs/jobs.log &
```

### tips:

- add chain function to dispatch to delay and `now()->addMinutes(2)`
- any new changes queue:restart because we running it as daemon
- `php artisan help queue:work (--timout and --tries)`
- after fixing the issue you can run queue:retry
- using horizon and add tag to monitor and add tag method to the job class
- use horizon gate to control who can access the url