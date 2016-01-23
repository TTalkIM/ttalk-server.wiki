#问题

XEP-0199协议规定了mod_ping进行心跳探测，支持C2S，S2S，C2C，S2C等机制，过于复杂。    
首先在mod_ping开启后，会通过gen_iq_handler注册urn:xmpp:ping这个IQ到ejabberd_sm和ejabberd_local。    
其次会注册sm_register_connection_hook，sm_remove_connection_hook，user_send_packet等hook。    
我们从ejabbed_sm中可以得知sm_register_connection_hook在open_session时候触发，sm_remove_connection_hook在close_session的时候出触发，从ejabbed_c2s中可得知每当用户发送数据的时候user_send_packet会被触发。

当我们深入mod_ping的代码的时候，我们可以发现，每次这些hook被触发后，都会重新尝试注册一个timer，此处会造成巨大的资源浪费。

#解决方向

首先，我们将修改为只有C2S的ping操作。    
其次，我们将使用erlang的socket数据函数比对两次心跳间的流量变化，而不是使用频繁的取消和开启timer的方式。      
最后，我们认为两次心跳，流量未发生任何变化，我们可以认为对方离线了

