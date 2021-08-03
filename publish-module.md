modify Modules/FooHello/composer.json

```
{
    "name": "livewire-cms/foo-hello-module",
    "description": "",
    "type":"laravel-module",

    "authors": [
        {
            "name": "wpjscc",
            "email": "wpjscc@gmail.com"
        }
    ],
    "extra": {
        "laravel": {
            "providers": [],
            "aliases": {

            }
        }
    },
    "autoload": {
        "psr-4": {
            "Modules\\FooHello\\": ""
        }
    }
}

```

push to  github 

submit to  https://packagist.org/



```
composer require livewire-cms/foo-hello-module:dev-master -vvv
```

see [https://github.com/livewire-cms/foo-hello-module](https://github.com/livewire-cms/foo-hello-module)


