# 折光 FOLD · iPad

[下载 Swift Playground 工程](https://github.com/deliciouskfc/FOLD-iPad-Updates/releases/download/v1.9.9/FOLD_1.9.9_iPad_iPhone.swiftpm.zip)　·　[查看版本说明](https://github.com/deliciouskfc/FOLD-iPad-Updates/releases/latest)

## 首次使用

需要 iPadOS 17 或更新版本，以及能打开 Swift 5.9 App Playground 的 Swift Playground。

1. 下载文件名以 `.swiftpm.zip` 结尾的压缩包，在「文件」里轻点解压。
2. 用 Swift Playground 打开解压得到的 FOLD 工程。也可以在 Swift Playground 中点「浏览」找到它，再点「运行」。
3. 直接选择「导入照片」或「联机拍摄」。工程不附带示例照片。

## 以后更新

从 1.9.8 起，折光启动时会检查新版本。也可以在顶部「？」里点「检查更新」，或关闭启动检查。已在使用 1.9.8 的用户可通过应用获取 1.9.9。如当前网络无法自动连接，也可直接下载上方的新版工程。

- 点「更新」后，首次按系统提示选择一个可写的文件夹。推荐在「我的 iPad」下新建 FOLD 文件夹，选文件夹即可。
- 折光下载、验证并保存独立工程。保留原有工程，同名时为新工程加序号。系统仍允许访问时，会沿用选择的文件夹。
- 先导出还没保存的成片。选择 Swift Playground 打开新版并点「运行」。若系统没有提供打开选项，请在 Swift Playground 中点「浏览」，根据折光提示的位置和文件名打开。下载完成后，原窗口仍是旧版。
- 网络暂时不可用时可以继续离线修图。GitHub 下载中断时可重试，也可以使用页面顶部的下载链接。

## 文件与隐私

本仓库分发包含可读源码的 Swift Playground 工程和签名版本清单。设备检查、下载更新只向 GitHub 请求清单及工程文件，不上传照片、编辑记录或自定义预设。清单 `fold-ipad.json` 供折光读取，无需手动下载。更新验证包含签名、版本、工程摘要和每个文件的完整性。请保留旧工程，直到新版运行正常。
