
1、项目根目录运行 

composer require barryvdh/laravel-debugbar

2、配置文件config/app.php 

在providers下追加 Barryvdh\Debugbar\ServiceProvider::class,

就这样刷新下页面就看到底部的调试利器