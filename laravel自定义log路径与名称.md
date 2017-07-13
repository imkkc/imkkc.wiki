laravel自定义log路径与名称，或者叫日志分离。

在controller中

use Illuminate\Support\Facades\Log;//直接use Log; 也行

function里这样写

Log::useFiles(storage_path().'/logs/'.date('Y-m-d').'_debug.log','debug');  //自定义的路径与名称

Log::debug('日志的标题信息',array('id'=>1234,'name'=>'xiaohua','email'=>'123@qq.com'));

在storage/logs/会看到这样的效果

storage/logs/2017-07-13_debug.log //自定义文件日志

storage/logs/laravel.log //系统默认日志，它永远是最全的，自定义的日志也会在这里

可以用这个方法将不同级别日志、或者根据项目自身业务类型，将日志分离出来存放在另一个位置方便查看