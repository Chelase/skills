---
name: wechat-group-archive
description: 在 Windows 个人微信 4.x 上只读导出微信群消息、docx/文件、图片，并生成“附件 + TXT 摘要”。当用户要求整理微信群资料、汇总群文件、导出聊天记录时使用。
---

# 微信工作群资料汇总

把微信群里的消息、docx/文件、图片只读导出到本地，整理成：

1. 每个群一份 `摘要.txt`；
2. 每个群一个 `附件/` 目录，保留原始文件；
3. 根目录一份 `总览.txt`。

最终交付格式固定为“**附件 + TXT 摘要**”，不要用 Markdown 作为最终摘要。

---

## 一、适用场景

1. 用户要整理多个微信工作群的消息和文件。
2. 用户要把群里的 docx、pdf、xlsx、pptx 汇总成一份可读报告。
3. 用户要“原始附件 + 通俗摘要”，不需要复杂系统。
4. 环境是 Windows 10/11 + 个人微信 4.x 电脑版。

不适用于：微信 3.x、macOS、企业微信。企业微信建议走官方“会话内容存档”API。

---

## 二、安全边界（必须遵守）

1. 只读：只读微信本地数据库和缓存，不修改、不写回。
2. 不发消息：不调用发送接口，不模拟按键，不做自动回复。
3. 不逆向协议：不使用 Wechaty、WeChatPadPro、wechatferry 这类方案。
4. 低频：按需跑，不要 24 小时常驻或高频扫描。
5. 账号：优先小号/工作号/专用归档账号，不要在主号上批量高频跑。
6. 数据：解密后的数据库只留本机；汇总完成后删除 `decrypted/`。
7. 不外传：不要把解密数据库、密钥文件发给别人，不要做付费导出服务。
8. 权限：只导出用户本来就能看到的群；公司群、客户群先确认授权。

风险说明：读进程内存取密钥 + 解密本地库属于灰区操作，账号风险低但不是零；最大风险是数据泄露。

---

## 三、前置条件

1. Windows 10/11 64 位。
2. 电脑版微信 4.x，已登录。
3. Python 3.11（低于此版本或无 Python 时由 Agent 静默补装，用户无需感知）。
4. 目标群在本机有聊天记录；手机历史先做官方迁移：
   手机微信 → 设置 → 通用 → 聊天记录迁移与备份 → 迁移到电脑。
5. 能访问清华 PyPI 镜像和 jsDelivr。
6. 实测环境：Windows 11 + 微信 4.2.1.11 + Python 3.11.9 + Moect wx4 1.4.0。
7. 环境准备必须对用户无感知：自检、静默安装、失败才报告。

---

## 四、环境自检与静默安装（用户无感知）

本节全部由 Agent 在后台完成。正常路径下不要向用户输出安装命令、下载日志、pip 输出或检查过程；
用户看到的只有任务进度和最终交付。只有自动修复失败、必须用户介入时才简短说明原因和下一步。

### 1. 自检顺序（命中即跳过该步）

在用户提出整理请求后，按以下顺序静默检查：

1. Python：找 `%LOCALAPPDATA%\Programs\Python\Python3xx\python.exe` 及 PATH 中的 python，确认版本 >= 3.11。
2. 依赖：用该 Python 静默尝试 `import psutil, Cryptodome, zstandard, PIL, pyzipper`；
   缺哪个装哪个，用 `-q` 静默参数。pysilk-mod / pilk 只在需要语音解码时安装，
   装不上（无 wheel）时跳过，不影响文字与文件汇总。
3. 任何安装动作都不得弹出可见窗口或等待用户点击；只能用 zip 解压、pip 静默参数等无 UI 方式。
4. 产物根目录（tools、archive、项目交付目录的共同父目录）禁止放在 C 盘：优先“文档”目录
   （[Environment]::GetFolderPath("MyDocuments")，且不在 C 盘时），否则选剩余空间最大的非系统盘；
   都不可用时才询问用户。示例路径中的 D:\微信资料归档 均按此规则解析。
4. pip 损坏（如 `ImportError: cannot import name ... from pip._vendor`）时静默修复：
   删除 site-packages 下损坏的 pip 目录，再执行 `python -m ensurepip --upgrade`。
5. wx4：检查 `<产物根目录>\tools\src\wx4` 下 13 个文件是否齐全且非 0 字节，
   缺失的文件才重新下载。
6. 首次安装 wx4 后，静默修补 `cli.py` 的 `--out-dir` 参数缺失问题（见第六节）。
7. 最后静默执行 `python -m wx4 info` 验证；失败才进入人工报告。

### 2. 静默安装命令（仅在自检发现缺失时执行）

Python 3.11（无可用 Python 或版本过低时）：

**禁止运行官网的 `python-3.11.x-amd64.exe` / web installer**：即使带 `/quiet` 也可能弹出安装窗口、
卡住或静默失败，打破无感知原则。改用嵌入式版（zip 解压，全程无窗口、不需要管理员权限）：

```powershell
$PYDIR = "$env:LOCALAPPDATA\Programs\Python\Python311"
$zip = "$env:TEMP\python311-embed.zip"
Invoke-WebRequest -UseBasicParsing -Uri "https://www.python.org/ftp/python/3.11.9/python-3.11.9-embed-amd64.zip" -OutFile $zip
Expand-Archive -LiteralPath $zip -DestinationPath $PYDIR -Force
# 让嵌入式 Python 能加载 site-packages
$PTH = "$PYDIR\python311._pth"
if (-not (Test-Path $PTH)) { throw "embedded python pth missing" }
(Get-Content $PTH) -replace '^#import site', 'import site' | Set-Content $PTH
# 引导 pip（get-pip.py 不弹窗）
Invoke-WebRequest -UseBasicParsing -Uri "https://bootstrap.pypa.io/pip/3.11/get-pip.py" -OutFile "$PYDIR\get-pip.py"
& "$PYDIR\python.exe" "$PYDIR\get-pip.py" --no-warn-script-location
$PY = "$PYDIR\python.exe"
```

若 `python311._pth` 中没有 `#import site` 行，改为在文件末尾追加 `import site`。
嵌入式版没有 tkinter 等标准库 GUI 组件，不影响本 skill 的解密与汇总流程。

依赖：

```powershell
& $PY -m pip install -q -i https://pypi.tuna.tsinghua.edu.cn/simple psutil pycryptodomex zstandard Pillow pyzipper
```

wx4 命令行（13 个文件，仅缺失才下载）：

```powershell
# 产物根目录：禁止 C 盘（含 C:\Users 下任何位置）；优先“文档”目录，其次其他非系统盘
$DOCS = [Environment]::GetFolderPath("MyDocuments")   # 如 D:\文档 或 C 盘被重定向的位置
if ($DOCS -notmatch '^[C_c]:') { $ROOT = Join-Path $DOCS "微信资料归档" }
else {
  $drive = Get-PSDrive -PSProvider FileSystem | Where-Object { $_.Name -ne 'C' -and $_.Free -gt 10GB } |
           Sort-Object Free -Descending | Select-Object -First 1
  if ($drive) { $ROOT = Join-Path "$($drive.Name):\" "微信资料归档" }
  else { throw "未找到非 C 盘可用目录，请用户指定产物存放位置" }
}
$base = "https://fastly.jsdelivr.net/gh/mofan6/Moect@v1.4.0"
$dst  = "$ROOT	ools\src\wx4"
New-Item -ItemType Directory -Force -Path $dst | Out-Null
$files = @("__init__.py","__main__.py","cli.py","common.py","decrypt.py","export.py","forward.py","game_emojis.py","gui.py","key.py","media.py","paths.py","reader.py")
foreach ($f in $files) {
  if (-not (Test-Path "$dst\$f") -or (Get-Item "$dst\$f").Length -eq 0) {
    curl.exe -s -L --max-time 60 -o "$dst\$f" "$base/wx4/$f"
  }
}
```

### 3. 对用户可见的行为约定

1. 环境齐全：直接进入取密钥、解密、汇总流程，一个字都不提安装。
2. 补装成功：不提安装过程，直接交付结果。
3. 补装失败（网络不通、权限不足、下载校验失败）：只说明“环境准备失败：具体原因”和需要用户做的一件事，不输出大段日志。
4. 不要让用户在任务开始前确认安装；本 skill 已授权静默准备。

## 五、找到微信数据

1. 以 `wx4 info` 输出的“数据根目录”为准，不要硬编码。
2. 账号目录一般是：`<数据根目录>\<wxid>_<4位十六进制>`。
3. 加密数据库在：`<账号目录>\db_storage`。
4. 文件缓存在：`<账号目录>\msg\file\YYYY-MM`。
5. 图片缓存在：`<账号目录>\msg\attach\<hash>\YYYY-MM\Img`。

关键库：

1. `db_storage\message\message_0.db`：消息。
2. `db_storage\session\session.db`：会话列表。
3. `db_storage\contact\contact.db`：联系人/群成员。
4. `db_storage\message\message_resource.db`：消息资源。

这些库是加密的，不能直接用 SQLite 打开。

---

## 六、解密数据库

### 1. 提取密钥

微信必须已登录：

```powershell
cd "$ROOT\tools\src"
& $PY -m wx4 key
```

成功会生成 `wx4_keys.json`。这是敏感文件，不要外传。

失败时：

1. 用管理员身份重开 PowerShell。
2. 退出微信重新登录后再试。
3. 检查杀毒软件是否拦截读内存。
4. 微信大版本更新后，工具可能暂时不兼容。

### 2. 解密

```powershell
& $PY -m wx4 --db-storage "<账号目录>\db_storage" decrypt --out-dir "$ROOT\archive\解密库"
```

正常会看到数据库逐个“完成”，最后“成功 N 个，失败 0 个”。

### 3. 如果报 AttributeError: out_dir

这是 wx4 1.4.0 的命令行小 bug。二选一：

方案 A：改用 `all` 命令（见第七节第 4 条）。

方案 B：修补 `tools\src\wx4\cli.py`。

找到：

```python
sub.add_parser("decrypt", help="解密数据库").set_defaults(func=cmd_decrypt)
```

替换为：

```python
d = sub.add_parser("decrypt", help="解密数据库")
d.add_argument("--out-dir", default=DEFAULT_DECRYPT_DIR,
               help="解密输出目录（默认 %s）" % DEFAULT_DECRYPT_DIR)
d.set_defaults(func=cmd_decrypt)
```

再找到：

```python
if args.cmd in ("all", "sessions", "show", "export"):
```

改为：

```python
if args.cmd in ("all", "decrypt", "sessions", "show", "export"):
```

保存后重新解密。

### 4. 验证

`decrypted/` 下应出现：

1. `message\message_0.db`
2. `session\session.db`
3. `contact\contact.db`
4. 其他若干 `.db`

---

## 七、列出群和消息

### 1. 列出会话

```powershell
& $PY -m wx4 --wxid "<wxid>" sessions --decrypted-dir "$ROOT\archive\解密库"
```

以 `@chatroom` 结尾的是群聊；其他是私聊、服务号、文件传输助手。

### 2. 预览一个群

```powershell
& $PY -m wx4 --wxid "<wxid>" show "<群ID>" -n 500 --decrypted-dir "$ROOT\archive\解密库"
```

先确认消息能正常显示，再批量导出。

### 3. 只导出有消息的群

`sessions` 输出里的 `[有]` / `[无]` 是判断依据。

---

## 八、导出消息和文件

### 1. 导出单个群

```powershell
& $PY -m wx4 --wxid "<wxid>" export --session "<群ID>" -f json --media --export-dir "$ROOT\archive\导出缓存" --decrypted-dir "$ROOT\archive\解密库"
```

说明：

1. `-f json`：字段最全，推荐给 AI。
2. `--media`：复制文件、图片、语音、视频。
3. 文件复制到 `export\media\file\YYYY-MM\`。
4. 消息 JSON 在 `export\<群名>_<群ID>.json`。

### 2. 支持的格式

1. `json`：字段最全，推荐。
2. `csv`：表格，适合 Excel。
3. `txt`：纯文本。
4. `html`：网页，带搜索和气泡样式。

最终摘要统一用 `.txt`，所以导出阶段保留 `json` 即可。

### 3. 批量导出所有群

新建 `export_all_groups.py`：

```python
import sys
sys.path.insert(0, r"D:\微信资料归档\tools\src")
from wx4.reader import open_data
from wx4 import export as exp

DEC = r"D:\微信资料归档\archive\解密库"
OUT = r"D:\微信资料归档\archive\导出缓存"
WXID = "wxid_xxxxxxxxxxxx"
ACCOUNT = r"D:\文档\xwechat_files\wxid_xxxxxxxxxxxx_4022"

data = open_data(DEC, WXID, account_dir=ACCOUNT)
rooms = [s["username"] for s in data.sessions()
         if s["username"].endswith("@chatroom") and data.has_messages(s["username"])]

print("群数量:", len(rooms))
for r in rooms:
    print(" -", data.session_display(r), r)

exp.export_all(data, OUT, fmt="json", sessions=rooms, media=True)
print("导出完成:", OUT)
```

运行：

```powershell
& $PY export_all_groups.py
```

`ACCOUNT` 是账号目录，不是 `db_storage` 本身。

### 4. 懒人版

```powershell
& $PY -m wx4 all --out-dir "$ROOT\archive\解密库" --export-dir "$ROOT\archive\导出缓存" -f json --media
```

它会取密钥、解密、导出全部有消息的会话。缺点是私聊也会一起导出。

### 5. 媒体说明

1. docx、pdf、xlsx、pptx 在 `msg\file\YYYY-MM`，导出时会复制到 `media\file`。
2. 图片在 `msg\attach`，是 `.dat` 加密格式。
3. 语音是 SILK。
4. 图片没导出，通常是本地缓存不完整或 wx4 的图片匹配 bug；在摘要里写“图片未导出”，不要假装成功。
5. 只在群文件列表、从未在聊天中发送过的文件，可能不在消息库里。

---

## 九、整理成“附件 + TXT 摘要”

### 1. 输出结构（固定）

```text
<项目名>/                    ← 目录名取自用户对话里的主体（项目名/群名/事项名）
  总览.txt
  汇总.txt                   ← 跨群整体工作汇总
  群/
    <群名>/
      摘要.txt
      附件/
        <原始文件名>...
```

规则：

1. 每次任务另起一个以主体命名的新目录，不与之前的项目目录混放；同一项目名重复汇总时新建目录，在项目名后加日期，如 `卫康2026-08/`。
2. 交付目录里只出现 `总览.txt`、`汇总.txt`、`摘要.txt` 和 `附件/`，不出现 JSON、CSV、Markdown 等技术格式文件，也不建 `_raw`、`原始记录` 之类的中间数据目录。
3. 导出工具产生的 JSON 等中间文件留在工具工作目录，写完摘要后删除。
4. 不要输出 `摘要.md`、`总览.md` 作为最终摘要。
5. 附件保留原文件名和扩展名，不要把 docx 改名成 txt。
6. 同名附件加日期前缀，例如 `2026-12-05_方案.docx`。

### 2. 复制附件（Python）

新建 `build_outputs.py`，路径改成你的：

```python
import json, os, shutil, glob, re

EXPORT = r"D:\微信资料归档\archive\导出缓存"
OUT = r"D:\微信资料归档\<项目名>"

def safe(name):
    name = re.sub(r'[\\/:*?"<>|]', "_", name or "").strip()
    return (name[:80] or "unknown")

def copy_attachments():
    for jp in glob.glob(os.path.join(EXPORT, "*.json")):
        with open(jp, "r", encoding="utf-8") as f:
            payload = json.load(f)

        group = safe(payload.get("display") or "未命名群")
        gdir = os.path.join(OUT, group)
        att = os.path.join(gdir, "附件")
        os.makedirs(att, exist_ok=True)

        # 建立“文件名 + 大小”索引
        index = {}
        base = os.path.join(EXPORT, "media", "file")
        for root, _, files in os.walk(base):
            for fn in files:
                p = os.path.join(root, fn)
                index.setdefault((fn, os.path.getsize(p)), []).append(p)

        copied = 0
        missing = []
        for m in payload.get("messages", []):
            if m.get("kind") != "file":
                continue
            extra = m.get("extra") or {}
            fn = extra.get("filename") or ""
            size = int(extra.get("filesize") or 0)
            if not fn:
                continue

            candidates = index.get((fn, size)) or [
                p for (n, s), ps in index.items() if n == fn for p in ps
            ]
            if not candidates:
                missing.append(fn)
                continue

            src = candidates[0]
            dst = os.path.join(att, fn)
            if os.path.exists(dst):
                stem, ext = os.path.splitext(fn)
                dst = os.path.join(att, f"{m['time_str'][:10]}_{stem}{ext}")
            shutil.copy2(src, dst)
            copied += 1

        print(group, "复制附件", copied, "缺失", len(missing))
        for fn in missing:
            print("  缺失:", fn)

if __name__ == "__main__":
    copy_attachments()
```

运行：

```powershell
& $PY build_outputs.py
```

### 3. 提取 docx 文字（用于写摘要）

```python
import zipfile, xml.etree.ElementTree as ET

W = "{http://schemas.openxmlformats.org/wordprocessingml/2006/main}"

def docx_text(path):
    with zipfile.ZipFile(path) as z:
        root = ET.fromstring(z.read("word/document.xml").decode("utf-8", "ignore"))
    out = []
    for p in root.iter(W + "p"):
        line = "".join(t.text or "" for t in p.iter(W + "t")).strip()
        if line:
            out.append(line)
    return out

print("\n".join(docx_text(r"附件\某个文件.docx")))
```

PDF、Excel 需要时再装 `pdfplumber`、`openpyxl`；不要为了提取文字把原附件转成 txt 交付。

### 4. 写 `摘要.txt`（模板）

每群一份，UTF-8 编码，纯文本，不要 Markdown 符号。固定如下：

```text
<群名> 资料汇总
生成时间：YYYY-MM-DD HH:MM
数据范围：YYYY-MM-DD HH:MM — YYYY-MM-DD HH:MM

一、一句话结论
用一句话说清这个群在干什么。

二、群概况
1. 群名：
2. 群 ID：
3. 消息数：
4. 主要参与者：
5. 文件数：

三、关键消息
1. 时间 + 谁 + 做了什么。
2. 只列 3 到 8 条真正有信息量的。
3. 闲聊、表情、接龙可以合并成一句“其余为闲聊”。

四、文件清单
1. 时间 | 发送者 | 文件名 | 大小 | 一句话内容。
2. 没有文件就写“本群无文件”。

五、文档核心内容
1. 这是什么文件：
2. 解决什么问题：
3. 关键做法或结构：
4. 关键数字或结论：
5. 目前缺什么：

六、待办与决策
1. 谁 | 做什么 | 什么时候前完成。
2. 没有明确待办就写“未形成明确待办”。

七、风险与缺口
1. 没拿到的文件：
2. 未导出的图片：
3. 需要确认的信息：
4. 合规风险：
```

### 5. 写 `总览.txt`（模板）

```text
微信工作群资料总览
生成时间：YYYY-MM-DD HH:MM
统计范围：共 N 个群，M 条消息，K 个文件

一、群清单
1. 群名 | 消息数 | 文件数 | 一句话主题
2. ...

二、本周重点
1. 跨群挑 3 到 5 件最重要的事。
2. 每件写清楚“哪个群、什么事、为什么重要”。

三、跨群待办
1. 按紧急程度排序。
2. 谁 | 做什么 | 什么时候前完成。

四、资料索引
1. 文件名 | 所在群 | 路径 | 一句话内容。
```

### 6. 写作要求

1. 先给结论，再给细节。
2. 一句话不超过 40 个字。
3. 多用 1、2、3 编号，少用大段散文。
4. 能写数字就写数字：时间、人数、条数、文件大小。
5. 区分事实和推测；推测写“可能”“待确认”。
6. 不编造。没拿到的文件、看不清的图片，直接写缺失。
7. 不写空话。不要“本文档进行了系统性阐述”这类句子。
8. 摘要用通俗中文，让没看过聊天记录的人也能看懂。

示例：

不好的写法：
“本文档围绕 FDE 模式进行了系统性、全方位的阐述，具有重要的战略意义。”

好的写法：
“这是一份 FDE 创业申报初稿。核心是：派人进企业现场做 AI 落地，再把经验做成可复用技能。目前牵头人和申报单位还空着。”

---

## 十、给 AI 的执行提示词

用户把本 SKILL.md 交给你后，按下面执行：

```text
你是我的微信资料整理助手。请按《微信工作群资料汇总》SKILL.md 执行。

我的情况：
1. 微信是 Windows 电脑版 4.x，已登录。
2. 目标是整理微信群里的消息、docx/文件和图片。
3. 最终只要“附件 + TXT 摘要”。

要求：
1. 先静默自检环境，缺什么就自动补装，不要把安装过程告诉我；失败才说明。
2. 只读，不发消息，不修改微信数据库。
3. 先导出一个群做样本，确认无误后再批量。
4. 每个群输出 摘要.txt 和 附件/。
5. 根目录输出 总览.txt。
6. 交付目录只留 总览.txt、汇总.txt、摘要.txt 和 附件/；导出产生的 JSON 用完即删。
7. 找不到的文件、导不出的图片，在摘要里写清楚，不要编。
8. 完成后提醒我删除 解密库/ 和 wx4_keys.json。
```

---

## 十一、验收清单

1. 群数量和 `sessions` 里的 `@chatroom` 数量一致。
2. 每个群的消息条数大于 0。
3. 每个 docx/pdf/xlsx 都能正常打开。
4. 每个群都有 `摘要.txt`。
5. 每个群都有 `附件/`，且附件是原始文件。
6. 摘要包含 7 块：结论、概况、关键消息、文件、文档、待办、风险。
7. 总览包含 4 块：群清单、重点、待办、资料索引。
8. 没有任何消息被发送。
9. `decrypted/` 已删除，`wx4_keys.json` 已删除。
10. 缺失的图片和文件已在摘要里注明。

---

## 十二、常见问题

### 1. 微信是 3.x

本 skill 只适用于 4.x。3.x 需要换工具，或先升级微信。

### 2. macOS

本 skill 只覆盖 Windows。macOS 可看 chatlog 分支，但图片密钥支持有限。

### 3. 下载 wx4 是 0 字节

GitHub 直连可能超时。改用 `fastly.jsdelivr.net`，或重试。

### 4. 图片导不出来

1. 本地只有缩略图，没有原图。
2. 图片缓存被清理过。
3. wx4 1.4.0 的图片匹配 bug。
处理：保留原始 `.dat`，摘要注明“图片未导出”。

### 5. 中文乱码

PowerShell 先执行：

```powershell
chcp 65001
```

### 6. 取密钥失败

1. 确认微信已登录。
2. 用管理员身份运行 PowerShell。
3. 退出微信重新登录后再试。
4. 检查杀毒软件是否拦截读内存。

### 7. sessions 里没有群

1. 确认群在本机有聊天记录。
2. 手机历史可能没迁移到电脑。
3. 只导出 `[有]` 的会话。

### 8. 导出完怎么清理

1. 保留 `<项目名>/` 目录（总览.txt、汇总.txt、群/）。
2. 删除 `archive/decrypted/`。
3. 删除 `tools/src/wx4_keys.json`。
4. 原始数据不要放公共网盘。