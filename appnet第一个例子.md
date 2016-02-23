如果已经装好了扩展，那就赶快来试试看吧,可能有的同学会问，扩展还没有配进php.ini呐，其实如果你很勤快的话，那就配下吧，如果没配，也可以用dl()函数加载的哦。先看代码吧。


* 1. <?php
* 1. function onConnect( $server , $fd )
* 1. {
* 1.       $pid = posix_getpid();
* 1.       echo "Client Connect:{$fd} pid={$pid} \n"; 
* 1. }

* 1. function onRecv( $server , $fd , $buffer )
* 1. {
* 1.      echo "Client Recv:[{$buffer}][{$fd}] \n";
* 1.      $header = $server->getHeader();
* 1.      $server->send( $fd , $buffer );
* 1. };

* 1. function onClose( $server , $fd )
* 1. { 
* 1.     echo "Client Close:$fd \n";
* 1. };

* 1. //on worker run start,you can init env.
* 1. function onStart( $server  )
* 1. {
* 1.     $pid = posix_getpid();
* 1.     echo "On Worker Start!! pid={$pid} \n";
* 1.     //3000ms means 3second    
* 1.     $server->timerAdd( 3000 , "onTimerCallback" , "paramsxxx" );
* 1. };

* 1. //on worker shutdown,you must save data in last time.
* 1. function onFinal( $server  )
* 1. {
* 1.     $pid = posix_getpid();
* 1.     echo "On Worker Final!! pid={$pid} \n";
* 1. };

* 1. function onTimerCallback( $server , $timer_id ,  $params )
* 1. {
* 1.     $pid = posix_getpid();
* 1.     echo "onTimerCallback  ok,worker pid={$pid},timer_id={$timer_id}...\n";
* 1.     //if do not remove it, it will be call this function forever    
* 1.     $server->timerRemove( $timer_id );        
* 1. }

* 1. dl( "appnet.so");
* 1. $server = new appnetServer( "0.0.0.0" , 3011 );
* 1. $server->setOption( APPNET_OPT_WORKER_NUM , 1 );
* 1. $server->setOption( APPNET_OPT_REACTOR_NUM, 1 );
* 1. $server->setOption( APPNET_OPT_MAX_CONNECTION , 10000 );
* 1. $server->setOption( APPNET_OPT_PROTO_TYPE , APPNET_PROTO_MIX );
* 1. $info = $server->getInfo();

* 1. $server->addEventListener( APPNET_EVENT_CONNECT , "onConnect");
* 1. $server->addEventListener( APPNET_EVENT_RECV ,    "onRecv");
* 1. $server->addEventListener( APPNET_EVENT_CLOSE ,   "onClose");
* 1. $server->addEventListener( APPNET_EVENT_START ,   "onStart");
* 1. $server->addEventListener( APPNET_EVENT_FINAL ,   "onFinal");

* 1. $server->run();
* 1. ?>
