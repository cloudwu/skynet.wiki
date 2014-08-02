```lua
local mc = require "multicast"
```
引入 multicast 模块后，你可以使用 skynet 的组播方案。你可以自由创建一个频道，并可以向其中投递任意消息。频道的订阅者可以收到投递的消息。

你可以通过 new 函数来创建一个频道对象。你可以创建一个新频道，也可以利用已知的频道 id 绑定一个已有频道。
```lua
local channel = mc.new()  -- 创建一个频道，成功创建后，.channel 是这个频道的 id 。
local c2 = mc.new {
  channel = channel.channel,  -- 绑定上一个频道
  dispatch = function (channel, source, ...) return,  -- 设置这个频道的消息处理函数
}
```
如上面的例子，new 函数可以接收一个参数表。channel 是频道 id ，dispatch 是订阅消息的回调函数。如果你不给出 channel id ，则新创建出一个频道来。

通常，由一个服务创建出频道，再将 .channel 这个 id 通知别的地方。获得这个 id 的位置，都可以绑定这个频道。

`channel:publish(...)` 可以向一个频道发布消息。消息可以是任意数量合法的 lua 值。

光绑定到一个频道后，默认并不接收这个频道上的消息（也许你只想向这个频道发布消息）。你需要先调用
`channel:subscribe()` 订阅它。

如果不再想收到该频道的消息，调用 `channel:unsubscribe` 。

当一个频道不再使用，你可以调用 `channel:delete()` 让系统回收它。注：多次调用 `channel:delete` 是无害的，因为 channel id 不会重复使用。在频道被销毁后再调用 subscribe 或 publish 等也不会引起异常，但订阅是不起作用的，消息也不再广播。
