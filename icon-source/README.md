# Orca ADE HarmonyOS 图标

以 **Orca ADE** 名称本身为主视觉的 HarmonyOS 分层应用图标：放弃直接复用 Orca 的单一标志，改用「ORCA 小字 + ADE 大字」的字标徽章，并用深海蓝绿、冰白文字、铜色 Agent 星芒和青色洋流建立独立识别。

## 设计

- 背景层：`#0E5065 → #073447 → #031B26` 的深海蓝绿垂直渐变，叠加顶部冷色径向光；1024×1024，不透明。
- 前景层：Geist Bold 的 `ADE` 大字（已转曲，5 px 同色描边）、上方铜色 `ORCA` 小字、右上 Agent 四角星芒和下方两道青色洋流线；透明 PNG，不预裁系统圆角。
- 启动页图标：144×144，把同一图标按 25% 圆角遮罩导出，对应 `startWindowIcon`。
- 分层资源同时写入 `AppScope/resources/base/media`（桌面图标）与 `entry/src/main/resources/base/media`（Ability 图标）。

## 文件

- `icon.svg`：完整的 1024×1024 矢量母版，字标已转为独立路径，无需安装字体。
- `background.svg`、`foreground.svg`：可独立导出的分层矢量母版。
- `start-icon.svg`：144×144 启动页图标矢量母版。
- `icon.png`：1024×1024 完整合成图，用于预览或商店素材。
- `preview.png`：1600×1000 展示图，含圆角方形 / 圆形遮罩与 32–96 px 小尺寸预览。
- `background.png`、`foreground.png`、`start-icon.png`：由上面 SVG 导出的 PNG。

## 重新导出

使用 Chromium / Chrome headless 按 1x 尺寸栅格化；前景 SVG 需要透明背景。

```bash
CHROME="${CHROME:-/Applications/Google Chrome.app/Contents/MacOS/Google Chrome}"

shot() {
  "$CHROME" --headless=new --disable-gpu --hide-scrollbars --no-sandbox \
    --user-data-dir="${TMPDIR:-/tmp}/orca-icon-chrome-profile" \
    --force-device-scale-factor=1 --window-size="$1,$1" \
    --default-background-color=00000000 \
    --screenshot="$PWD/$2" "file://$PWD/$3"
}

shot 1024 background.png background.svg
shot 1024 foreground.png foreground.svg
shot 1024 icon.png icon.svg
shot 144 start-icon.png start-icon.svg
```

非 macOS 环境请把 `CHROME` 指向本机的 Chrome / Chromium 可执行文件。

导出后替换仓库根目录下的 `harmony/AppScope/resources/base/media/{background,foreground}.png`、`harmony/entry/src/main/resources/base/media/{background,foreground}.png` 和 `harmony/entry/src/main/resources/base/media/startIcon.png`。

## 许可

Orca 名称与项目按根目录 `LICENSE` 的 MIT 许可发布。`ADE` / `ORCA` 字标由仓库内的 Geist Bold（`docs/site/src/assets/fonts/Geist-Bold.ttf`）转为路径，Geist 使用 SIL Open Font License 1.1，版权与完整许可见 `docs/site/THIRD_PARTY_NOTICES.md`。
