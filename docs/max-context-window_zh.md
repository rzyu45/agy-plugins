# Antigravity CLI最大上下文窗口配置指南

尽管大窗口模型标称支持1,000,000或1,048,576个token的上下文容量，但`agy`实际依据`CheckpointConfig.MaxTokenLimit`触发自动对话压缩，而服务端模型目录为各模型下发的默认阈值约为500,000至512,000个token。从`agy v1.5.15`起并在`v1.5.20`上经核验，环境变量`AGY_CLI_AUTO_COMPACT_OVERRIDE`适用于全部符合条件的模型，涵盖`Gemini 4 Neon`、`Gemini 4 Carbon`、`Gemini 4 Hydrogen`、`Gemini 4 Argon`、双模型`Orchestrator`会话以及第三方Claude模型。该环境变量支持原始整数token数如`700000`、十进制`K`或`M`缩写如`800K`或`0.5M`，以及不超过模型上下文窗口上限的百分比写法如`80%`或`100%`。

## 推荐配置`AGY_CLI_AUTO_COMPACT_OVERRIDE=100%`

在Shell启动文件中持久化设置`AGY_CLI_AUTO_COMPACT_OVERRIDE="100%"`，即可让每个新启动的`agy`会话自动继承最高允许的自动压缩上限。

```bash
# 写入~/.zshenv，确保交互式、非交互式、登录、SSH与IDE终端中的zsh会话全部生效
cat <<'EOF' >> ~/.zshenv

# Antigravity CLI (agy v1.5.15+): maximize auto-compaction threshold across all eligible models
export AGY_CLI_AUTO_COMPACT_OVERRIDE="100%"
EOF

# 如使用bash，同步写入~/.bash_profile（Linux下可写入~/.bashrc）
cat <<'EOF' >> ~/.bash_profile

# Antigravity CLI (agy v1.5.15+): maximize auto-compaction threshold across all eligible models
export AGY_CLI_AUTO_COMPACT_OVERRIDE="100%"
EOF

# 单次启动时也可直接传入百分比、十进制缩写或原始token数
AGY_CLI_AUTO_COMPACT_OVERRIDE=100% agy
AGY_CLI_AUTO_COMPACT_OVERRIDE=800K agy
AGY_CLI_AUTO_COMPACT_OVERRIDE=700000 agy
```

经`v1.5.20`的ARM64二进制直接核验，将阈值设为`100%`严格优于固定写法`900K`或`1M`，原因有三点。

- **固定数值超出模型窗口时会静默失效。**在`store.AutoCompactOverride`与`parseOverrideTokens`中，`K`按十进制`1,000`换算，`M`按十进制`1,000,000`换算。当固定数值高于`effectiveMaxTokens`时，`AutoCompactOverride`不会自动截断，而是直接返回空字符串`""`，使`agy`静默回退到约`512K`的服务端默认值。因此固定填写`900K`或`1M`在切换到`200K`或`512K`模型时会静默失效，且在`1,048,576`个token的模型上写`1M`仍会浪费`48,576`个token。
- **百分比写法自动适配各模型与`Orchestrator`组合。**`store.AutoCompactOverride`通过`math/big.Rat`显式接受`0 < pct <= 100`范围内的百分比并按`floor(pct * effectiveMaxTokens / 100)`换算。对于双模型`Orchestrator`会话，`store.(*Store).effectiveMaxTokens`取`min(planner.MaxTokens, executor.MaxTokens)`，因此`100%`能够紧贴当前会话的最大有效窗口而不越界。
- **下游截断机制避免参数校验报错。**在`config.clampAndValidateConfig`中，`agy`会无条件先调用`utils.ClampCheckpointConfigForModelInfo`再调用`config.validateConfig`，将`CheckpointConfig.MaxTokenLimit`安全截断至`ModelInfo.MaxTokens - ModelInfo.MaxOutputTokens`，并在存在独立摘要模型时与`summaryModelInfo.MaxTokens - summaryModelInfo.MaxOutputTokens`取较小值。因此设置`100%`可达到各模型允许的最高轮前上限且不会触发任何校验错误。

## 在`tmux`中使用`agy`

长期运行的`tmux`服务进程会缓存首次启动时的环境变量，且默认`update-environment`列表不包含`AGY_CLI_AUTO_COMPACT_OVERRIDE`。如果窗格直接启动`agy`而未经过登录Shell，便不会加载`~/.zshenv`，从而丢失该覆写变量。

```bash
# 立即更新当前运行中的tmux服务环境，不影响已有会话
tmux set-environment -g AGY_CLI_AUTO_COMPACT_OVERRIDE "100%"

# 写入~/.tmux.conf，确保后续重启tmux服务时持续生效
cat <<'EOF' >> ~/.tmux.conf
set-option -ga update-environment "AGY_CLI_AUTO_COMPACT_OVERRIDE"
EOF
tmux source-file ~/.tmux.conf
```

更新完成后重启已有的`agy`窗格，新启动的进程即可继承该环境变量。

## 验证Shell环境与真实大于`512K`的会话行为

写入`~/.zshenv`与`~/.bash_profile`后，先用全新Shell验证环境变量是否正确导出，再在新启动的`agy`会话中确认生效阈值。

```bash
zsh -lc 'echo "$AGY_CLI_AUTO_COMPACT_OVERRIDE"'
bash -lc 'echo "$AGY_CLI_AUTO_COMPACT_OVERRIDE"'
```

两条命令均应输出`100%`。随后在新打开的交互式`agy`会话中运行`/context`与`/model`查看解析后的token阈值。

- **`/context`容量标题栏。**在容量栏下方显示自动压缩阈值行，格式为`Auto-compact at <N> tokens (overridden by AGY_CLI_AUTO_COMPACT_OVERRIDE=100%)`。
- **`/model`覆写提示。**显示`overridden by AGY_CLI_AUTO_COMPACT_OVERRIDE=100% (<resolved>)`。
- **状态栏插件兼容性。**[`token-weather`](../README.md#2-token-weather-three-line-mode-quotacolab--context-status-band)从`agy`传入的`statusLine` JSON遥测中动态读取`context_window.context_window_size`与`used_percentage`，无需修改插件代码。

如需确认上下文确实超过`512K`而非仅停留在界面展示层面，应核查磁盘上的会话记录。`/context`展示的是截断前的客户端目标值如`1.0M`而非截断后的`MaxTokens - MaxOutputTokens`上限，`token-weather`的分母则直接读取`context_window.context_window_size`，即使压缩回退到`512K`也会一直显示模型标称窗口。服务端真实返回的提示词用量记录在`~/.gemini/antigravity-cli/brain/<conversation_id>/.system_generated/logs/transcript.jsonl`中，每条`PLANNER_RESPONSE`记录`input_tokens + cache_read_tokens`，每次自动压缩写入一条`CHECKPOINT`记录，并实时反映在`token-weather`的`used_percentage`分子上。

```bash
T=$(ls -t ~/.gemini/antigravity-cli/brain/*/.system_generated/logs/transcript.jsonl | head -n 1)
jq -r 'select(.type=="PLANNER_RESPONSE" or .type=="CHECKPOINT") | "step=\(.step_index)\ttype=\(.type)\tmodel=\(.model // "-")\tprompt_total=\((.input_tokens // 0) + (.cache_read_tokens // 0))\t(in=\(.input_tokens // 0), cache=\(.cache_read_tokens // 0), out=\(.output_tokens // 0))"' "$T" | tail -n 20
rg -n '"type":"CHECKPOINT"' "$T" || echo "NO_COMPACTION"
```

当`prompt_total`升至`550,000`以上且未出现`CHECKPOINT`记录时，即证明自动压缩阈值已真实突破`512K`默认限制。

在`agy v1.5.20`上使用`Gemini 4 Neon (XHigh)`并设置`AGY_CLI_AUTO_COMPACT_OVERRIDE=100%`的实测结果如下，可证实上下文保留能力真实超过`512K`服务端默认限制。

| 验证项 | 实测输入token数 | 结果 |
| :--- | :--- | :--- |
| 交互式召回测试 | `774,487` | 未压缩，完整召回全部3个分散随机标记 |
| 批处理常规回复 | `797,673` | 未压缩，常规回复正常完成 |
| 批处理增量加载 | `824,315` | 摘要请求触发自动压缩 |
| 交互式增量加载 | `844,326` | 摘要请求触发自动压缩，下一轮常规回复降至`39,642` |

上表后两行中的`824,315`与`844,326`是触发压缩时摘要请求本身由服务端统计的输入token数，而非固定不变的通用触发阈值。单轮常规回复之所以能达到`797,673`个真实输入token而下一轮才触发压缩，是因为`DefaultSerializer.serialize`在每轮发送前通过`ByteApproximationTokenCounter`按`ceil(len(bytes) / 3)`估算`prefixTokens + deltaTokens`，高token密度输入会使单轮服务端真实用量略高于轮前截断上限，随后在下一轮触发压缩。

## 为什么仅配置`settings.json`中的`"contextWindow": "900K"`仍不够

对`agy v1.5.20`的ARM64二进制进行符号核验后，可以清楚看到`v1.5.15`以后环境变量覆写对全模型生效的原因，以及仅配`settings.json`仍在约`512K`处压缩的原因。

- **环境变量覆写优先于旧版模型白名单。**在`v1.5.10`中，`store.(*Store).ContextWindow`先检查单元素白名单`["Gemini 4 Argon"]`再读取`AGY_CLI_AUTO_COMPACT_OVERRIDE`，导致非Argon模型忽略该环境变量。自`v1.5.15`起并在`v1.5.20`中证实，`store.(*Store).AutoCompactWindow`优先调用`store.(*Store).effectiveMaxTokens`与`store.AutoCompactOverride`，其执行顺序位于旧版`["Gemini 4 Argon"]`白名单以及`v1.5.19`针对`gemini_api_key`会话的`512K`默认分支之前。
- **`settings.json`预设档位仍受未接通的`"context-window-options"`开关门控。**在`v1.5.20`中，`store.(*Store).ContextWindowChoice`在整个二进制中的调用点数量仍为`0`，因为生产后端尚未注入`"context-window-options"`特性开关。因此若不设置`AGY_CLI_AUTO_COMPACT_OVERRIDE`，仅在`settings.json`中写入`"contextWindow": "900K"`仍会回退至服务端默认值。

## 向前兼容的`settings.json`预设档位参考

在macOS或Linux的`~/.gemini/antigravity-cli/settings.json`以及Windows的`%USERPROFILE%\.gemini\antigravity-cli\settings.json`中保留`"contextWindow": "900K"`可通过配置校验，待后续版本接通`"context-window-options"`特性开关后即可直接生效。

```json
{
  "$schema": "https://antigravity.google/schemas/v1/settings.json",
  "contextWindow": "900K"
}
```

经核对`v1.5.20`中的`backend.ParsePresetContextWindow`、`backend.ContextWindow.MaxTokenLimit`、`backend.ContextWindow.QuotaMultiplier`与`model.renderQuotaNote`，客户端内置的三个合法预设字符串如下表所示。

| `"contextWindow"` | `MaxTokenLimit` | `/model`界面配额提示 |
| :--- | :--- | :--- |
| `"256K"` | `256,000` | 基准档位且无额外提示 |
| `"512K"` | `512,000` | `about 1.3x quota per turn` |
| `"900K"` | `900,000` | `about 1.8x quota per turn` |

- **合法预设枚举名。**必须填写`"900K"`而非`"1M"`，因为`ParsePresetContextWindow`仅接受`"256K"`、`"512K"`、`"900K"`三个枚举值，写成`"1M"`会静默回退到`"256K"`。
- **系统写保护边界。**请在`agy`之外的常规终端或编辑器中修改`~/.gemini/antigravity-cli/settings.json`，因为`agy`对该文件设有硬编码写保护边界，会拦截代理发起的`write_file`与`edit_file`调用。
- **命令行`--settings`参数限制。**不要把`"$schema"`传给`agy --settings '{...}'`命令行参数，因为该参数拒绝未知键，而将`"$schema"`保存在磁盘上的`settings.json`中可以正常加载。
- **配额倍率说明。**在`v1.5.20`中，`backend.ContextWindow.QuotaMultiplier`与`backend.(*ContextWindow).QuotaMultiplier`在整个二进制中的调用点均为`0`。因此设置`AGY_CLI_AUTO_COMPACT_OVERRIDE`不会触发预设表中的`1.3x`或`1.8x`倍率，实际配额仍由服务端按真实token消耗结算。

在常规终端执行以下命令，可在保留全部原有字段的前提下，以原子写入方式新建或更新`~/.gemini/antigravity-cli/settings.json`并校验JSON格式。

```bash
python3 -c '
import json, os, tempfile
p = os.path.expanduser("~/.gemini/antigravity-cli/settings.json")
os.makedirs(os.path.dirname(p), exist_ok=True)
d = json.load(open(p, "r", encoding="utf-8")) if os.path.exists(p) else {}
merged = {
    "$schema": "https://antigravity.google/schemas/v1/settings.json",
    **d,
    "contextWindow": "900K",
}
fd, tmp = tempfile.mkstemp(dir=os.path.dirname(p), suffix=".tmp")
with os.fdopen(fd, "w", encoding="utf-8") as f:
    json.dump(merged, f, ensure_ascii=False, indent=2)
    f.write("\n")
os.replace(tmp, p)
' && python3 -m json.tool ~/.gemini/antigravity-cli/settings.json
```

## 已知注意事项

- **暂未接入的启动入口。**`agy acp`对应上游议题`#1812`，Remote Control浏览器发起的轮次对应上游议题`#1991`，这两类入口目前会绕过终端覆写附加逻辑。交互式终端会话与无头`stream-json`调用均正常遵循`AGY_CLI_AUTO_COMPACT_OVERRIDE`。
- **截断上限、摘要大小上限与实测触发点。**`utils.ClampCheckpointConfigForModelInfo`与`hooks.NewContextSummaryHook`均将压缩上限截断至`ModelInfo.MaxTokens - ModelInfo.MaxOutputTokens`，并在适用时与`summaryModelInfo`取较小值。`DefaultSerializer.serialize`不会从对话上下文预算中扣除`MaxCheckpointTokens`即`0.15 * MaxTokenLimit`。该字段仅限制序列化检查点摘要的大小上限，例如在`983,040`静态上限下为`147,456`个token。尽管二进制内置静态回退表`defaultmodels.GeminiModelInfo`给出`1,048,576 - 65,536 = 983,040`个token，但见于[google-antigravity/antigravity-cli#2028](https://github.com/google-antigravity/antigravity-cli/issues/2028)的本地实测与上游议题`#1953`的Run B均显示`Gemini 4 Neon (XHigh)`由在线`loadCodeAssist`下发的轮前实际压缩上限落在`(775K, 797K]`区间，与在线`MaxOutputTokens = 262,144`对应的`1,048,576 - 262,144 = 786,432`个token吻合。上游议题`#1953`的Run A还在`v1.5.18`上记录到中途恢复会话或刷新模型目录后回退至约`512K`的现象。
- **`v1.5.19`及更高版本的Gemini API密钥会话。**在未设置`AGY_CLI_AUTO_COMPACT_OVERRIDE`时，`gemini_api_key`会话对`MaxTokens`大于`512,000`的模型默认采用`512K`自动压缩阈值。显式设置`AGY_CLI_AUTO_COMPACT_OVERRIDE`可覆盖该默认值，因为`AutoCompactWindow`会优先读取该环境变量。

## macOS ARM64本机二进制复核脚本

以下只读脚本从本机`agy`二进制的`gopcln`节动态解析Go符号，不依赖任何硬编码虚拟地址。在macOS ARM64环境的`agy v1.5.15`及更高版本上运行后，可直接核验四项事实，即`AutoCompactWindow`先于`ModelEffortDisplay`调用`effectiveMaxTokens`与`AutoCompactOverride`、`clampAndValidateConfig`先于`validateConfig`调用`ClampCheckpointConfigForModelInfo`、`ContextWindowChoice`的调用点列表为空，以及`QuotaMultiplier`的调用点列表为空。

```bash
/usr/bin/python3 -c '
import os, shutil, struct

agy_path = os.path.realpath(
    shutil.which("agy")
    or next(
        (p for p in (os.path.expanduser("~/.local/bin/agy"), "/Users/Shared/agy") if os.path.exists(p)),
        os.path.expanduser("~/.local/bin/agy"),
    )
)
with open(agy_path, "rb") as f:
    b = f.read()

ncmds = struct.unpack_from("<I", b, 16)[0]
off, secs = 32, {}
for _ in range(ncmds):
    cmd, cmdsize = struct.unpack_from("<II", b, off)
    if cmd == 0x19:
        seg = b[off+8:off+24].split(b"\x00")[0].decode()
        nsects = struct.unpack_from("<I", b, off+64)[0]
        for i in range(nsects):
            so = off + 72 + i * 80
            sec = b[so:so+16].split(b"\x00")[0].decode()
            va, sz = struct.unpack_from("<QQ", b, so+32)
            fo = struct.unpack_from("<I", b, so+48)[0]
            secs[(seg, sec)] = (va, sz, fo)
    off += cmdsize

t_va, t_sz, t_fo = secs[("__TEXT", "__text")]
_, _, p_fo = next(v for (_, sec), v in secs.items() if "gopcln" in sec)
nfunc, _, text_start, funcname_off, _, _, _, pcln_off = struct.unpack_from("<8Q", b, p_fo + 8)
base = text_start or t_va
ftab = p_fo + pcln_off

syms, by_addr = {}, {}
for i in range(nfunc):
    entry_off, func_off = struct.unpack_from("<II", b, ftab + i * 8)
    name_off = struct.unpack_from("<i", b, ftab + func_off + 4)[0]
    ns = p_fo + funcname_off + name_off
    name = b[ns:b.index(b"\x00", ns)].decode("utf-8", "replace")
    next_off = struct.unpack_from("<I", b, ftab + (i + 1) * 8)[0]
    start, end = base + entry_off, base + next_off
    syms[name] = (start, end)
    by_addr[start] = name

def bl_calls(start, end):
    calls = []
    for va in range(start, end, 4):
        insn = struct.unpack_from("<I", b, t_fo + (va - t_va))[0]
        if (insn >> 26) == 0b100101:
            imm = insn & 0x3ffffff
            if imm & 0x2000000:
                imm -= 1 << 26
            tgt = by_addr.get(va + imm * 4, "")
            if "jetski" in tgt:
                calls.append((hex(va), tgt.split("/")[-1]))
    return calls

acw = next((k for k in syms if k.endswith(".(*Store).AutoCompactWindow")), None) or next((k for k in syms if k.endswith(".(*Store).ContextWindow")), None)
cvc = next((k for k in syms if k.endswith(".clampAndValidateConfig")), None)
watch_syms = [
    k for k in syms
    if k.endswith(".(*Store).ContextWindowChoice")
    or k.endswith(".ContextWindow.QuotaMultiplier")
    or k.endswith(".(*ContextWindow).QuotaMultiplier")
]
callers_by_addr = {syms[k][0]: [] for k in watch_syms}
for p in range(t_fo, t_fo + t_sz, 4):
    insn = struct.unpack_from("<I", b, p)[0]
    if (insn >> 26) == 0b100101:
        imm = insn & 0x3ffffff
        if imm & 0x2000000:
            imm -= 1 << 26
        tgt = (t_va + p - t_fo) + imm * 4
        if tgt in callers_by_addr:
            callers_by_addr[tgt].append(hex(t_va + p - t_fo))

print("binary:", agy_path)
if acw:
    print(acw.split("/")[-1], hex(syms[acw][0]), "calls:", bl_calls(*syms[acw]))
if cvc:
    print(cvc.split("/")[-1], hex(syms[cvc][0]), "calls:", bl_calls(*syms[cvc]))
for k in sorted(watch_syms):
    addr = syms[k][0]
    print(k.split("/")[-1], hex(addr), "callers:", callers_by_addr[addr])
'
```
