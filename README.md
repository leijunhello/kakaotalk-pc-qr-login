# KakaoTalk 电脑版扫码登录故障排查

适用于 Windows 版 KakaoTalk 的两种情况：二维码一直加载或显示空白，以及**手机提示扫码登录成功，电脑端仍然转圈、进不了聊天界面**。即使浏览器可以正常上网，KakaoTalk 的登录连接仍可能遇到问题。

English summary: If KakaoTalk for Windows keeps spinning after your phone confirms the QR login, try a known-good single-hop proxy with TUN enabled. In one verified case, the original two-hop route stalled and a single-hop route signed in immediately. The exact cause is unknown. In v2rayN, a process rule can route KakaoTalk through that single hop while leaving the existing chain as the default proxy for other traffic.

## 手机确认成功，电脑仍在转圈

一次实测中，KakaoTalk 在原来的双跳链式代理下反复卡在扫码之后。电脑上的 HTTPS 测试有响应，客户端也能建立到 TCP `995` 的连接，但反复更换服务端地址尝试，始终没有进入聊天界面。保持 TUN 开启，切到一个单跳节点重新扫码后，电脑很快进入了好友列表和聊天界面。

这次切换同时改变了转发路径和出口，具体原因尚未查明。这项实测只涉及当时的两条线路，无法判断其他链式代理的表现，也无法确定故障发生的频率。

1. 保持电脑端 TUN 开启，临时切到一个独立的单跳节点。
2. 从 Windows 通知区域退出 KakaoTalk，再打开客户端并重新扫码。
3. 以**电脑能进入好友列表、打开聊天**为准。手机确认和测试端口能建立 TCP 连接都只能说明各自那一步有响应。
4. 如果单跳有效，可以用下面的规则只给 KakaoTalk 分流。

## v2rayN 分流：KakaoTalk 走单跳，其他代理流量走原链路

已验证环境为 Windows 版 KakaoTalk **26.10.0**、v2rayN **7.25.6** 和 Xray **26.11.9**。其他版本的界面、进程匹配和指定节点功能可能不同。

1. 在 v2rayN 保持 **TUN** 开启，主界面的默认活动配置选回原来的链式代理。
2. 在当前启用的路由方案中添加并启用规则。把规则的 **进程**设为 KakaoTalk 可执行文件的完整路径，**入站标签**设为 `tun`，**outboundTag** 选刚才验证可用的单跳节点。节点备注应当唯一，方便 v2rayN 解析到正确的配置。
3. 将规则放在会先匹配 KakaoTalk 流量的通用规则之前，保存并重载 v2rayN。原有的其他分流与直连规则继续用于符合条件的流量。
4. 打开 KakaoTalk，确认可以进入聊天。还可以在 v2rayN 的连接日志或 Xray 的出站统计里确认 KakaoTalk 命中单跳，并从其他软件发起一次走默认代理的请求确认链路。

以下是 v2rayN 路由规则示例。把 `我的可用单跳节点` 换成自己的节点备注，安装路径不同时修改 `process`。完整路径保留 `.exe`，用正斜杠 `/`。若从界面添加规则，可按同样的字段逐项填写。 [v2rayN 自定义路由说明](https://github.com/2dust/v2rayN/wiki/Description-of-custom-routing-rules) · [Xray 进程匹配说明](https://xtls.github.io/config/routing.html#process)

```json
[
  {
    "remarks": "KakaoTalk 单跳",
    "enabled": true,
    "type": "field",
    "inboundTag": ["tun"],
    "process": ["C:/Program Files/Kakao/KakaoTalk/KakaoTalk.exe"],
    "outboundTag": "我的可用单跳节点"
  }
]
```

本次实测中，重载后 KakaoTalk 的聊天连接恢复，单跳出站有实际收发流量，普通代理请求也通过原来的链式代理完成了 HTTPS 测试。

## 二维码没出来，或账号密码登录失败

- 先看代理日志，确认 KakaoTalk 的连接是否进入代理。若客户端没有使用系统代理，可在代理软件中尝试开启 **TUN**，然后重开 KakaoTalk。v2rayN 的 TUN 开关通常在主界面底部。Clash Verge Rev 通常在设置里提供 TUN 开关，安装服务或驱动时以客户端提示为准。使用其他 VPN 时，先确认它的路由是否覆盖了 KakaoTalk 的连接。
- 如果 KakaoTalk 明确提示国家或地区登录限制，检查 Kakao 账号安全设置和当前出口是否符合你的设置。普通的加载或超时无需先关闭账号保护，也无需先把手机和电脑的出口设为同一地区。
- 如果 Windows 防火墙提示授权，先核对应用和需要使用的网络类型。按实际需要授权。
- 若手机已确认，但电脑仍在转圈，优先做上面的单跳对照测试。该实测中重置本地数据后问题仍在，切换线路后才恢复。

## 常见 Windows 网络错误

| 错误代码 | 含义 |
| --- | --- |
| `10060` | 连接超时 |
| `10061` | 连接被拒绝 |
| `10013` | 套接字操作被拒绝 |
| `10054` | 现有连接被重置 |
| `10051` | 网络不可达 |
| `11001` | 找不到主机 |

这些是 Windows Winsock 错误。请结合客户端原始提示与实际连接日志排查。 [Microsoft Winsock 错误代码](https://learn.microsoft.com/windows/win32/winsock/windows-sockets-error-codes-2)

## ☕ 赞赏与支持

如果本教程成功帮您解决了 KakaoTalk 的登录问题，欢迎请作者喝杯咖啡！

<img width="310" alt="支付宝赞赏码" src="https://github.com/user-attachments/assets/4d469f7c-182f-4b95-ab2a-062da30609c9" />
