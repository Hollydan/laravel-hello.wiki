## 2019/01/09
 - 1071 Specified key was too long; max key length is 1000 bytes
     - 在 \app\Providers\AppServiceProvider.php 文件中，boot 方法定义 stringlength 的默认值为 191
