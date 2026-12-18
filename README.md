# LockScreenAutoLock（锁屏熄屏延迟）

iOS 越狱插件：在**未解锁的锁屏状态**下，把屏幕自动熄灭时间固定为指定秒数，卸载后恢复系统默认。

不注入 SpringBoard、不常驻进程，只在安装时改写 SpringBoard 的偏好文件，因此不额外耗电，也不与系统更新冲突。

## 适用环境

- iOS 15.0 及以上（已在 iPhone 15,3 / iOS 16.2 实测）
- **rootless 越狱**：Dopamine、palera1n rootless，架构 `iphoneos-arm64`，越狱根为 `/var/jb`

rootful 环境（`iphoneos-arm`）的包未包含在本仓库。

## 版本

| 文件 | 熄屏时长 |
| --- | --- |
| `LockScreenAutoLock_45s_rootless.deb` | 45 秒 |
| `LockScreenAutoLock_60s_rootless.deb` | 60 秒 |
| `LockScreenAutoLock_90s_rootless.deb` | 90 秒 |

三个版本共用同一个包名 `com.doubao.lslocktimeout`、同一版本号 `3.9.0`，可以直接互相覆盖安装，包管理器按重装处理，不会提示降级。

## 安装

用 Sileo / Zebra 打开对应 deb，或在终端执行：

```
dpkg -i LockScreenAutoLock_60s_rootless.deb
```

安装后 cfprefsd 与 SpringBoard 会自动重启一次，属正常现象。锁屏后静置，屏幕应在设定秒数后熄灭。

## 实现方式

改写 `/var/mobile/Library/Preferences/com.apple.springboard.plist`（二进制 plist，`mobile:mobile 0600`，写入前 84 个键，写入后 86 个键）中的两个键：

| 键名 | 类型 | 写入值 | 作用 |
| --- | --- | --- | --- |
| `SBMinimumLockscreenIdleTime` | CFNumber（double） | 45.0 / 60.0 / 90.0 | 真正生效的最短锁屏空闲时间 |
| `SBLockScreenAutoLockTime` | CFNumber（int） | 45 / 60 / 90 | 系统"自动锁定"显示值 |

写入流程：读整份 plist → 改两个键 → 序列化为 bplist00 → 写同目录临时文件 → `chown 501:501`、`chmod 0600` → `rename` 覆盖 → 重启 cfprefsd 与 SpringBoard 使新值生效。

两个键需要成对写入：只把 `SBMinimumLockscreenIdleTime` 降到 1 秒，90 秒限制会立刻失效，说明限制实际来自这个"最短值"。

## 卸载

```
dpkg -r com.doubao.lslocktimeout
```

`postrm` 会删除这两个键并重启 SpringBoard，锁屏时长回到系统默认。

## 注意

- 在「设置 → 显示与亮度 → 自动锁定」里改动选项会覆盖插件写入的值，需要重新安装或手动执行一次 `lsitset set <秒数>`。
- 系统大版本升级后偏好文件结构可能变化，升级后建议重装一次。
- 安装与写盘过程会记录到 `/var/mobile/Library/Preferences/com.doubao.lslocktimeout.log`，排错时可查看键数量是否由 84 变为 86。
