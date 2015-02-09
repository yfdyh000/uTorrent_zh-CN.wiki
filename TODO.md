# 疑难：
* BUNDLE 的含义。是否是捆绑包。暂定“包”。
* Gate 含义未理解，保留原文。官方ID:    DLG_GATE_TORRENT_00
* SysLink1、Button1、Radio1、Radio2 等几处，未理解，保留原文。
* 调查问卷中的 Gambling和Dating【赌博/投机；婚恋状况-交往中；】
* Scrapes 未理解。

# 存疑：
+ 底部的“用户”面板的列
  * Peer Download Rate/用户下载速度。也许是指被通知的对方最大速率。
  * Queued/排队中，可能翻译不准确。可能是发送缓冲区。
  * Relevance/相关性。可能是共享文件重叠率。
* arbitrary read 任意读取。是否是指随机读取，或者是任意/任何一次读取。
* secs ahead of ghost、secs ahead of eye、seconds of underrun、deadline piece、hole piece、hole piece、next hole 未理解。可能与流传输相关。
* 几段“This wizard will guide”待测试，有内容存疑的变量。
* 区块视图中，#和# of Blocks列的定义。

# 待优选：
* holepunch 打洞 打孔 穿越 穿透。UDP打洞，NAT穿透，待确认是哪个。
* unchoke = 直译解除阻塞/解除拒绝/非阻塞、疏通/通畅。BT的Optimistic unchoke算法。会优先与非choke即unchoke状态的peer交换数据。
* payload 有效负载/有效载荷。都是术语，未确定哪个更好。负载有多重含义（系统负载）。但载荷亦有重量、压力的意思。
* donthaves 未拥有/非拥有，未确定哪个更好。非拥有可能理解为非“拥有”类消息。但未似乎也不佳。
* delayed，已延迟的，还是已推迟的
* chunks和piece的区别，此前是区块和块，现改为单元（chunks仅此一例）和区块（多处译为“区块”）。还有blocks，部分也是区块/数据块的意思。分块。
+ 原文的访问键英文被保留情况下，如&Labs，应该直接保留&L，还是结尾新增(&L)。保留似乎符合惯例，但界面中似乎无法直观看到，比如点开帮助菜单时，按下Alt将导致菜单收回。
* Inactive 不活动 无活动。
* announce 通告 宣告；通知。哪个比较好。
* Tracker，是否有必要和可以改成/翻译成“跟踪器”/追踪器/其他翻译。不便于搜索和对比术语，但也许便于理解概念。
* ... 是否有必要改成单字符的…中文全角半个省略号。待观察各系统和字体上的效果。记得XP上好像会显示在中间，可能不好看。
* rate 是否要改成速率，更准确，速度是speed。
* 部分上传/下载是否要改成上行/下行，因为虽然是上传/下载数据，但不是文件数据而是传输开销。

# 待反馈（已反馈，等待回复）：
* 速度-串流，next hole和encoded rate无法翻译。＃可翻译，在旧版本中。
* 一处these commands似乎应该是following parameters，已在翻译中更改。
* Add RSS Feed...、Add Device...等菜单 原文缺少访问键。可能是使用频率较低，有意为之。
* Play File 按钮 无法翻译。
* 部分省略号是..而不是...，比如传输到..。原因不明，疑似丢失。已在翻译中更改。
* Plus upgrade对话框标题，应该更新，已经更名为Pro。
* 勾选更新到测试版、更新前通知我，检查更新，出现的对话框中的内容大多无法翻译。
* 某段描述中有两个 Queued - 12，重复。
* 设置-播放-Choose your...及下拉框 无法翻译。
* 设置-播放，底部描述：代表内建...，您可以提供...，这两个字符串的翻译所在位置不明。
* 设置-标签，自动标签-定义 列的描述和"包含"中的(Default)无法翻译。
* Trackers-Status, No such host is known. 无法翻译。
* 信息面板，传输状态的内容无法翻译。
