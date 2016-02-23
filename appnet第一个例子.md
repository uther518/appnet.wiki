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