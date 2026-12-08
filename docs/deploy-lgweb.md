# lgweb.top 发布流程

`lgweb.top` 由公网服务器上的 1Panel OpenResty 提供服务。OpenResty 读取宿主机目录 `/opt/1panel/www/sites/lgweb.top/index`。GitHub Actions 负责检查和构建，生产站点由下面的步骤更新。

## 1. 提交源码并构建

将本次改动提交并推送到 `origin/main` 后，在项目根目录打开 PowerShell，构建该提交对应的站点。

```powershell
pnpm install --frozen-lockfile
pnpm build
```

构建成功后，将 `dist` 的内容打包，并把压缩包上传到服务器。记下输出的版本号和 SHA-256，解包前会用到。

```powershell
$release = "$(git rev-parse --short HEAD)-$(Get-Date -Format yyyyMMddHHmmss)"
$archive = Join-Path $env:TEMP "lgweb-$release.tar.gz"
tar -czf $archive -C dist .
Write-Output "发布版本 $release"
Get-FileHash -Algorithm SHA256 $archive
scp $archive "root@p.lgweb.top:/root/lgweb-$release.tar.gz"
ssh root@p.lgweb.top
```

## 2. 校验发布包并切换

在服务器上执行以下命令，先填写上一步的版本号和 SHA-256。新文件先解压到与 `index` 同级的目录，校验通过后一次性交换两个目录。旧版目录会留在 `backup` 指向的位置，供回滚使用。已有的静态资源继续可用，构建产物缺少 `404.html` 时沿用服务器当前的 404 页面。

```bash
set -eu
release='填写上一步的版本号'
expected_sha='填写上一步的 SHA-256'
site=/opt/1panel/www/sites/lgweb.top
live="$site/index"
backup="$site/.index-$release"
archive="/root/lgweb-$release.tar.gz"

printf '%s  %s\n' "$(printf '%s' "$expected_sha" | tr '[:upper:]' '[:lower:]')" "$archive" | sha256sum -c -
mkdir -m 755 -- "$backup"
cp -a -- "$live/_astro" "$backup/"
tar -xzf "$archive" -C "$backup" --no-same-owner --no-same-permissions
if [ ! -f "$backup/404.html" ]; then
  cp -p -- "$live/404.html" "$backup/"
fi
test -s "$backup/index.html"
test -s "$backup/pagefind/pagefind.js"
grep -Fq '粤ICP备2026200532号-1' "$backup/index.html"
chown -R --reference="$live" -- "$backup"
find "$backup" -type d -exec chmod 755 {} +
find "$backup" -type f -exec chmod 644 {} +
mv --exchange --no-copy -T -- "$live" "$backup"
printf '旧版目录 %s\n' "$backup"
```

OpenResty 会从原站点路径读取新版文件。从公网打开首页、归档页和任意文章页，确认备案号位于页脚并链接到 `http://beian.miit.gov.cn/`。同时检查站内搜索和 404 页面。

## 3. 回滚

如有问题，通过 SSH 登录后使用刚才的发布版本号再次交换目录，恢复旧版。

```bash
release='填写要回滚的发布版本号'
site=/opt/1panel/www/sites/lgweb.top
mv --exchange --no-copy -T -- "$site/index" "$site/.index-$release"
```

回滚后从公网重新打开首页和文章页，确认页面恢复。
