### Test with raw email
```
Mail::raw('Hello World!', function($msg) {$msg->to('myemail@gmail.com')->subject('Test Email'); });
```

### create email
```
php artisan make:mail CarEmail -m car.notification
```

## Testing
```
 /** @test * */
    public function the_listener_fires_an_email()
    {
        Mail::fake();
        $this->get('/pokemons/2?email=nourwushu@gmail.com');
        Mail::assertSent(PokemonMail::class);

    }
```
### with queue
```
Mail::assertQueued(PokemonMail::class);
```