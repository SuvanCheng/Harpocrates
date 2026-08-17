# Git-crypt 实现 Git 仓库文件加密

本文档介绍如何使用 `git-crypt` 对 Git 仓库中的文件进行透明加密，确保推送到远程仓库（如 GitHub）的文件均为密文，而本地工作目录保持明文可读。

---

## 1. 安装 git-crypt

**macOS**
```bash
brew install git-crypt
```

**Linux (Ubuntu/Debian)**
```bash
sudo apt install git-crypt
```

---

## 2. 初始化 Git 仓库与加密环境

```bash
# 创建或进入现有 Git 仓库
git init

# 初始化 git-crypt（生成加密所需的元数据）
git-crypt init
```

---

## 3. 导出并安全备份对称密钥

> **⚠️ 极其重要**：此密钥用于解密仓库文件，一旦丢失将无法恢复任何加密内容。请务必将其备份到安全位置（如密码管理器、离线存储等）。

```bash
git-crypt export-key ~/.harpocrates.key
```

密钥已导出至 `~/.harpocrates.key`，请立即备份。

---

## 4. 配置加密规则（`.gitattributes`）

在仓库根目录创建 `.gitattributes` 文件，明确指定哪些文件需要加密。

### 方案 A：加密仓库内所有文件（推荐全库加密）

```bash
cat << 'EOF' > .gitattributes
# 加密所有文件
* filter=git-crypt diff=git-crypt

# 排除规则（放在最后，确保优先级更高）
.gitattributes !filter !diff
README.md !filter !diff
EOF
```

> 此规则加密所有文件，但排除 `.gitattributes` 本身（否则 Git 无法读取规则）。

### 方案 B：仅加密特定目录或文件类型

```bash
cat << 'EOF' > .gitattributes
secret/** filter=git-crypt diff=git-crypt
*.c filter=git-crypt diff=git-crypt
*.h filter=git-crypt diff=git-crypt
.gitattributes !filter !diff
EOF
```

> 根据实际需求选择方案。若需加密整个仓库，选用 **方案 A**。

---

## 5. 添加文件并验证加密状态

```bash
# 暂存 .gitattributes 文件
git add .gitattributes

# 创建测试明文文件
echo "Hello, this is my top secret message!" > secret.txt

# 暂存该文件
git add secret.txt

# 检查文件是否被识别为加密
git-crypt status
```

**预期输出**（若配置正确）：
```
encrypted: secret.txt
```

如果文件未被标记为加密，请检查 `.gitattributes` 规则是否正确匹配该文件。

---

## 6. 提交并推送到远程仓库

```bash
# 提交更改
git commit -m "feat: initial encrypted repo"

# 关联远程仓库（替换 <username> 为你的 GitHub 用户名）
git remote add origin git@github.com:<username>/Harpocrates.git
git branch -M main
git push -u origin main
```

推送完成后，登录 GitHub 网页端查看 `secret.txt`，其内容将显示为不可读的二进制乱码，证明加密生效。

---

## 7. 在其他机器或新目录中克隆与解密

在另一台机器或新克隆目录中操作：

```bash
# 克隆仓库（此时文件为密文）
git clone git@github.com:<username>/Harpocrates.git
cd Harpocrates

# 使用之前备份的密钥解密
git-crypt unlock ~/.harpocrates.key

# 验证：查看文件明文
cat secret.txt
```

解密后，所有符合加密规则的文件将在本地恢复为明文，而 Git 仓库中存储的始终为密文。

---

## 注意事项

- **密钥管理**：务必保管好导出的密钥文件（`~/.harpocrates.key`）。若密钥丢失，需使用原始密钥重新生成或从备份恢复，否则加密数据将永久不可读。
- **协作**：团队成员需各自获取密钥副本（通过安全渠道分发），方可解密仓库内容。
- **规则变更**：修改 `.gitattributes` 后，需要重新 `git add` 并提交，加密规则才会对新文件生效。
- **性能**：git-crypt 对大型二进制文件加密可能影响性能，建议仅加密敏感文本或配置文件。
- **兼容性**：确保所有成员使用相同版本的 git-crypt，避免潜在的兼容性问题。

---

## 快速命令汇总

```bash
# 初始化
git init
git-crypt init
git-crypt export-key ~/.harpocrates.key

# 配置规则（全库加密）
echo '* filter=git-crypt diff=git-crypt' > .gitattributes
echo '.gitattributes !filter !diff' >> .gitattributes

# 添加文件
git add .gitattributes
echo "secret" > secret.txt
git add secret.txt
git-crypt status

# 提交并推送
git commit -m "add encrypted files"
git remote add origin git@github.com:<username>/Harpocrates.git
git push -u origin main

# 克隆与解密
git clone git@github.com:<username>/Harpocrates.git
cd Harpocrates
git-crypt unlock ~/.harpocrates.key
```

---

通过以上步骤，你可以安全地将敏感代码或配置文件托管在公开或私有 Git 仓库中，同时确保内容加密保护。