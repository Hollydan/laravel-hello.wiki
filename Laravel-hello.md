## 2019/01/09
 - 1071 Specified key was too long; max key length is 1000 bytes
     - 在 \app\Providers\AppServiceProvider.php 文件中，boot 方法定义 stringlength 的默认值为 191
 - 点击 logout 时提示，Symfony \ Component \ HttpKernel \ Exception \ MethodNotAllowedHttpException
     - 将 logout 路由改为：Route::get('logout', 'Auth\LoginController@logout')->name('logout');（不知道为什么）

## 2019/01/22
 - Class App\Handlers\ImageUploadHandler does not exist
     - -> 先检查了 namespace 和 use 名称都没有错；
     - -> 然后执行 composer dump-autoload，还是没有效果；
     - -> 后来在 UsersController.php 类 update 方法中改用传统的实例化对象 ` $uploader = new ImageUploadHandler(); ` 发现 debug 中提示了错误。至此，再改回依赖方式` public function update(UserRequest $request, ImageUploadHandler $uploader, User $user)` 也 ok 了。
