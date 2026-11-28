# 流萤 Liuying — AI 面试助手（macOS · Apple Silicon）

> 实时面试转录 + AI 回答生成 + 知识库加持的桌面助手。
> 本仓库只放**安装包发布**，不含源码。

## 下载

| 版本 | 日期 | 大小 | 下载 |
|---|---|---|---|
| 0.2.15 | 2026-11-28 | ~587 MB | [Liuying-0.2.15-mac-arm64.zip](https://github.com/lanmao1123/liuying-release/releases/download/v0.2.15/Liuying-0.2.15-mac-arm64.zip) |

**固定最新版链接**（发新版后自动指向新版，不用改）：

```
https://github.com/lanmao1123/liuying-release/releases/latest/download/Liuying-0.2.15-mac-arm64.zip
```

> 注意：固定链接含版本号文件名，大版本升级后文件名会变，届时更新本 README 即可。

## 安装（免签名包，首次打开多一步）

1. 下载 ZIP 并解压，把 **流萤.app** 拖进「应用程序」文件夹
2. 双击打开，macOS 会提示「无法验证开发者」——**先点「取消」**
3. 打开 **系统设置 → 隐私与安全性**，拉到底部点 **「仍要打开」**
4. 之后每次打开都正常，不再提示

仅支持 **Apple Silicon（M1/M2/M3/M4）** 的 Mac。

## 校验（可选）

```
shasum -a 256 Liuying-0.2.15-mac-arm64.zip
# bfe3223e582ad777c66b36feb0273b51b2582d15a0a05f32fe4c959f75410960
```

## 网盘备用通道（国内直连）

- 夸克网盘：见各版本 Release 说明页附的分享链接（GitHub 直连慢/失败时用）

## 版本历史

### 0.2.15（2026-11-28）
- 资金收口与计价整改：任务最终收口互斥（finalizing 状态机 + 看门狗恢复）、任务创建冻结价格快照、批准/执行输出上限同源
- 安全：本地语音引擎私有目录与空闲断开、登录散列并发闸门、敏感 IPC 来源校验、账号代际隔离、升级备份剥离明文密钥
- 语音：内置本地 ASR 模型（paraformer / sensevoice / fsmn-vad），安装即可离线转写
- 已知说明：包未做 Apple 公证，首次打开需按上面步骤放行

## 夸克网盘备用通道

GitHub 直连慢或失败时，用夸克网盘（分享链接在对应 Release 页说明中）。

## 常见问题

**Q: 提示「已损坏，无法打开」？**
终端执行：`sudo xattr -rd com.apple.quarantine /Applications/流萤.app`，再打开。

**Q: 我的 Mac 是 Intel 芯片能用吗？**
不能。当前仅支持 Apple Silicon（M1/M2/M3/M4）。Intel 版在路线图中。
