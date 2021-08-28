## Mockery & Spy
```
<?php
namespace Tests\Unit;

use App\Service;
use Tests\TestCase;
use Mockery;

class ServiceTest extends TestCase
{
    /** @test */
    public function test_something_can_be_mocked()
    {
//        $mock = Mockery::mock(Service::class, function ($mock){
//            $mock->shouldReceive()->process('something')->once();
//        });
//        $this->instance(Service::class, $mock);
        // OR
//        $this->instance(Service::class, Mockery::mock(Service::class, function ($mock){
//            $mock->shouldReceive()->process('something')->once();
//        }));
        // OR on laravel 8
        $this->mock(Service::class, function ($mock){
            $mock->shouldReceive()->process('something')->once();
        });
        $this->get('/services');

    }
    /** @test */
    public function test_something_can_be_mocked_received()
    {
        $mock = Mockery::mock(Service::class);
        $this->instance(Service::class, $mock);
        $this->get('/services');
        $mock->shouldHaveReceived('process', ['something'])->once();
    }

    /** @test */
    public function test_something_can_be_spy()
    {
        $spy = $this->spy(Service::class);
        $this->get('/services');
        $spy->shouldHaveReceived()->process('something');

    }
    /** @test */
    public function test_something_can_be_mocked_vanilla()
    {
       $service = $this->getMockBuilder(Service::class)
            ->setMethods(['process'])
            ->getMock();
        $service->expects(self::once())
            ->method('process')
            ->willReturn('something');
        $this->instance(Service::class, $service);
        $this->get('/services');

    }
}

```