## top Menu
in Plugin.php


```
public function registerSideNavSettings()
    {

        return [
            'foohello' => [
                'label' => 'FooHello',
                'description' => '',
                'category' => 'FooHello',//侧边栏分组
                'icon' => 'icon-pencil',
                'url'         => Backend::url('foohello'),
                'order' => 500,
                'context'=>['modules.foohello'],
                'keywords' => 'foohello',
                'permissions' => [],
            ],
            'foohellos' => [
                'label' => 'FooHello',
                'description' => '',
                'category' => 'FooHello',//侧边栏分组
                'icon' => 'icon-pencil',
                'url'         => Backend::url('foohello/foohellos'),
                'order' => 500,
                'context'=>['modules.foohellos'],
                'keywords' => 'foohellos',
                'permissions' => [],
            ],
        ];
    }
```