如果已经装好了扩展，那就赶快来试试看吧,可能有的同学会问，扩展还没有配进php.ini呐，其实如果你很勤快的话，那就配下吧，如果没配，也可以用dl()函数加载的哦。先看代码吧。

`<?php
dl( "appnet.so");

function onConnect( $server , $fd )
{
	$pid = posix_getpid();
        echo "Client Connect:{$fd} pid={$pid} \n"; 
}

function onRecv( $server , $fd , $buffer )
{
       echo "Client Recv:[{$buffer}][{$fd}] \n";
       $server->send( $fd , $buffer );
	
};

function onClose( $server , $fd )
{ 
	echo "Client Close:$fd \n";
};

function onStart( $server  )
{
	
};

function onFinal( $server  )
{

};

$server = new appnetServer( "0.0.0.0" , 3011 );

$server->setOption( APPNET_OPT_PROTO_TYPE , APPNET_PROTO_MIX );

$server->addEventListener( APPNET_EVENT_CONNECT , "onConnect");

$server->addEventListener( APPNET_EVENT_RECV ,    "onRecv");

$server->addEventListener( APPNET_EVENT_CLOSE ,   "onClose");

$server->addEventListener( APPNET_EVENT_START ,   "onStart");

$server->addEventListener( APPNET_EVENT_FINAL ,   "onFinal");

$server->run();
?>
`

