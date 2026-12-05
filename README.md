[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[快速开始](#一键安装) · [更新日志](CHANGELOG.md) · [问题反馈](https://github.com/kearycool/nft-forward/issues)

# nft-forward

Nftables 端口转发管理脚本（一键安装 + 交互菜单 + 快捷命令），给多 VPS 中转机用的。

## 一键安装

在 VPS 的 root 终端执行（需要 `bash`、`curl`）：

```bash
curl -fsSL -o install-nft-forward.sh https://raw.githubusercontent.com/kearycool/nft-forward/refs/heads/main/install-nft-forward.sh && bash install-nft-forward.sh
```

安装器先把脚本下载到文件、校验通过才安装，不直接管道进 bash。

安装后在任意目录输入 `nft-forward` 或 `zf` 呼出菜单。已有机器更新到最新版：

```bash
nft-forward update
```

## 主要能力

- **不碰代理**：只建自己的两张 nft 表。DNAT 只对本机地址生效，MASQUERADE 和放行只对已被 DNAT 的连接生效，不会抢走或改掉代理、Docker 的流量。
- **添加即生效**：改规则自动保存并应用，重启后 systemd 自动恢复。
- **目标支持域名**：添加时解析一次，存 IP。
- **端口段转发**：同段一条规则，异段按 1:1 展开；端口支持前导零。
- **端口冲突检查**：添加前自动查监听端口、其他 DNAT、Docker 发布端口，占了直接拒绝；同端口已有规则时拒绝静默覆盖，改用 edit。
- **上线前检查**：`nft-forward check` 一键排查碰撞风险，第 7 节还会做内核预演。
- **原子加载**：规则全部校验通过才一次性生效，失败自动回滚；更新失败自动恢复到旧版本。
- **ip_forward 检查**：每次应用规则前确认转发开关开着，开不成且有非 127.0.0.1 规则时直接报错。

## 快速开始

```bash
nft-forward add 18080 1.2.3.4 80 both   # 本机 18080 转发到 1.2.3.4:80，TCP+UDP
nft-forward list                        # 查看转发规则
nft-forward status                      # 查看状态
nft-forward check                       # 上线前检查
nft-forward del 18080                   # 删除规则
```

```bash
nft-forward add <本机端口> <目标IP或域名> [目标端口] [tcp|udp|both]
```

目标端口不填默认跟本机端口一样，协议不填默认 both。支持端口段，例如 `add 10000-10010 1.2.3.4`。

## 菜单

```
1) 添加转发规则
2) 删除转发规则
3) 查看转发规则
4) 查看状态（转发开关 + 服务 + 规则）
5) 重新应用规则（手动改过配置文件 / 实时规则丢了才用）
6) 修改转发规则
7) 清空全部规则
8) 上线前检查（代理是否会受影响）
9) 更新脚本（从 GitHub 拉最新版）
10) 卸载
0) 退出
```

## 要求

- Linux VPS，root 权限。
- nftables（没有会自动装，支持 apt / dnf / yum / apk / pacman / zypper）。
- 只支持 IPv4 目标，IPv6 转发不支持。

## 注意

- 转发 22 端口会二次确认。
- 上生产机之前先跑菜单 8（上线前检查），有 `!!` 的先处理。
- 更新不要先卸载，卸载会删除全部转发规则。

当前版本：v42
