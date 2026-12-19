# hub/

OSHub：profile 源码包与 component 源码包的本地托管、检索、校验和分发目录。

## 打包 system/profile 源码

```bash
osa package --system raspi5-microkernel-userdrivers-qemu
```

默认生成：

```text
hub/<system-name>-<version>-src.tar.gz
hub/<system-name>-<version>-src.tar.gz.sha256
```

也可以指定目录或归档路径：

```bash
osa package --system raspi5-microkernel-qemu --output hub/raspi5-mk-qemu
osa package --system learning-os-host --output /tmp/learning-os-src.zip
```

profile 源码包内是可直接重建的最小源码树：

```text
<package>/
├─ profiles/<profile>/system.yml   # 唯一清单，不额外生成 package.yml
├─ components/...                  # profile 选中的组件及其相对路径依赖
├─ system/families/...             # 所属 family
├─ system/platforms/...            # profile 指定平台
├─ system/shared/...               # ABI / Binding / driver / lib 元数据
├─ toolchains/...                  # 使用的工具链定义
└─ contracts/...                   # schema
```

二次构建：

```bash
tar -xzf hub/<system-name>-<version>-src.tar.gz -C /tmp
cd /tmp/<system-name>-<version>-src
osa build --system profiles/<profile>/system.yml
osa run --system profiles/<profile>/system.yml
```

也可以从任意目录直接指向包内 `system.yml`，`osa` 会自动定位源码树根：

```bash
osa build --system /tmp/<system-name>-<version>-src/profiles/<profile>/system.yml
```

## 打包 component 源码

```bash
osa package --component hello-service
```

默认生成：

```text
hub/<component-id>-<version>-src.tar.gz
hub/<component-id>-<version>-src.tar.gz.sha256
```

component 包保留 `components/<category>/<id>/` 目录结构，只包含该组件的
`component.yml`、源码、头文件和相关资源；不生成 `package.yml`。分类路径
（例如 `services/vfs`）会使用 `services-vfs-<version>-src.tar.gz` 避免同名冲突。
也可以通过位置参数打包：

```bash
osa package hello-service --output hub/hello-service-src.tar.gz
```

## 批量打包到 hub/

```bash
osa package --all
osa package --all --kind system
osa package --all --kind component
```

批量模式会按默认命名把 profile 和/或 component 源码包及 `.sha256` 写入 `hub/`。

## 可复现归档与校验

- `.tar.gz` / `.tar` / `.zip` 均按固定排序、固定时间戳和权限生成；同一源码重复打包哈希一致。
- 每个归档旁生成 `<archive>.sha256` 侧车文件，包内不增加 `package.yml`。
- `osa hub verify` 校验所有包；`osa install` 安装组件包时默认校验哈希，`--no-verify` 可跳过。

```bash
osa hub verify
osa hub verify --kind component
```

## 查看和搜索 hub 托管内容

```bash
osa hub
osa hub --kind system
osa hub --kind component
osa hub search paging
osa hub search hello --kind component
osa hub info hello-service
osa hub info learning-os-0.1.0-src.tar.gz
osa hub --json
```

`osa hub` 会自动识别：

- `System`：读取包内 `profiles/<profile>/system.yml`；
- `Component`：读取包内 `components/<category>/<id>/component.yml`。

不依赖额外的 `package.yml`。

## 本地安装 / 卸载 hub 中的 component

```bash
osa install hello-service
osa install hello-service@0.1.0
osa install --from hub/hello-service-0.1.0-src.tar.gz
osa install --from /tmp/out/hello-service-src.zip
osa install hello-service --force
osa uninstall hello-service
```

`osa install` 会：

1. 从 `hub/` 查找匹配组件包，或直接读取 `--from` 指定的目录/归档；
2. 对归档校验 `.sha256`（`--no-verify` 可跳过）；
3. 校验包内 `component.yml`；
4. 安装到当前仓库 `components/<category>/<id>/`。

安装后可以直接：

```bash
osa test --component hello-service
osa show hello-service
```

## GitHub Pages 与静态目录

`hub/` 同时是 osa-hub 仓库，自带静态目录页面：

- `index.html` + `assets/`：纯静态搜索页面，无外部 CDN 依赖；
- `index.json`：由 `osa hub index` 生成的可搜索包目录；
- 支持按名称、描述、`provides` / `requires` 接口、平台、目标搜索；
- 支持按 `System` / `Component`、target 筛选和排序；
- 详情页展示元数据、接口、SHA-256、下载链接，以及 `osa install` 或
  `osa build --system` 使用命令。

新增或更新包后生成索引：

```bash
osa package --all
osa hub index
```

`osa hub index` 默认扫描 `hub/` 并写入 `hub/index.json`，也会自动跳过
`index.json` 本身；可用 `--hub-dir` / `--output` 指定其他目录。

默认 hub 仓库地址为 `https://github.com/evilbinary/osa-hub.git`，会写入
`index.json` 的 `repository` 字段。后续可用参数或环境变量覆盖：

```bash
osa hub index --repo https://git.example.com/team/osa-hub.git
OSA_HUB_REPO=https://git.example.com/team/osa-hub.git osa hub index
```

默认源码仓库地址为 `https://github.com/evilbinary/OS-Anything.git`，会写入
`index.json` 的 `source_repository` 字段；页面“查看源码”链接会跳到对应
GitHub `tree/main/<source_path>`。可通过 `--source-repo` 或 `OSA_SOURCE_REPO`
覆盖：

```bash
osa hub index --source-repo https://git.example.com/team/OS-Anything.git
OSA_SOURCE_REPO=https://git.example.com/team/OS-Anything.git osa hub index
```

### 包预览图

包可以携带一张或多张预览图，显示在目录卡片和详情弹窗/大图弹窗中。多图会
在卡片显示 `1/N` 徽标，详情弹窗提供缩略图条切换主图，大图弹窗支持上一张/
下一张按钮和键盘左右键切换。

自动发现规则（按以下顺序收集并按自然顺序排列）：

- system：`profiles/<profile>/` 下的 `preview*`、`cover*`、`screenshot*`
  图片，以及 `profiles/<profile>/previews/` 目录中的所有图片
- component：`components/<category>/<id>/` 下的同名文件和 `previews/` 目录
- 支持扩展名：`.png` / `.jpg` / `.jpeg` / `.webp`

打包容器的目录会被原样包含，因此无需额外打包配置。也可以在清单中明确指定
多图顺序（支持本地相对路径或 http(s) URL，显式配置会覆盖自动发现）：

```yaml
# system.yml
metadata:
  previews:
    - images/cover.png
    - images/clock.png
    - https://example.com/demo.webp
  preview: images/cover.png   # 仍兼容单图写法

# component.yml
previews:
  - preview.png
  - preview-2.png
preview: preview.png          # 仍兼容单图写法
```

运行 `osa hub index` 时会自动从目录或归档中提取预览图到 `hub/previews/`，并在
`index.json` 的每个包条目里写入 `preview`（首图，兼容旧字段）和 `previews`
（完整有序列表）；没有图片的包在页面显示占位图。

### 包运行结果

打包时可以加 `--verify`（别名 `--run`）自动运行验证并保存文字结果：

```bash
osa package --system raspi5-microkernel-qemu --verify
osa package --component hello-service --verify
osa package --all --verify
```

会在归档旁生成：

```text
<package>.result.json   # 状态、摘要、checks、生成时间
<package>.result.log    # 运行/测试/串口日志文字输出
```

`osa hub index` 会读取 sidecar 并把结果写入 `index.json` 的 `result` 字段；
页面卡片显示验证徽标，详情弹窗展示状态、摘要、检查项和日志内容。
没有 host tests 的组件记录为 `skipped`；`metal` system 只记录构建/手工验证结果。
目前预览图支持手动提供，也支持在打包时自动生成：

```bash
osa package --system raspi5-qemu --verify            # 无 preview 时自动生成
osa package --system raspi5-qemu --verify --screenshot  # 强制重新生成并覆盖
```

`--verify` 会把 QEMU serial/image 验证日志或 host sim 验证摘要渲染成
`profiles/<profile>/preview.png`；`--screenshot` 隐含 `--verify`。渲染依赖
Pillow（不可用时跳过截图，只保留文字结果）。`--screenshot` 仅支持 system 包。

也可以不打包、直接运行并生成/覆盖 profile 预览图：

```bash
osa run --system raspi5-qemu --screenshot
osa run --system learning-os-host --screenshot
osa run --all --screenshot
```

`osa run --system ... --screenshot` 要求 verify 开启，不能和 `--no-verify` /
`--interactive` 同用；图片写入 profile 目录的 `preview.png`（或
`metadata.preview` 指定的本地相对路径），之后打包与 `osa hub index` 会带入
hub 目录页。截图预览支持点击放大，大图弹窗里也可以复制分享链接/图片地址。

### 预留二进制产物（暂不显示）
`index.json` 的每个包条目预留了 `binaries: []` 字段和 `hub/binaries/` 目录
约定，用于后续 system/component 编译产物打包下载；当前打包只包含源码和
preview/result 元数据，页面也暂不显示二进制下载入口。

推送到 GitHub 后，`.github/workflows/pages.yml` 会把静态页面和所有
`.tar.gz` / `.zip` / `.sha256` 包一起部署到 GitHub Pages。首次使用需要在
GitHub 仓库 Settings → Pages 中将 Source 设置为 **GitHub Actions**；
也可以改为 Deploy from a branch（`main` / root），因为站点文件就在根目录。

本地预览：

```bash
cd hub
python -m http.server 8080
# 打开 http://localhost:8080/
```
