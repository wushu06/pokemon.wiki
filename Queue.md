### define sync connetion 
> .env
```
QUEUE_CONNECTION=sync

REDIS_CLIENT=predis

```
> app/config.php
```
 'Redis' => Illuminate\Support\Facades\Redis::class,
```

> redis
```
composer require predis
```
### now dispatch doesnt work instantly (we need worker to process the job)
```
php artisan queue:work

```

### create table

```
php artisan queue:table
php artisan migrate
```

### delay queue
```
 add chain function to dispatch to delay and now()->addMinutes(2)
```

### tips:
- any new changes queue:restart because we running it as daemon
- `php artisan help queue:work (--timout and --tries)`
- after fixing the issue you can run queue:retry
- using horizon and add tag to monitor and add tag method to the job class
- use horizon gate to control who can access the url