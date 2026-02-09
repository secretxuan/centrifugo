# 推送到自己的GitHub仓库指南

## 步骤1：创建GitHub仓库

1. 访问 https://github.com/new
2. 创建名为 `centrifugo` 的仓库
3. 设置为Public或Private（根据需求）
4. **不要**初始化README、.gitignore或license
5. 点击"Create repository"

## 步骤2：推送代码

创建仓库后，在centrifugo目录执行以下命令：

```bash
cd /Users/even/Desktop/workspace/centrifugo

# 修改remote为你的仓库
git remote set-url origin https://github.com/secretxuan/centrifugo.git

# 或如果上面的命令不起作用，先删除再添加
git remote remove origin
git remote add origin https://github.com/secretxuan/centrifugo.git

# 推送到新仓库
git push -u origin main
```

## 如果需要输入凭据

如果需要身份验证，使用以下方式之一：

```bash
# 使用SSH（推荐，需先配置SSH密钥）
git remote set-url origin git@github.com:secretxuan/centrifugo.git

# 或使用Personal Access Token
# 在GitHub设置中生成Token，然后：
git push https://YOUR_TOKEN@github.com/secretxuan/centrifugo.git
```

## 推送完成后

你的仓库将包含：
- 完整的Centrifugo源码
- 中文学习指南 `STUDY_GUIDE_CN.md`
- 原有的文档和配置
