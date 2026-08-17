# macOS
brew install git-crypt
# Linux (Ubuntu/Debian)
sudo apt install git-crypt


# 1. 初始化 Git 仓库
git init

# 2. 初始化 git-crypt 加密环境
git-crypt init

# 3. 导出对称密钥并备份到安全位置（极其重要，后续克隆解密必须用到）
git-crypt export-key ~/.harpocrates.key

密钥已经成功生成并备份。接下来只需要配置加密规则、提交测试并推送到 GitHub 即可。

完整的配置与验证流程如下：

---

### 1. 配置加密规则（`.gitattributes`）

在当前仓库根目录下创建 `.gitattributes` 文件，指定哪些文件需要加密。

**方案 A：加密仓库内所有文件（推荐你的全盘加密需求）**

```bash
cat << 'EOF' > .gitattributes
* filter=git-crypt diff=git-crypt
.gitattributes !filter !diff
EOF

```

**方案 B：仅加密特定目录或文件类型（例如 secret 目录或所有 .txt/.c 文件）**

```bash
cat << 'EOF' > .gitattributes
secret/** filter=git-crypt diff=git-crypt
*.c filter=git-crypt diff=git-crypt
*.h filter=git-crypt diff=git-crypt
.gitattributes !filter !diff
EOF

```

---

### 2. 创建文件并检查加密状态

```bash
# 1. 暂存 .gitattributes
git add .gitattributes

# 2. 创建一个测试明文文件
echo "Hello, this is my top secret message!" > secret.txt

# 3. 暂存该文件
git add secret.txt

# 4. 检查文件是否已被识别为加密状态
git-crypt status

```

> **输出验证**：如果配置正确，`git-crypt status` 会显示 `encrypted: secret.txt`。

---

### 3. 提交并推送到 GitHub

```bash
# 提交
git commit -m "feat: initial encrypted repo"

# 关联你的 GitHub 远程仓库并推送
git remote add origin git@github.com:<username>/Harpocrates.git
git branch -M main
git push -u origin main

```

> 打开 GitHub 网页端查看 `secret.txt`，会发现内容显示为无法预览的二进制乱码。

---

### 4. 换机器/新目录克隆与解密

在任何其他终端或机器上拉取时：

```bash
# 1. 克隆仓库（此时拉下来的是乱码密文）
git clone git@github.com:<username>/Harpocrates.git
cd Harpocrates

# 2. 用之前备份的 key 一键解密
git-crypt unlock ~/.harpocrates.key

# 3. 验证查看明文
cat secret.txt

```
