# 更新记录
## 1.0.2——浏览器提示条修复

### 修复项目

- 修复浏览器每次启动后机器人无法回到私信页、一直停在精选页的问题：启动参数带 `--no-sandbox` 时 Chrome 会在页面顶部弹出"不支持的命令行标记"提示条，把页面内容整体下压约 40 像素，机器人按固定坐标点击"消息"按钮就会落空。现已在启动参数中加入 `--test-type`，提示条不再出现。**已部署用户**：在远程主机上执行
  `sed -i "s|--no-sandbox|--no-sandbox --test-type|" /etc/systemd/system/douyin-chrome.service && systemctl daemon-reload && systemctl restart douyin-chrome`
  即可完成同样的修复，无需重新部署。

## 1.0.1——安装脚本补依赖

### 修复项目

- 修复全新部署的远程主机无法自动打开私信面板的问题：安装脚本的依赖清单遗漏了 xdotool（模拟点击所必需），导致部署完成后抖音私信面板打不开。已部署 v1.0.0 的用户无需重新部署，在远程主机上执行 `apt install -y xdotool`（CentOS/RHEL 系执行 `dnf install -y xdotool`）即可修复。

## v1.0.0——正式版

远程浏览器环境一键部署包首发：远程主机端 install.sh（依赖/密钥/参数化隧道/交互式填写）+ 云服务器端 cloud-setup.sh（自动填写插件远程配置并重启生效）+ systemd 服务五件套。部署步骤见仓库 README。
