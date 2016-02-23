<p>如果已经装好了扩展，那就赶快来试试看吧,可能有的同学会问，扩展还没有配进php.ini呐，其实如果你很勤快的话，那就配下吧，如果没配，也可以用dl()函数加载的哦。先看代码吧。<br /><br /></p>
<div class="cnblogs_code">
<pre><span style="color: #008080;"> 1</span> &lt;?<span style="color: #000000;">php
</span><span style="color: #008080;"> 2</span> <span style="color: #0000ff;">function</span> onConnect( <span style="color: #800080;">$server</span> , <span style="color: #800080;">$fd</span><span style="color: #000000;"> )
</span><span style="color: #008080;"> 3</span> <span style="color: #000000;">{
</span><span style="color: #008080;"> 4</span>       <span style="color: #800080;">$pid</span> =<span style="color: #000000;"> posix_getpid();
</span><span style="color: #008080;"> 5</span>       <span style="color: #0000ff;">echo</span> "Client Connect:{<span style="color: #800080;">$fd</span>} pid={<span style="color: #800080;">$pid</span>} \n"<span style="color: #000000;">; 
</span><span style="color: #008080;"> 6</span> <span style="color: #000000;">}
</span><span style="color: #008080;"> 7</span> 
<span style="color: #008080;"> 8</span> <span style="color: #0000ff;">function</span> onRecv( <span style="color: #800080;">$server</span> , <span style="color: #800080;">$fd</span> , <span style="color: #800080;">$buffer</span><span style="color: #000000;"> )
</span><span style="color: #008080;"> 9</span> <span style="color: #000000;">{
</span><span style="color: #008080;">10</span>     <span style="color: #0000ff;">echo</span> "Client Recv:[{<span style="color: #800080;">$buffer</span>}][{<span style="color: #800080;">$fd</span>}] \n"<span style="color: #000000;">;
</span><span style="color: #008080;">11</span>     <span style="color: #800080;">$header</span> = <span style="color: #800080;">$server</span>-&gt;<span style="color: #000000;">getHeader();
</span><span style="color: #008080;">12</span>     <span style="color: #800080;">$server</span>-&gt;send( <span style="color: #800080;">$fd</span> , <span style="color: #800080;">$buffer</span><span style="color: #000000;"> );
</span><span style="color: #008080;">13</span>     
<span style="color: #008080;">14</span> <span style="color: #000000;">};
</span><span style="color: #008080;">15</span> <span style="color: #0000ff;">function</span> onClose( <span style="color: #800080;">$server</span> , <span style="color: #800080;">$fd</span><span style="color: #000000;"> )
</span><span style="color: #008080;">16</span> <span style="color: #000000;">{ 
</span><span style="color: #008080;">17</span>     <span style="color: #0000ff;">echo</span> "Client Close:<span style="color: #800080;">$fd</span> \n"<span style="color: #000000;">;
</span><span style="color: #008080;">18</span> <span style="color: #000000;">};
</span><span style="color: #008080;">19</span> <span style="color: #008000;">//</span><span style="color: #008000;">on worker run start,you can init env.</span>
<span style="color: #008080;">20</span> <span style="color: #0000ff;">function</span> onStart( <span style="color: #800080;">$server</span><span style="color: #000000;">  )
</span><span style="color: #008080;">21</span> <span style="color: #000000;">{
</span><span style="color: #008080;">22</span>     <span style="color: #800080;">$pid</span> =<span style="color: #000000;"> posix_getpid();
</span><span style="color: #008080;">23</span>         <span style="color: #0000ff;">echo</span> "On Worker Start!! pid={<span style="color: #800080;">$pid</span>} \n"<span style="color: #000000;">;
</span><span style="color: #008080;">24</span>     <span style="color: #008000;">//</span><span style="color: #008000;">3000ms means 3second    </span>
<span style="color: #008080;">25</span>     <span style="color: #800080;">$server</span>-&gt;timerAdd( 3000 , "onTimerCallback" , "paramsxxx"<span style="color: #000000;"> );
</span><span style="color: #008080;">26</span> <span style="color: #000000;">};
</span><span style="color: #008080;">27</span> <span style="color: #008000;">//</span><span style="color: #008000;">on worker shutdown,you must save data in last time.</span>
<span style="color: #008080;">28</span> <span style="color: #0000ff;">function</span> onFinal( <span style="color: #800080;">$server</span><span style="color: #000000;">  )
</span><span style="color: #008080;">29</span> <span style="color: #000000;">{
</span><span style="color: #008080;">30</span>     <span style="color: #800080;">$pid</span> =<span style="color: #000000;"> posix_getpid();
</span><span style="color: #008080;">31</span>     <span style="color: #0000ff;">echo</span> "On Worker Final!! pid={<span style="color: #800080;">$pid</span>} \n"<span style="color: #000000;">;
</span><span style="color: #008080;">32</span> <span style="color: #000000;">};
</span><span style="color: #008080;">33</span> <span style="color: #0000ff;">function</span> onTimerCallback( <span style="color: #800080;">$server</span> , <span style="color: #800080;">$timer_id</span> ,  <span style="color: #800080;">$params</span><span style="color: #000000;"> )
</span><span style="color: #008080;">34</span> <span style="color: #000000;">{
</span><span style="color: #008080;">35</span>     <span style="color: #800080;">$pid</span> =<span style="color: #000000;"> posix_getpid();
</span><span style="color: #008080;">36</span>     <span style="color: #0000ff;">echo</span> "onTimerCallback  ok,worker pid={<span style="color: #800080;">$pid</span>},timer_id={<span style="color: #800080;">$timer_id</span>}...\n"<span style="color: #000000;">;
</span><span style="color: #008080;">37</span>     
<span style="color: #008080;">38</span>     <span style="color: #008000;">//</span><span style="color: #008000;">if do not remove it, it will be call this function forever    </span>
<span style="color: #008080;">39</span>     <span style="color: #800080;">$server</span>-&gt;timerRemove( <span style="color: #800080;">$timer_id</span><span style="color: #000000;"> );        
</span><span style="color: #008080;">40</span> <span style="color: #000000;">}
</span><span style="color: #008080;">41</span> 
<span style="color: #008080;">42</span> <span style="color: #008080;">dl</span>( "appnet.so"<span style="color: #000000;">);
</span><span style="color: #008080;">43</span> <span style="color: #800080;">$server</span> = <span style="color: #0000ff;">new</span> appnetServer( "0.0.0.0" , 3011<span style="color: #000000;"> );
</span><span style="color: #008080;">44</span> <span style="color: #800080;">$server</span>-&gt;setOption( APPNET_OPT_WORKER_NUM , 1<span style="color: #000000;"> );
</span><span style="color: #008080;">45</span> <span style="color: #800080;">$server</span>-&gt;setOption( APPNET_OPT_REACTOR_NUM, 1<span style="color: #000000;"> );
</span><span style="color: #008080;">46</span> <span style="color: #800080;">$server</span>-&gt;setOption( APPNET_OPT_MAX_CONNECTION , 10000<span style="color: #000000;"> );
</span><span style="color: #008080;">47</span> <span style="color: #800080;">$server</span>-&gt;setOption( APPNET_OPT_PROTO_TYPE ,<span style="color: #000000;"> APPNET_PROTO_MIX );
</span><span style="color: #008080;">48</span> <span style="color: #800080;">$info</span> = <span style="color: #800080;">$server</span>-&gt;<span style="color: #000000;">getInfo();
</span><span style="color: #008080;">49</span> 
<span style="color: #008080;">50</span> <span style="color: #800080;">$server</span>-&gt;addEventListener( APPNET_EVENT_CONNECT , "onConnect"<span style="color: #000000;">);
</span><span style="color: #008080;">51</span> <span style="color: #800080;">$server</span>-&gt;addEventListener( APPNET_EVENT_RECV ,    "onRecv"<span style="color: #000000;">);
</span><span style="color: #008080;">52</span> <span style="color: #800080;">$server</span>-&gt;addEventListener( APPNET_EVENT_CLOSE ,   "onClose"<span style="color: #000000;">);
</span><span style="color: #008080;">53</span> <span style="color: #800080;">$server</span>-&gt;addEventListener( APPNET_EVENT_START ,   "onStart"<span style="color: #000000;">);
</span><span style="color: #008080;">54</span> <span style="color: #800080;">$server</span>-&gt;addEventListener( APPNET_EVENT_FINAL ,   "onFinal"<span style="color: #000000;">);
</span><span style="color: #008080;">55</span> 
<span style="color: #008080;">56</span> <span style="color: #800080;">$server</span>-&gt;<span style="color: #000000;">run();
</span><span style="color: #008080;">57</span> 
<span style="color: #008080;">58</span> 
<span style="color: #008080;">59</span> ?&gt;</pre>
</div>
<p>&nbsp;</p>
<p>1,先从42行开始看吧。因为从这以下，才是appnet接口的核心。</p>
<p>&nbsp; <span style="color: #008080;">dl( "appnet.so"<span style="color: #000000;">);</span></span>加载扩展库appnet.so，如果在php.ini里已经配置extension = appnet.so的话，就不需要这行了。</p>
<p>2,43行是实例化一个appnetServer类，第一参数表示服务器监听IP，这里是0.0.0.0,表示<span class="m"><em>可以接收</em>所有网络段发来的连接。 比如内网ip是192.168.1.1, 则可以通过telnet 192.168.1.1 3011来访问，也可以通过127.0.0.1 3011来访问。如果将监听IP设为127.0.0.1的话，那么192.168.1.1则无法访问。 第二个参数是服务器要监听的端口。</span></p>
<p><span class="m">3，44-47行，是设置一些选项的参数。</span></p>
<pre>APPNET_OPT_WORKER_NUM  表示工作进程的数量，如果设置为N，意味着同时有几个进程在同时处理业务。其数量建议与CPU核数相同既可。如果太大，CPU在进程间切换的消耗会得不偿失。<br />APPNET_OPT_REACTOR_NUM 表示网络IO线程的数量，如果设置为M，意味着同时有M个线程与客户端接收和发送消息，每个线程都运行着一个epoll循环。理论上1G内存单线程可支持10万并发连接。所以这个值不需要开太多。最大不超过CPU核数。<br />APPNET_OPT_MAX_CONNECTION 最大连接数，如果连接数超过这个值，之后的请求都会被服务器拒绝。<br />APPNET_OPT_PROTO_TYPE 表示协议类型，目前分三种协议分别是TCP,HTTP,Websocket,此项属性的值有以下几个:<br /><br />APPNET_PROTO_TCP_ONLY 仅支持TCP协议，是默认的协议类型。如果用不上Http或Websocket协议建议使用默认设置。<br />APPNET_PROTO_HTTP_ONLY 仅支持HTTP协议，如果其它协议发送的消息，将会被抛弃。<br />APPNET_PROTO_WEBSOCKET_ONLY 仅支持websocket协议。<br />APPNET_PROTO_HTTP_MIX   支持TCP与HTTP混合协议<br />APPNET_PROTO_MIX      同时支持三种混合协议   <br /><br /></pre>
<p>4,48行 是获取相关服务器信息，可以print_r出来看一下。目前只有上述设置的选项值，未来会增加更多信息。</p>
<p>5,50-54行是注册socket事件回调函数，addEventListener的第一个参数是事件类型</p>
<pre>APPNET_EVENT_CONNECT 是有新连接到来事件<br />APPNET_EVENT_RECV  有新的客户端消息到来事件<br />APPNET_EVENT_CLOSE 有客户端主动断开事件<br />APPNET_EVENT_START 服务器启动成功后，当前进程回调事件。如果有N个worker进程，则会被回调N次，因为每个进程都会回调一次。此时可以做一些业务上的全局初始化操作，设置定时器等。<br />APPNET_EVENT_FINAL 关闭worker进程时回调，此时一定要将未保存的数据都保存下来，这是最后的机会。<br /><br />第二个参数是回调函数名称。比如&ldquo;onConnect&rdquo;也就是第2行的onConnect函数，依次类推，<br />需要注意的是，回调函数中的参数 务必要上述示例中一样，参数名可以不一样，但数量一定要匹配。而且这5个回调函数一定要实现，即便函数体为空也要写上。</pre>
<p>6,第2行中的$fd参数 <a href="http://baike.baidu.com/view/1303430.htm" target="_blank">文件描述符</a>(file descriptor),是socket编程中的常用语。当然也可以改为其它名称。</p>
<p>7,第10行$server-&gt;getHeader();方法是获取http头的。</p>
<p>8,第25行中的timerAdd方法是在当前进程添加一个定时器，上例中表示每3000ms，回调一次onTimerCallback方法。如果你已经测试过示例了，会发现其时只回调了一次，那是因为在onTimerCallback中timerRemove方法将定时器移除了，可以注除这行试一下。</p>
<p>9,第12行，send方法表示向客户端发送消息。</p>
<p>10，如果想关闭连接可以使用$server-&gt;close( $fd );关闭对应的连接。</p>
<p>11,第56行，最重要的一步，就是开始运行服务器。千万不能忘了写这一行哦。以上就是appnet的全部内容，是不是很简单使用呢。</p>
<p>&nbsp;</p>