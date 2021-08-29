## Component
### using cli
> make component using cli 
```
php artisan make:component Notification
```
> blade file
```
<x-notification description="count 1"/>
```

> php file
```
<?php

namespace App\View\Components;

use Illuminate\View\Component;

class Notification extends Component
{
    public $description;

    /**
     * Create a new component instance.
     *
     * @return void
     */
    public function __construct($description)
    {
        //
        $this->description = $description;
    }

    /**
     * Get the view/contents that represent the component.
     *
     * @return \Illuminate\Contracts\View\View|\Closure|string
     */
    public function render()
    {
//        return <<<blade
//<h3>blade</h3>
//blade;
        return view('components.notification');
    }
}

```

### manually
> welcome.blade.php
```
<x-layout>
    <h1>Welcome</h1>
</x-layout>

```
> components/layout.blade.php
```
<div class="grid grid-cols-1 md:grid-cols-2">
                @props([
                    'items' => [
                        'Documentation' => 'Laravel has wonderful, thorough documentation covering every aspect of the framework. Whether you are new to the framework or have previous experience with Laravel, we recommend reading all of the documentation from beginning to end.',
                        'Laracasts' => ' Laracasts offers thousands of video tutorials on Laravel, PHP, and JavaScript development. Check them out, see for yourself, and massively level up your development skills in the process. ',
                        'Laravel News' => 'Laravel News is a community driven portal and newsletter aggregating all of the latest and most important news in the Laravel ecosystem, including new package releases and tutorials.'
                    ]
                ])
                @foreach($items as $title => $description)
                    <x-item title="{{$title}}" description="{{$description}}"></x-item>
                @endforeach
            </div>
```