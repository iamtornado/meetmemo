# AD 迁移：源域指定 OU → 测试域指定 OU

> 本文使用虚构的 `example.com` 子域、OU、主机及用户，占位符不是实际部署配置。仓库现有脚本沿用历史文件名，且部分源/目标 DN、域和账户默认值写在脚本中；跨环境使用前，须在自己的私有部署副本中核对并调整这些配置，显式指定可配置项，仅在授权隔离测试环境执行，先预检确认范围。本文不建议直接使用历史默认值。密码示例均为占位符，不可作为真实密码。

## 推荐：Python（Linux / macOS / Windows 均可）

无需 RSAT，在本机或 MeetMemo 服务器上执行：

```bash
cd /path/to/MeetMemo/scripts/ad

# 推荐：uv 独立虚拟环境（不污染系统 Python / backend 环境）
uv venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
uv pip install -r requirements-ad-sync.txt
# 或: uv pip install .

# 或不用 venv：pip install -r requirements-ad-sync.txt

export SOURCE_LDAP_HOST=dc01.source.example.com    # 源域控 FQDN
export SOURCE_NETBIOS=SOURCE
export SOURCE_LDAP_USER='SOURCE\syncuser'
export SOURCE_LDAP_PASSWORD='<source-password>'
export TARGET_LDAP_HOST=dc01.test.example.com      # 测试域控 FQDN
export TARGET_NETBIOS=TEST
export TARGET_LDAP_USER='TEST\syncadmin'
export TARGET_LDAP_PASSWORD='<target-password>'

# 预检
python sync_ai_tech_center.py --what-if

# 正式同步（设置测试用户密码需 LDAPS）
python sync_ai_tech_center.py \
  --sam-suffix _test \
  --default-password '<temporary-test-password>' \
  --set-password
```

| 参数 | 说明 |
|------|------|
| `--what-if` | 只读生产 + 预览测试，不写入 |
| `--source-host` / `--target-host` | 域控主机名（建议 FQDN，不要只用域名） |
| `--sam-suffix` | 测试账号后缀，如 `_test` |
| `--set-password` | 通过 LDAPS:636 设置初始密码 |
| `--skip-groups` | 不同步组 |
| `--save-json ./backup` | 导出 JSON 备份 |

凭据也可用环境变量（见脚本 `--help`）。请在本地安全提供实际凭据，不要将其提交到仓库。

**MeetMemo 后端容器里**已含 `ldap3`，也可在 `backend` 目录用现有 venv 直接跑脚本，不必再建环境；在**本机/跳板机**单独跑 AD 同步时，更建议 `scripts/ad` 下用 uv。

```bash
# 不 activate 时也可：
cd scripts/ad && uv run python sync_ai_tech_center.py --what-if
```

---


## PowerShell（需 Windows + RSAT）

## 一条脚本完成

```powershell
cd <MeetMemo>\scripts\ad
$syncScript = '<path-to-AD-sync-script.ps1>' # 使用本目录中实际的同步脚本路径

# 1) 预检（只读生产 + 预览测试域变更，不写入）
& $syncScript -SourceServer 'dc01.source.example.com' -TargetServer 'dc01.test.example.com' -SourceDomainNetbios 'SOURCE' -TargetDomainNetbios 'TEST' -WhatIf

# 2) 正式同步（依次提示输入生产域、测试域管理员密码）
& $syncScript `
  -SourceServer 'dc01.source.example.com' `
  -TargetServer 'dc01.test.example.com' `
  -SourceDomainNetbios 'SOURCE' `
  -TargetDomainNetbios 'TEST' `
  -DefaultPassword '<temporary-test-password>' `
  -SamAccountSuffix '_test' `
  -SaveCsv 'C:\ad-migration\backup'
```

无需分 Export / Import 两步；数据在内存中从生产域读到测试域。

## 路径

| | DN |
|--|-----|
| 源目录读取根（示例） | `OU=SourceTeam,OU=Departments,DC=source,DC=example,DC=com` |
| 测试目录挂载位置（示例） | `OU=TestUsers,OU=Lab,DC=test,DC=example,DC=com` |
| 测试结构（示例） | `Lab\TestUsers\SourceTeam\`（可包含适用的子 OU） |

## 参数

| 参数 | 默认 | 说明 |
|------|------|------|
| `-SourceServer` | `dc01.source.example.com`（示例，需显式指定） | 源域控 |
| `-TargetServer` | `dc01.test.example.com`（示例，需显式指定） | 测试域控 |
| `-SourceCredential` | 交互输入 | 生产域凭据 |
| `-TargetCredential` | 交互输入 | 测试域凭据 |
| `-SamAccountSuffix` | 空 | 如 `_test` 避免账号重名 |
| `-DefaultPassword` | `<temporary-test-password>`（示例，需显式指定） | 新用户初始密码 |
| `-SkipGroups` | - | 不同步组 |
| `-WhatIf` | - | 仅预览 |
| `-SaveCsv` | 空 | 可选备份 CSV 目录 |

## 批量：指定测试 OU 下用户（取消下次改密 + 密码永不过期）

对确认用于隔离测试的 `OU=TestUsers,OU=Lab,DC=test,DC=example,DC=com`（示例）及其子 OU 下的用户：

- `pwdLastSet = -1`（取消「下次登录必须改密」）
- `userAccountControl` 增加「密码永不过期」标志

需 **测试域管理员** + **LDAPS 636**：

```bash
cd scripts/ad
export TARGET_LDAP_HOST=dc01.test.example.com
export TARGET_LDAP_USER='TEST\syncadmin'
export TARGET_LDAP_PASSWORD='<target-password>'

# 预检
python batch_fix_central_research_users.py --base-dn 'OU=TestUsers,OU=Lab,DC=test,DC=example,DC=com' --what-if

# 正式执行（不改密码，只改标志）
python batch_fix_central_research_users.py --base-dn 'OU=TestUsers,OU=Lab,DC=test,DC=example,DC=com'

# 同时把密码重置为默认（可选）
python batch_fix_central_research_users.py --base-dn 'OU=TestUsers,OU=Lab,DC=test,DC=example,DC=com' --set-password --default-password '<temporary-test-password>'
```

| 参数 | 说明 |
|------|------|
| `--base-dn` | 搜索根 OU；请显式指定隔离测试 OU，不依赖旧脚本默认值 |
| `--what-if` | 只列出将修改的账号 |
| `--set-password` | 顺带重置为 `--default-password` |

单账号仍可用 `reset_test_user_password.py --base-dn '<test-base-dn>' --sam sample.user --new-password '<temporary-test-password>'`。

---

## MeetMemo 登录失败（默认密码正确仍报 Invalid credentials）

同步时若设置了「下次登录须改密」（Python 旧版 `pwdLastSet=0` 或 PS `-ChangePasswordAtLogon $true`），LDAP 绑定会返回 **773**，MeetMemo 无法完成改密流程。

**获授权的测试域管理员修复单个测试账号（示例 `sample.user`）：**

```powershell
Set-ADAccountPassword -Identity 'sample.user' -Reset -NewPassword (Read-Host 'New test password' -AsSecureString)
Set-ADUser -Identity 'sample.user' -ChangePasswordAtLogon $false
```

修复后使用 `sample.user` 或 `sample.user@test.example.com` 和新设置的密码登录 MeetMemo。

如已初始化本地管理员，也可使用自己的本地管理员账号和已配置密码（例如账号 `admin@example.com`，密码不在文档中展示）。

---

## 前置

- Windows + RSAT **ActiveDirectory** 模块
- 生产账号：对源 OU **读**
- 测试账号：对指定隔离测试 OU **建 OU/用户/组**

## MeetMemo LDAP（测试）

```env
LDAP_BASE_DN=OU=TestUsers,OU=Lab,DC=test,DC=example,DC=com
LDAP_DOMAIN=test.example.com
```

登录用 **sAMAccountName**（不是中文显示名）。
