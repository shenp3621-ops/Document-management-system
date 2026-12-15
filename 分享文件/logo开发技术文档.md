# 飞羽 Logo 资产说明（交付给开发者必读）

## 一、文件清单

| 文件 | 尺寸 / 内容 | 用途 | 禁止用途 |
|---|---|---|---|
| icon-b.ico | ICO 容器，内含 16/24/32/48/64/128/256 | 应用主图标：PyInstaller EXE 图标、桌面快捷方式、任务栏、Alt+Tab | 不要用 PNG 代替 |
| icon-s.ico | ICO 容器，同上 7 尺寸，简化版（去掉印章细节、头部占比更大） | 系统托盘图标 | 托盘不要用 icon-b.ico，16px 下印章会糊成脏点 |
| icon-b-1024.png | 1024x1024 RGB | 宣传物料、关于页大图、商店页 | 不要用于托盘或 exe 图标 |
| icon-b-256.png | 256x256 RGB，白底 | 界面内品牌标识、README、文档插图 | — |
| icon-b-round-256.png | 256x256 RGBA 带透明，圆形裁切 | 深色/彩色背景上的品牌标识 | 浅色白底场景用 icon-b-256.png |

## 二、接入方式

1) PyInstaller（feiyu.spec）
    exe = EXE(..., name='Feiyu', icon='assets/logo/icon-b.ico', console=False)
    datas = [('assets', 'assets')]   # 缺这行运行时会找不到图标

2) 系统托盘（ctypes）
    TRAY_ICON_PATH = resource_path('assets/logo/icon-s.ico')   # 必须用 ico
    hIcon = LoadImageW(None, TRAY_ICON_PATH, IMAGE_ICON, 0, 0, LR_LOADFROMFILE)
    Windows 会按当前 DPI 从 ICO 容器里挑 16/24/32，给 png 会糊。

3) 前端 CSS
    :root { --brand-icon: url("/assets/logo/icon-b-256.png"); }
    :root[data-theme="night"] { --brand-icon: url("/assets/logo/icon-b-round-256.png"); }

4) 资源路径
    def resource_path(rel):
        base = getattr(sys, '_MEIPASS', os.path.dirname(os.path.abspath(__file__)))
        return os.path.join(base, rel)

## 三、硬性约束（违反即算 bug）

1. 不得重新绘制、重生成、矢量化这些图片。人物头像矢量化会变成色块噪点。
2. 不得修改文件名。构建脚本与 spec 按上表路径硬编码。
3. ico 不要重新生成。容器里已含 7 个尺寸，重新 save 会丢尺寸。
4. 托盘与 exe 图标必须分开使用（icon-s.ico / icon-b.ico）。
5. 只用相对路径，禁止写死绝对路径。
6. 打包必须把 assets/ 加入 datas。

## 四、验收清单

- 双击 exe，任务栏图标为圆形朱砂红徽章，不是 Python 默认图标
- 桌面快捷方式 256px 下能看到角色与红环
- 托盘 16px 下能看出蝴蝶结 + wink 脸，不是色块
- 深色主题下品牌标识用圆形透明版，无白色方块
- 缩放 125%/150%/200% 不模糊
- 卸载后无残留

## 五、版权备注

角色与图标为 AI 辅助生成 + 人工整理。对外发布前需确认生成工具商用授权；
若角色设定来自第三方约稿，需取得原作者授权或重绘归属版本；建议在关于页标注来源。
