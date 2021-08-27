### Test with raw email
```
Mail::raw('Hello World!', function($msg) {$msg->to('myemail@gmail.com')->subject('Test Email'); });
```

### create email
```
php artisan make:mail CarEmail -m car.notification
```