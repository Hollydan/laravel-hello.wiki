## 2019/01/09
 - 1071 Specified key was too long; max key length is 1000 bytes
     - 在 \app\Providers\AppServiceProvider.php 文件中，boot 方法定义 stringlength 的默认值为 191
 - 点击 logout 时提示，Symfony \ Component \ HttpKernel \ Exception \ MethodNotAllowedHttpException
     - 将 logout 路由改为：Route::get('logout', 'Auth\LoginController@logout')->name('logout');（不知道为什么）
