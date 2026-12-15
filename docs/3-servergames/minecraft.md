# 我的世界（Minecraft）
包含最常用的Mod和插件后台：PaperMC，Forge，CurseForge，Spigot

---

## 1.推荐配置
**使用下面的工具，快速选择适合您需求的服务器配置**  
<iframe src="/tools/quick_server_selector.html?game=minecraft"
    width="510px" 
    height="370px" 
    style="border: 1px solid #ccc; border-radius: 8px;" 
>
</iframe>

## 2.后台简介
- **🪵【必填】服务器类型**  
<small>见下方的列表，切换不同服务器类型，将影响安装脚本的识别逻辑</small>  
<small>**⚠️注意：切换后，请手动删除所有文件，并在【高级设置】分页点击 “重装服务器”（更推荐直接用【一键安装】，见 3.1）**</small>  

| 服务器类型 | 适用场景 | 核心特点 | 插件/模组支持 |
| :--- | :--- | :--- | :--- |
| **Vanilla (原版)** | 极简生存、好友开荒 | 官方纯净体验，最稳定，通常版本最新 | 不支持 |
| **Paper (插件)** | 商业服、多人社区 | 插件门户服，性能占用最低，防作弊强 | 仅插件  |
| **Forge (模组)** | 大型模组生存 | 历史悠久，模组生态最丰富，兼容性强 | 大型模组 |
| **NeoForge (模组)** | 1.20.1+ 现代模组服 | Forge 的现代化分支，性能与架构更优 | 大型模组 |
| **Fabric (模组)** | 生电、轻量化生存 | 启动极快，占用内存小，生电玩家首选 | 轻量模组 |
| **CurseForge (整合包)** | 国际大作 (如 RLCraft) | 自动从CF下载整合包，无需手动上传 | 预制整合包 |
| **GuoChan (整合包)** | 国内热门整合包 | 流行的全中文包，一键安装，新手友好 | 预制整合包 |

- **🔴【高级】服务器 Jar 文件名**  
<small>注：默认为 `server.jar`，通常无需修改，第三方自定义模组包可根据需要修改</small>
  
- **⭐️【常用】MC游戏版本**  
<small>注：填写手动版本后此项失效，修改版本后请务必同步更改右上角的 Java 镜像版本</small>

- **🔴【高级】手动游戏版本**  
<small> 填写不包含在常用列表中的版本（如 1.20.6）留空不生效，修改后请务切换右上角 Java镜像版本</small>

- **🧩【模组】具体版本号**   
<small>必须和客户端一样，填写示例：Paper `100`|Fabric `0.16.13`|Forge `47.4.2`|NeoForge `20.4.194`</small>

- **🧩【模组】Fabric版本（API模组）**  
<small>自动安装 API 模组，Fabric模式专用。填写格式示例：`0.92.0+1.20.1`</small>

- **📦【整合包】CF模组包-Project ID**  
<small>填写 CF模组包 项目ID（位于页面右侧）例如：RL-Craft 为 `285109` <a href="#37curseforge">点击查看获取方法</a></small>

- **📦【整合包】CF模组包-File ID**  
<small>填写 CF模组包 文件ID（位于文件URL最后）例如：RL-Craft 最新服务包为 `4612990` <a href="#37curseforge">点击查看获取方法</a></small>

- **📦【整合包】国产模组包-ModPack**  
<small>选择预设好的国产整合包服务端，如《愚者》或《乌托邦》<a href="#38guochan">点击查看模组包列表</a></small>

![后台界面](/assets/minecraft/minecraft-egg-backend.png)  

- **🎮【游戏】服务器MOTD**  
<small>服务器在联机列表显示的简短介绍，部分版本不支持中文，推荐使用英文</small>

- **🎮【游戏】正版验证**  
<small>开关正版验证模式。关闭后离线玩家使用PCL2客户端可进入，但所有玩家皮肤将会失效</small>

- **🎮【游戏】游戏难度**  
<small>设置世界难度：peaceful (和平), easy (简单), normal (普通), hard (困难)</small>

- **🎮【游戏】游戏模式**  
<small>设置默认模式：survival (生存), creative (创造), adventure (冒险), spectator (旁观)</small>

- **🎮【游戏】最大玩家数量**  
<small>设置服务器最大同时在线人数， 不推荐设置过高</small>

- **🎮【游戏】地图种子**  
<small>注：留空则使用随机种子，推荐使用<a href="https://www.chunkbase.com/apps/seed-map">Chunkbase Seed Map</a>查看种子地形</small>

- **🎮【游戏】允许飞行**  
<small>是否允许玩家在生存模式下飞行。模组服建议开启此项</small>

## 3.开服教程

### 3.1.一键安装（推荐）

**✅首选：左侧【一键安装】，选好核心与版本即可。**

**核心快切（Vanilla / Paper / Forge / NeoForge / Fabric）：**

> 1. 打开左侧 **一键安装**
> 2. **核心选择**：选需要的服务端核心
> 3. **核心版本**：选择 MC 版本（列表来自官方接口实时拉取，首次加载约需 2 秒）
> 4. **具体版本**：Paper / Forge 选 build 号；NeoForge / Fabric 没有二级版本，直接沿用核心版本
> 5. 点 **一键安装**，在弹窗里核对核心版本与具体版本
> 6. 点 **开始安装**，等待完成，结束后会自动跳回控制台

**🔴警告：安装前请先到【数据备份】建一份备份。**

![核心快切](/assets/minecraft/oneclick-core-1.png)  

**国产整合包（GuoChan）：**

> 1. 在【一键安装】下方的卡片列表里，按名称或描述搜索
> 2. 卡片上直接能看到：核心与 MC 版本、整合包版本、模组数量、推荐配置、Java 版本
> 3. 需要客户端包就点卡片上的 **客户端包** 按钮下载
> 4. 点 **一键安装** → 弹窗三步确认 → **开始安装**
> 5. 装完游戏版本与 Java 已自动匹配，不需要再去【游戏参数】改任何变量

**ℹ️卡片按钮显示"未登记"= 这个整合包还没绑定到本服务器，请联系客服开通，或用 3.8 的手动方案。**

**✅安装结束后到【系统日志】→ 安装日志 看结果；失败时请把整段日志发给客服。**

**ℹ️ 下面的 3.2 ~ 3.8 是"手动指定参数 + 重装"的备选方案，只在需要固定某个 build、使用列表里没有的版本、或一键安装不可用时使用。**

![整合包卡片列表](/assets/minecraft/oneclick-pack-1.png)  

### 3.2.Java版本选择
**由于MC各类分支较多，请参考游戏版本选择后台的Java版本**

| Minecraft版本号                  | Java(JDK) 推荐版本 |
| --- | --- |
| 1.7 ~ 1.12.2                    | 8                |
| 1.16 ~ 1.16.5                   | 8/11             |
| 1.17 ~ 1.20.5                   | 17               |
| 1.20.6 ~ 1.21.11                | 21               |
| 26.1+                           | 25               |
<hr/>

### 3.3.Vanilla（原版）

- **原版优化不是很好，通常建议使用Paper，除非是最新版**  
但需要注意Paper默认关闭了部分游戏特性，来防止服务器卡顿
- 比如：刷沙机的传送门周边区域加载，所以需要两个人在传送门两边
- 比如：地毯机的位移刷物品特性（可以在Paper的Global设置里面开启）  

<hr/>
  
### 3.4.Paper（插件）
> 1. 修改 **服务器类型** 为 Paper
> 2. 修改 **MC游戏版本** 和 **具体版本号（选填）** 参数
> 3. 参考 **[Java版本选择](#32java)**，在右上角，选择正确的Java
> 4. 打开 **高级设置** 分页，点击 **重新安装服务器**
> 5. 等待安装完成，结果可在 **【系统日志】→ 安装日志** 中查看

**注：可以使用底部的[快速版本查询工具](#8)来查询对应版本的Paper版本号**  

- Paper为Bukkit的分支，同时兼容Spigot，但仍有部分插件在两者之间存在兼容性问题  
Paper的插件可以直接放入**插件文件夹Plugins**里，通常可以从[SpigotMC](https://www.spigotmc.org/)下载  

<hr/>

### 3.5.Neo/Forge（模组）
> 1. 修改 **服务器类型** 为 Forge 或 NeoForge
> 2. 修改 **MC游戏版本** 和 **具体版本号（选填）** 参数
> 3. 参考 **[Java版本选择](#32java)**，在右上角，选择正确的Java
> 4. 打开 **高级设置** 分页，点击 **重新安装服务器**
> 5. 等待安装完成，结果可在 **【系统日志】→ 安装日志** 中查看

**注：可以使用底部的[快速版本查询工具](#8)来查询对应版本的Forge/NeoForge版本号**  

<hr/>

### 3.6.Fabric（模组）
> 1. 修改 **服务器类型** 为 Fabric
> 2. 修改 **MC游戏版本** 和 **具体版本号（选填）** 参数
> 3. 【可选】修改 **Fabric版本（Fabric API模组）** 参数，自动安装 Fabric API 模组
> 4. 参考 **[Java版本选择](#32java)**，在右上角，选择正确的Java
> 5. 打开 **高级设置** 分页，点击 **重新安装服务器**
> 6. 等待安装完成，结果可在 **【系统日志】→ 安装日志** 中查看

**注：可以使用底部的[快速版本查询工具](#8)来查询对应版本的Fabric版本号**  

<hr/>

### 3.7.CurseForge（整合包）
#### 3.8.1.服务器端  
**✅菜菜云MLSG支持CF模组包的服务器端自动安装**  
**ℹ️按照以下教程操作，即可3分钟安装对应服务器端**  

> 1. 修改 **服务器类型** 为 CurseForge
> 2. 按照下图在CurseForge官网找到对应的 **Project ID** 和 **File ID**
> 3. 填写 **CF模组包-Project ID** 和 **CF模组包-File ID** 参数
> 4. 参考 **[Java版本选择](#32java)**，在右上角，选择正确的Java
> 5. 打开 **高级设置** 分页，点击 **重新安装服务器**
> 6. 等待安装完成，结果可在 **【系统日志】→ 安装日志** 中查看 

<hr/>

**[CurseForge模组包列表](https://curseforge.com/minecraft/modpacks)，Project-ID在对应模组包主页右侧找到**  
**File-ID则在，具体文件页面的顶部URL最后部分（服务器必须要Server Pack的File-ID）**  
![CurseForge-IDs](/assets/minecraft/curseforge-1.png)
![CurseForge-IDs](/assets/minecraft/curseforge-2.png)
![CurseForge-IDs](/assets/minecraft/curseforge-3.png)
![CurseForge-IDs](/assets/minecraft/curseforge-4.png)  

<hr/>

#### 3.8.2.客户端包  
**客户端使用CurseForge教程如下，同样以上面的ATM9为例：**  

点击[CurseForge官网](https://www.curseforge.com/download/app)下载客户端安装器，下载完成后，搜索并安装对应的模组包  
![CurseForge客户端下载](/assets/minecraft/curseforge-client.png)
![CurseForge安装模组包](/assets/minecraft/curseforge-modpack.png)
![CurseForge其他功能](/assets/minecraft/curseforge-demo.png)  

<hr/>

### 3.8.GuoChan（国产包）
#### 3.8.1.服务器端

**✅菜菜云MLSG支持国产包服务器端自动安装**  
**ℹ️按照以下教程操作，即可3分钟安装对应服务器端**  

> 1. 修改 **服务器类型** 为 GuoChan
> 2. 选择 **国产模组包-服务端** 参数
> 3. 参考 **[Java版本选择](#32java)**，在右上角，选择正确的Java
> 4. 打开 **高级设置** 分页，点击 **重新安装服务器**
> 5. 等待安装完成，结果可在 **【系统日志】→ 安装日志** 中查看  
> 6. 可以在下方查看对应模组包的详细信息和客户端下载链接

点击打开➡ **[菜菜云MLSG - 国产包列表](https://manual.mr-leaves.com/tools/guochan_metadata.html)**，右键复制链接 **分享给好友一块选择** 哦！

<iframe src="/tools/guochan_metadata.html"
    width="100%" 
    height="375px" 
    style="border: 1px solid #ccc; border-radius: 8px;" 
>
</iframe>

<hr/>

#### 3.8.2.客户端包
**使用PCL2客户端安装国产包教程如下，同样以《愚者》为例：**

> 1. 下载PCL2客户端，点击 **[下载链接](/assets/minecraft/PCL2-2.13.1.1-20260816.exe)** 下载
> 2. 点击运行PCL2客户端，点击左下角 **版本选择**
> 3. 在版本选择界面，点击左侧的 **安装模组包**
> 4. 选择模组包 zip 文件，点击 **打开**
> 5. 等待安装完成后，选择右侧安装好的模组包
> 6. 返回主界面，点击 **启动游戏**

> 0.感谢PCL2的原作开发者，点击 **[支持作者](https://afdian.com/a/LTCat)** 为作者发电

![PCL2客户端下载](/assets/minecraft/PCL2-1.png)
![PCL2版本选择](/assets/minecraft/PCL2-2.png)
![PCL2安装模组包](/assets/minecraft/PCL2-3.png)

## 4.模组相关
### 4.1.安装模组
> 1. 首先在客户端正确添加 Mod
> 2. 测试 Mod 在本地正常工作
> 3. 阅读[大文件/多文件传输-图文教程](/2-serveradvanced/filetransfer/)
> 4. 拷贝模组到服务器 **mods** 文件夹内
> 5. 删除无法加载的模组（客户端专用模组）
> 6. 调整在**config**和**world/severconfig**里的 Mod 配置文件  
> 7. 分发客户端整合包给其他玩家

### 4.2.模组上手

- 由于模组服对服务器/客户端版本对应要求非常严格，推荐新玩家从CF打包好的模组包开始。**[CurseForge官网 - 模组包列表](https://curseforge.com/minecraft/modpacks)**  
- 更多其他第三方模组包（如MCmod，B站，笔记），需要玩家自己**提供服务器端模组包**，以及自己**分发客户端模组包**，且需保证所有玩家客户端版本和模组统一。  
<br>

### 4.3.服务器端
服务器端的制作通常需要按照下方的步骤和条件逐一实现，以下步骤仅作为参考教程。实际推荐您优先采用模组包作者所提供的对应服务器端模组包。除此之外，如果您无法自行制作服务器端，可以点击 **[前往下单-制作服务器端包](https://mlsg.mr-leaves.com/store/index.php?rp=/store/human/custompack)** 下单制作对应服务器端。

- 将客户端 `override` 包使用 安装器 加载补充成完整客户端整合包
- 服务器端包通常**不包含/需要移除**以下文件：
  - **mods文件夹下的客户端专用模组**，例如:
    - **光影/视觉类**：OptiFine，Sildur's Shaders，SEUS等
    - **性能优化类**：FoamFix，BetterFPS，FastWorkbench等
    - **客户端UI类**：JEI，JourneyMap，Xaero's Minimap
    - **客户端功能类**：Controlling，Mouse Tweaks，WAILA等
    - **客户端音乐类**：Music Player，Sound Filters等
  - **libraries**：客户端专用库，通常不需要上传到服务器
  - **jar**：客户端用jar文件，通常不需要上传到服务器
- 服务器端包通常**应该包含/保留**以下文件夹：
  - **mods**：模组文件夹，放置所有服务端模组
  - **config**：模组配置文件夹，放置所有模组的配置文件
  - **world**：预生成的地图文件夹，可能要从`save`文件夹里拷贝出来
  - **world/serverconfig**：服务端模组配置文件，大部分模组包没有
  - **kubejs**：模组脚本文件夹，不少模组包用来实现自定义脚本
  - **scripts**：模组脚本文件夹，部分模组包用来实现自定义脚本
  - **server.properties**：服务器属性配置文件，尤其是有自定义生成的
- 删除模组包根目录下的其他不必要的文件和文件夹
- 在本地准备好上述文件/文件夹后，使用[文件传输教程](/2-serveradvanced/filetransfer/)上传到服务器根目录
- 使用**【一键安装】**功能安装对应正确的服务器端核心，开始逐步测试运行
- 删除更多导致报错的模组，直到服务器能正常启动
- 待服务器正常启动，使用原始客户端连接测试加入
- 直至服务器能正常运行，客户端能正常加入，模组功能正常使用，才算完成服务器端制作
<br>

## 5.地图载入/生成速度

- **地图载入（已经探索的区域）**主要和内存大小有关，如果内存不够大，已经生成的地图则会载入很慢，一般8G足以，16G-24G最优，**大内存对 倍速/飞行 会有显著提升**。 
- **游戏生成（未探索过的区域）**和CPU有关系，绝大部分例如Paper和Spigot后端都支持多核心的地图渲染，多核心会显著提升地图生成速度。但对于多数模组服务器通常没有帮助。
- **模组服务器（单核心地图生成）**都会很慢，可以使用对应版本的 **[Chunky模组/插件](https://www.mcmod.cn/class/6239.html)** 来预生成地图，以提升玩家体验。
<br>

## 6.游戏指令和权限

**✅首选：直接打开左侧【快捷指令】，图形化管理玩家。**  
**（后台没显示【快捷指令】的服务器，请用下面的指令方式）**

> 1. **玩家列表**：点选一个玩家，卡片会标出 `已封禁` / `黑名单` / `白名单` 状态
> 2. **管理权限**：给选中玩家授予或撤销 OP
> 3. **游戏模式**：生存 / 创造 / 冒险 / 旁观，一键切换
> 4. **传送玩家**：把选中玩家传送到另一名玩家身边
> 5. **封禁 / 白名单**：禁止或恢复进入、加入或移出白名单
> 6. **世界操作**：发送广播、世界时间（白天/正午/夜晚/午夜）、天气（晴/雨/雷）、死亡掉落开关、重新生成世界

**⚠️注意：快捷指令改完后需要重启服务器才会生效。**

![快捷指令-玩家管理](/assets/minecraft/quickcmd-1.png)  

**ℹ️备选：直接在控制台输指令。**  
**在后台输入所有指令时**，**前面不需要加斜杠 `/`**，如下图所示 `/op 玩家游戏名称`，**后台直接输入 `op 玩家游戏名称` 即可**。**游戏内则需要正常输入 `/op 玩家游戏名称` （带斜杠）**。游戏内输入指令时，按下Tab键可以自动补全指令。**更多指令请参考[MC官方Wiki](https://minecraft.fandom.com/zh/wiki/%E5%91%BD%E4%BB%A4)**。

- 赋予玩家OP/管理员（指令权限）：`/op 玩家游戏名称`
- 显示全部可用指令：`/help`
- 查看当前地图种子：`/seed`
- 更改游戏模式：`/gamemode creative/survival/adventure/spectator`
- 更改生物破坏权限：`/gamerule mobGriefing true/false`  
- 死亡掉落物品：`/gamerule keepInventory true/false`

![MC指令](/assets/minecraft/op1.png)
![MC指令](/assets/minecraft/op2.png)

## 7.服务器属性设置
**服务器属性设置文件 `server.properties`，可以在后台的文件管理器中找到，可调整的参数如下：**  

- `online-mode`：正版验证，默认true，改成false允许盗版玩家进入（皮肤全部失效）
- `level-name`：地图名称，不可使用中文，不要使用空格，建议使用下划线或连字符，默认是world
- `level-seed`：地图种子，默认是随机（空值），可以在[chunkbase](https://www.chunkbase.com/apps/seed-map)上根据种子id查看种子地形
- `enable-command-block`：是否开启指令方块，如果要使用指令方块，设置为true
- `allow-flight`：是否允许飞行，默认false，如果有加装飞行模组，修改为true
- `view-distance`：视距，默认10，建议设置为8-12，过大会导致服务器卡顿
- `max-players`：最大玩家数量，默认20，建议设置为10-20，过大会导致服务器卡顿
- `keep-inventory`：死亡是否掉落物品，默认false，改成true后玩家死亡会保留物品
- `motd`：服务器MOTD，在联机列表显示的服务器简介，部分版本不支持中文，建议使用英文

## 8.快速版本查询器
**ℹ️说明：使用【一键安装】的核心快切时，版本列表已经内置并实时拉取，本工具只在"手动指定参数"的备选流程里需要。**  
<iframe src="/tools/fast_version_search.html"
    width="100%" 
    height="250px" 
    style="border: 1px solid #ccc; border-radius: 8px;" 
>
</iframe>
<br>