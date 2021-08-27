## Cron Job
### Prepare the environment 
> crontab -e 
```
* * * * * /usr/local/bin/php -q /Users/nour/Desktop/sites/cms/artisan schedule:run >>  /Users/nour/Desktop/sites/cms/storage/logs/cron.log 2>&1
```

### make the job
> php artisan make:job PostsJob

```
// \App\Jobs\PostsJob
    public function handle()
    {
       Log::info(' data ');
    }
```
### set the schedule 
> \App\Console\Kernel
```
   protected function schedule(Schedule $schedule)
    {
       $schedule->command('post:delete')->everyMinute();
    }
```

## Command
### create command
> php artisan make:command PostCommand
```
// \App\Console\Commands\PostCommand
   protected $signature = 'post:delete {--id=}'; 
   public function handle()
    {
        $id = $this->option('id');
    }
```
### register command
> \App\Console\Kernel
```
    protected $commands = [
        \App\Console\Commands\PostCommand::class
    ];
```
> run command
```
php artisan post:delete --id=53
```


