### 1. PHP7安装

大家都知道php7内核对变量内存分配方式，由堆上分配修改为从栈上分配等优化，在性能上有了不少提升，有测试说相比php5.6性能提升了两倍。
由于php7底层zend engine相关zval结构变化和内存方配方式的变化等原因，在扩展开发时，也会有一些不太一样。因此在开发此扩展时，就放弃了php7以下版本，也是对鼓励大家用偿试php7。

php7下载地址:http://php.net/downloads.php
* wget http://cn2.php.net/get/php-7.0.3.tar.gz/from/this/mirror
* tar zxvf php-7.0.3.tar.gz
* cd php-7.0.3
* ./configure --prefix=/usr/local/php7
* make
* make install

### 2. 安装appnet扩展
如果没有git先安装git命令 apt-get install git
* git clone https://github.com/lchb369/appnet.git
* cd appnet
* /usr/local/php7/bin/phpize
* ./configure --with-php-config=/usr/local/php7/bin/php-config
*  make
*  make install

就这样喽，如果顺利的话，输出phpinfo()确认下吧。
