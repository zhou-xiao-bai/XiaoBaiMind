---
tags:
  - Git
状态: 已完成
关联:
  - - Java
review: []
优先级: 中
---
> [!tip] 学习目标
> 熟悉Git的常见授权方式，熟悉授权逻辑，知晓身份配置

--- 
## Git 身份配置：作者签名

> [!IMPORTANT] 核心概念
> “作者签名”与“远程授权”是两个**完全独立**的概念。
> - **作者签名 (`user.name`, `user.email`)**: 用于标记**这段代码是谁写的**。它在 `git commit` 时记录在本地，是代码归属的永久印记。
> - **远程授权 (SSH/Token)**: 用于向远程服务器证明**操作者是你本人**。它在 `git push/pull` 时使用，是安全通信的凭证。

![配置](1-⭐️⭐️⭐️-Git核心命令.md#配置)

---

## 远程仓库授权

> [!INFO] 摘要
> 解决本地电脑与远程平台（GitLab/GitHub）通信的认证问题。主要方式为 **HTTPS** 和 **SSH**。

### 授权方式概览

| 特性 | HTTPS 认证 | SSH 认证 (推荐) |
| :--- | :--- | :--- |
| **认证物** | 个人访问令牌 (Token) | SSH 密钥对 (Key Pair) |
| **便利性** | 每次操作可能需输入Token（除非有凭证助手） | 一次配置，永久有效，无需再输密码 |
| **安全性** | 较高。Token可单独撤销，可设置权限 | 非常高。不直接暴露密码，防中间人攻击 |
| **配置复杂度**| 简单，只需生成并复制Token | 略复杂，需生成密钥并上传公钥 |
| **适用场景** | 快速、临时的操作，或在严格限制端口的环境 | **日常开发主力**，频繁与远程仓库交互 |

### HTTPS 认证：个人访问令牌 (PAT)

将 Token 作为密码来使用。

> [!WARNING] 注意
> 各大平台已不推荐或禁止直接使用账户密码，必须使用个人访问令牌（Personal Access Token, PAT）。

#### 操作流程

1.  **登录平台**并进入相应设置页面：
    *   **GitHub**: `Settings` -> `Developer settings` -> `Personal access tokens`.
    *   **GitLab**: `Preferences` -> `Access Tokens`.
2.  **生成令牌**: 命名、设置有效期、并按需勾选权限（Scopes）。
3.  **复制令牌**:令牌**只会显示一次**！请立即复制并妥善保管。
4.  **在终端或IDE中使用**: 当提示输入 `Password` 时，**粘贴令牌**。

### SSH 认证：密钥对 (推荐方案)

一劳永逸的解决方案。

> [!TIP] 核心概念
> - **私钥 (Private Key)**: 您的“钥匙”，存放在 `~/.ssh/id_rsa`，**绝对不能泄露**。
> - **公钥 (Public Key)**: 您的“锁”，存放在 `~/.ssh/id_rsa.pub`，可以安全地分发给服务器。

#### 操作流程

1.  **检查现有密钥**: `ls -al ~/.ssh`
2.  **生成新密钥对**:
    ```bash
    ssh-keygen -t ed25519 -C "your_email@example.com"
    ```
    > 提示：生成过程中**连续按三次 `回车`** 使用默认设置即可。
3.  **将公钥添加到远程平台**:
    *   **复制公钥内容**: `cat ~/.ssh/id_ed25519.pub`
    *   **登录平台并粘贴**: 进入 `Settings` -> `SSH Keys`，点击 `New SSH key` 并粘贴。
4.  **测试连接**:
    ```bash
    ssh -T git@github.com
    ssh -T git@gitlab.com
    ```
    *   **首次连接验证**: 提示主机真实性时，输入 `yes` 并回车。
    *   **成功提示**: 看到 `Hi [Username]...` 之类的欢迎信息即表示成功。

### 授权故障排查

> [!QUESTION] 常见问题：为什么我换了密码/Token，但系统不提示我输入新的？
> **答案**: 因为 Git 的**凭证助手 (Credential Helper)** 缓存了旧凭证。

#### 排查步骤 (macOS)

1.  **定位凭证位置**: 在 IDEA `Settings` -> `Passwords` 中查看，若为 `In native Keychain`，则由系统管理。
2.  **清除系统缓存**:
    *   打开“**钥匙串访问 (Keychain Access)**”应用。
    *   搜索远程服务器地址（如 `gitlab.com`）。
    *   右键点击相关条目并**删除**。
3.  **(终极方案) 重置 Git 凭证助手**:
    ```bash
    # 1. 移除旧配置
    git config --global --unset-all credential.helper
    
    # 2. 重新指定正确的助手 (macOS)
    git config --global credential.helper osxkeychain
    ```

