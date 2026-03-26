## 概述

此笔记用于记录一个功能强大的 Bash 脚本，该脚本旨在**自动化创建[Git团队协作](2-⭐️⭐️-团队协作流.md)合并请求（Merge Request）的整个流程**。它通过一系列的校验、配置读取和自动化 Git 操作，最终生成一个可以直接在浏览器中打开的合并请求链接，极大地提升了日常开发的效率和规范性。

## 核心功能

- **✨ 智能校验**: 在执行任何操作前，脚本会检查：
    - 源分支和目标分支是否相同。
    - 目标分支是否真实存在于远程仓库中。
- **⚙️ 高度可配置**: 通过`home`目录下的 `~/.git_mr_config` 文件进行配置，支持项目专属配置和全局默认配置。
- **🚀 自动化工作流**:
    - 自动检测未提交的更改。
    - 交互式地提示用户输入提交信息并完成 `add`, `commit`, `push`。
    - 若仅有未推送的提交，则直接进入下一步。
- **💻 跨平台兼容**: 无缝支持 macOS, Linux, 以及 Windows (通过 Git Bash 或 WSL)。
- **🎨 优化用户体验**:
    - 使用彩色日志区分信息、警告和错误。
    - 关键交互步骤（如确认提交）高亮并有文件计数，防止信息淹没。
    - 成功时输出简洁，失败时保留详细错误信息。

## 使用方法

### 第一步：安装脚本

1.  将下面的脚本源码保存为一个文件，例如 `generate-mr.sh`。
2.  将其放置在一个处于您系统 `PATH` 环境变量下的目录中，例如 `/usr/local/bin/` (macOS/Linux) 或您自定义的脚本目录。
3.  赋予它执行权限：`chmod +x /path/to/your/generate-mr.sh`

### 第二步：创建配置文件

在您的用户主目录下 (`~`) 创建一个名为 `.git_mr_config` 的文件，并填入您的项目配置。

**路径**: `~/.git_mr_config`

**示例内容**:
```ini
# Git Merge Request 助手配置文件

[DEFAULT]
# 为所有未特别指定的项目提供一个默认的目标分支
targetBranch = main

[erp-items-core] # 项目名
# 项目ID
projectId = 2900 
# 这个项目有自己的目标分支，会覆盖DEFAULT中的设置
targetBranch = gray3/240515

[erp-core]
projectId = 5487
targetBranch = gray3/240515

# 这个项目没有指定targetBranch，因此会使用DEFAULT中的'main'
[another-project]
projectId = 1234
```

### 第三步：执行脚本

在您的任何一个 Git 项目的根目录下，直接运行脚本命令即可。

**基础用法 (使用配置文件中的目标分支):**
```bash
generate-mr.sh
```

**高级用法 (临时覆盖目标分支):**
```bash
# 将本次合并请求的目标分支强制指定为 develop
generate-mr.sh develop
```

## 脚本源码

```sh
#!/bin/bash

# ======================================================================================
# Git 合并请求链接生成器 (v6.0 - 增强校验与日志版)
#
# 功能:
# 1. 在执行前对源分支和目标分支进行合法性校验。
# 2. 清晰地在初始日志中展示完整的合并路径。
# 3. 自动提交并推送当前分支的更改 (输出更简洁)。
# 4. 从配置文件 (~/.git_mr_config) 按优先级读取项目配置。
# 5. 生成并用浏览器打开一个预设好的合并请求页面。
# ======================================================================================

# --- 配置与颜色定义 ---
CONFIG_FILE=~/.git_mr_config
UTF8="✓"

# ANSI 颜色代码
C_RST='\033[0m'      # 重置
C_RED='\033[0;31m'   # 红色 - 用于错误
C_GREEN='\033[0;32m' # 绿色 - 用于成功
C_YELLOW='\033[0;33m' # 黄色 - 用于提示或警告
C_BLUE='\033[0;34m'  # 蓝色 - 用于信息

# --- 详细的帮助与用法说明 ---
usage() {
  echo -e "${C_BLUE}用法: $(basename "$0") [-h | --help] [目标分支]${C_RST}"
  echo
  echo "一个用于简化 Git 合并请求（Merge Request）创建流程的脚本。"
  echo
  echo "参数说明:"
  echo "  目标分支 (可选)   合并请求的目标分支名称。"
  echo "                     如果提供此参数，它将拥有最高优先级，并覆盖"
  echo "                     配置文件中定义的所有目标分支。"
  echo
  echo "  -h, --help         显示此详细帮助信息并退出。"
  echo
  echo "配置文件 (~/.git_mr_config):"
  echo "  脚本依赖于您主目录下的一个配置文件。"
  echo "  - 每个项目都需要一个类似 [项目名] 的区块。"
  echo "  - 每个项目区块中必须包含一个 'projectId'。"
  echo "  - 一个 [DEFAULT] 区块可以提供一个备用的 'targetBranch'。"
  echo
  echo "目标分支优先级:"
  echo "  目标分支按以下优先级顺序确定："
  echo "  1. 命令行参数 (例如: '$(basename "$0") feature-branch')"
  echo "  2. 配置文件中项目专属区块定义的 'targetBranch' (例如 [erp-core])"
  echo "  3. 配置文件中 [DEFAULT] 区块定义的 'targetBranch'"
  echo
  exit 0
}

# --- 脚本参数解析 ---
if [[ "$1" == "-h" || "$1" == "--help" ]]; then
  usage
fi
TARGET_BRANCH_OVERRIDE=$1

# --- 辅助函数 ---
get_config() {
  # 使用awk从ini格式的配置文件中读取值
  awk -F '=' -v section="[$1]" -v key="$2" '
    $0 == section { in_section=1; next }
    $0 ~ /^\[.*\]/ { in_section=0 }
    in_section && $1 ~ key { gsub(/^[ \t]+|[ \t]+$/, "", $2); print $2; exit }
  ' "$CONFIG_FILE"
}

# --- 主逻辑开始 ---

# 1. 环境与配置检查
if ! git rev-parse --is-inside-work-tree > /dev/null 2>&1; then
  echo -e "${C_RED}错误：当前目录不是一个Git仓库。${C_RST}" >&2
  exit 1
fi
if [ ! -f "$CONFIG_FILE" ]; then
  echo -e "${C_RED}错误：在 '${CONFIG_FILE}' 未找到配置文件。${C_RST}" >&2
  echo "请运行 '$(basename "$0") -h' 查看配置说明。" >&2
  exit 1
fi

# 2. 获取仓库与本地分支信息
remote_name="origin"
if ! git remote | grep -q "^${remote_name}$"; then
    remote_name=$(git remote | head -n 1)
    if [ -z "$remote_name" ]; then echo -e "${C_RED}错误：未配置任何远程仓库。${C_RST}" >&2; exit 1; fi
    echo -e "${C_YELLOW}警告：正在使用远程仓库 '${remote_name}' (未找到 'origin')。${C_RST}"
fi
remote_url=$(git config --get remote.${remote_name}.url)
if [ -z "$remote_url" ]; then echo -e "${C_RED}错误：无法获取远程仓库 '${remote_name}' 的URL。${C_RST}" >&2; exit 1; fi
project_name=$(echo "$remote_url" | sed -E 's|.*/([^/]+)\.git$|\1|' | sed -E 's|.*:erp/([^/]+)\.git$|\1|')
if [ -z "$project_name" ]; then echo -e "${C_RED}错误：无法从URL中解析项目名称: $remote_url${C_RST}" >&2; exit 1; fi
source_branch=$(git rev-parse --abbrev-ref HEAD)
if [ -z "$source_branch" ]; then echo -e "${C_RED}错误：无法确定当前分支名称。${C_RST}" >&2; exit 1; fi

# 3. 按优先级读取配置，确定目标分支
source_project_id=$(get_config "$project_name" "projectId")
if [ -z "$source_project_id" ]; then
  echo -e "${C_RED}错误：项目 '${project_name}' 的 'projectId' 未在 ${CONFIG_FILE} 中定义。${C_RST}" >&2
  exit 1
fi
target_project_id=$source_project_id
target_branch=$(get_config "DEFAULT" "targetBranch")
project_specific_branch=$(get_config "$project_name" "targetBranch")
if [ -n "$project_specific_branch" ]; then target_branch=$project_specific_branch; fi
if [ -n "$TARGET_BRANCH_OVERRIDE" ]; then
  target_branch=$TARGET_BRANCH_OVERRIDE
fi
if [ -z "$target_branch" ]; then
  echo -e "${C_RED}错误：无法确定目标分支。${C_RST}" >&2
  echo "      请在 '${CONFIG_FILE}' 中定义或通过命令行参数传入。" >&2
  exit 1
fi

# 4. 分支合法性校验
echo -e "${C_BLUE}正在同步远程仓库信息并校验分支...${C_RST}"
git fetch ${remote_name} > /dev/null 2>&1

# 校验1：源分支和目标分支不能相同
if [ "$source_branch" == "$target_branch" ]; then
  echo -e "${C_RED}错误：源分支和目标分支不能相同 ('${source_branch}')。无法创建合并请求。${C_RST}" >&2
  exit 1
fi

# 校验2：目标分支必须在远程仓库存在
if ! git ls-remote --exit-code --heads ${remote_name} ${target_branch} > /dev/null 2>&1; then
  echo -e "${C_RED}错误：目标分支 '${target_branch}' 在远程仓库 '${remote_name}' 上不存在。${C_RST}" >&2
  echo -e "${C_YELLOW}提示：请检查分支名称是否正确，或该分支是否已被推送至远程。${C_RST}" >&2
  exit 1
fi
echo -e "${C_GREEN}分支校验通过。${C_RST}"

# 5. 打印最终执行信息
echo -e "${C_BLUE}--------------------------------------------------${C_RST}"
echo -e "${C_BLUE}准备创建合并请求，路径如下：${C_RST}"
echo -e "  - ${C_YELLOW}项目${C_RST}      : ${project_name}"
echo -e "  - ${C_YELLOW}源分支${C_RST}    : ${source_branch}"
echo -e "  - ${C_YELLOW}目标分支${C_RST}  : ${target_branch}"
echo -e "${C_BLUE}--------------------------------------------------${C_RST}"

# 6. 检查代码状态、提交并推送
if git rev-parse --verify --quiet @{u} > /dev/null 2>&1 && [ -n "$(git log @{u}..HEAD --oneline)" ]; then
    echo -e "${C_BLUE}信息：检测到未推送的提交，直接生成合并请求链接。${C_RST}"
else
    if ! git diff-index --quiet HEAD --; then
        echo -e "${C_BLUE}--------------------------------------------------${C_RST}"
        echo -e "${C_YELLOW}检测到未提交的更改：${C_RST}"
        git status -s
        file_count=$(git status -s | wc -l | xargs)
        echo -e "${C_YELLOW}总计: ${file_count} 个文件有改动。${C_RST}"
        echo -e "${C_BLUE}--------------------------------------------------${C_RST}"

        read -p "$(echo -e "${C_YELLOW}是否要暂存并提交以上所有更改？ (y/N) ${C_RST}")" confirm
        if [[ "$confirm" != "y" && "$confirm" != "Y" ]]; then echo -e "${C_BLUE}操作已中止。${C_RST}"; exit 0; fi

        git add .
        read -p "$(echo -e "${C_YELLOW}请输入提交信息 (Commit Message): ${C_RST}")" commit_message
        if [ -z "$commit_message" ]; then echo -e "${C_RED}错误：提交信息不能为空。${C_RST}"; exit 1; fi

        git commit -m "$commit_message" > /dev/null

        echo -e "${C_BLUE}正在推送更改...${C_RST}"
        if ! git push --set-upstream ${remote_name} "$source_branch" > /dev/null 2>&1; then
            echo -e "${C_RED}错误：推送失败！请检查网络或权限，并尝试手动推送解决。${C_RST}" >&2
            exit 1
        fi
        echo -e "${C_GREEN}更改已成功提交并推送。${C_RST}"
    else
        echo -e "${C_GREEN}信息：工作区干净，没有需要提交或推送的新更改。${C_RST}"
        exit 0
    fi
fi

# 7. 构建并打开URL
final_url="https://git2.superboss.cc/erp/${project_name}/merge_requests/new?utf8=${UTF8}&merge_request[source_project_id]=${source_project_id}&merge_request[source_branch]=${source_branch}&merge_request[target_project_id]=${target_project_id}&merge_request[target_branch]=${target_branch}"

echo
echo -e "${C_GREEN}==================================================${C_RST}"
echo -e "${C_GREEN}      合并请求已准备好创建${C_RST}"
echo -e "${C_BLUE}--------------------------------------------------${C_RST}"
echo -e "  源分支        : ${C_BLUE}${source_branch}${C_RST}"
echo -e "  目标分支      : ${C_BLUE}${target_branch}${C_RST}"
echo -e "  合并请求链接  : ${final_url}"
echo -e "${C_GREEN}==================================================${C_RST}"
echo

# 跨平台打开链接
case "$(uname -s)" in
   Darwin) open "$final_url";;
   Linux) xdg-open "$final_url";;
   CYGWIN*|MINGW*|MSYS*) start "" "$final_url";;
   *) echo -e "${C_YELLOW}不支持的操作系统。请手动复制并打开上面的链接。${C_RST}";;
esac

echo -e "${C_GREEN}脚本执行完毕。${C_RST}"
```