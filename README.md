## ⚠️ 重要警告（请先看）

- 本页免费订阅链接通常会被大量用户同时使用，不具备稳定和安全条件。
- 高复用节点常见问题：IP 污染、出口被风控、速度波动、隐私不可控。
- 内容创作者（短视频、直播、自媒体、电商运营）请不要使用此类免费订阅作为生产网络。
- 原因很直接：IP 不干净或被滥用历史命中风控后，容易触发平台限流、账号异常或登录验证升级。
- 链接来自网络，仅作学习与测试用途，使用时请务必遵守当地法律法规。

## 翻墙交流群（Telegram）

[@fanqiangjiaoliu](https://t.me/fanqiangjiaoliu)

## 免费机场订阅链接（12小时更新）

- Clash 订阅链接

```
https://blog.ermao.net/sub/clash/ermao.net
```

- V2Ray 订阅链接

```
https://blog.ermao.net/sub/v2ray/ermao.net
```

## 使用体验截图

低峰期可以看视频，高峰期可能会有点卡顿。

![免费机场 示例图片](https://image.ermao.net/images/article/oh8wwokl/image.png)

![免费机场 示例图片](https://image.ermao.net/images/article/oh8wwokl/image-1.png)

## 客户端使用教程

- 📱 [Android](https://blog.ermao.net/article/eh8f4n86/)
- 🖥 [Windows](https://blog.ermao.net/article/0gematwc/)
- 🍎 [iOS](https://blog.ermao.net/article/z747kgjd/)
- 💻 [macOS：Clash Verge Rev 下载与订阅配置](https://afqkit.com/tools/clash-verge-rev/)

## 常见问题（FAQ）

### 免费机场适合长期使用吗？

不适合。免费订阅更适合临时测试或短时应急，长期使用建议选择口碑稳定的付费服务。

### 为什么创作者不建议使用免费订阅？

因为共享出口 IP 往往历史复杂，命中平台风控概率更高，容易出现内容限流、账号登录异常等问题。

## 付费订阅推荐

我搜罗的一些比较便宜好用的机场，觉得免费订阅不好使的朋友们可以在这里面找找。

[https://blog.ermao.net/posts/vpn](https://blog.ermao.net/posts/vpn)

想横向比较月付、年付和不限时流量包，可以看 [Pyjichang 机场套餐对比](https://www.pyjichang.com/vpnrecs/)。

## 连通性分类

每次自动采集后保留 `subscribe/` 下的完整订阅，
另生成以下三个目录（各含 `clash.yml` 和 `v2ray.txt`）：

- `subscribe/reachable/`：从本次运行机器可以建立 TCP 连接的节点。
- `subscribe/unreachable/`：TCP 连接或 DNS 解析失败的节点。
- `subscribe/untested/`：UDP/QUIC 协议、无法解析地址或非公网地址，不判定为不可用。

在线分类订阅（将链接中的 `clash` 换成 `v2ray` 可获取对应格式）：

- [TCP 可连接](https://blog.ermao.net/sub/reachable/clash/ermao.net)
- [连接失败](https://blog.ermao.net/sub/unreachable/clash/ermao.net)
- [未检测](https://www.ermao.net/sub/untested/clash/ermao.net)

[检测报告](https://www.ermao.net/sub/health.json)保存检测时间和分类数量。
这不是代理认证、出口访问或速度测试；可连接不等于代理可用，失败也可能是运行机器的网络限制。
