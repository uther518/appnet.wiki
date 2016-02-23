如果已经装好了扩展，那就赶快来试试看吧,可能有的同学会问，扩展还没有配进php.ini呐，其实如果你很勤快的话，那就配下吧，如果没配，也可以用dl()函数加载的哦。先看代码吧。


<?php
function onConnect( $server , $fd )
{
      $pid = posix_getpid();
      echo "Client Connect:{$fd} pid={$pid} \n"; 
}

function onRecv( $server , $fd , $buffer )
{
     echo "Client Recv:[{$buffer}][{$fd}] \n";
     $header = $server->getHeader();
     $server->send( $fd , $buffer );
};

function onClose( $server , $fd )
{ 
    echo "Client Close:$fd \n";
};

//on worker run start,you can init env.
function onStart( $server  )
{
    $pid = posix_getpid();
    echo "On Worker Start!! pid={$pid} \n";
    //3000ms means 3second    
    $server->timerAdd( 3000 , "onTimerCallback" , "paramsxxx" );
};

//on worker shutdown,you must save data in last time.
function onFinal( $server  )
{
    $pid = posix_getpid();
    echo "On Worker Final!! pid={$pid} \n";
};

function onTimerCallback( $server , $timer_id ,  $params )
{
    $pid = posix_getpid();
    echo "onTimerCallback  ok,worker pid={$pid},timer_id={$timer_id}...\n";
    //if do not remove it, it will be call this function forever    
    $server->timerRemove( $timer_id );        
}

dl( "appnet.so");
$server = new appnetServer( "0.0.0.0" , 3011 );
$server->setOption( APPNET_OPT_WORKER_NUM , 1 );
$server->setOption( APPNET_OPT_REACTOR_NUM, 1 );
$server->setOption( APPNET_OPT_MAX_CONNECTION , 10000 );
$server->setOption( APPNET_OPT_PROTO_TYPE , APPNET_PROTO_MIX );
$info = $server->getInfo();

$server->addEventListener( APPNET_EVENT_CONNECT , "onConnect");
$server->addEventListener( APPNET_EVENT_RECV ,    "onRecv");
$server->addEventListener( APPNET_EVENT_CLOSE ,   "onClose");
$server->addEventListener( APPNET_EVENT_START ,   "onStart");
$server->addEventListener( APPNET_EVENT_FINAL ,   "onFinal");

$server->run();
?>

