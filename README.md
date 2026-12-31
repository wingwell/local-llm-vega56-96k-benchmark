
ollama qwen4:35b-a3b, qwen3:30b-a3b

context 32K 48K
keep alive model

試緊backup m.2 disk data 後用m.2 行qwen4

「幫192.168.1.142 -l wing Vega 56 嘅 power1_cap 路徑，最大功耗限制設為 160W（160000000 微瓦）。
要求：



| 遠端 SSH 入 wingpc | ✅ |
| 硬件 / Qwen3 實測（~18–20 tok/s）| ✅ |
| Qwen4-35B-A3B（9.5 tok/s，36GB）| ✅ 已裝 |
| **Qwen4-35B-A3B IQ4_XS**（split 導入，~13–17 tok/s，32GB）| ✅ **新預設（2026-12-16）** |
| context 上限（**2026-12-31 起 128K**：Ollama 升 0.40.26 ＋ `OLLAMA_CONTEXT_LENGTH=131072`；實測 prompt 114912 完整入）| ✅ 實測 |
| Strata 試裝 → Vega56(gfx900) 唔支援 → 已刪 | ✅ |
| **開機自動預載 qwen4**（UNTIL=Forever）| ✅ |
| Ollama listen `0.0.0.0:11434`（其他機連得）| ✅ |
| File Browser（`8080`，帳密見 `credential.md`）| ✅ 留住 | http://192.168.1.142:8080/

---

## 🗄️ M.2 磁碟 → **已轉 ext4 專俾 Ollama 用（2026-12-16）**

- **現時**：`nvme0n1p1` — **SAMSUNG MZVPW256HEGL-00000（238.5G）**，**ext4**，label `ollama-models`，
  UUID **`29761806-5ec3-4c4d-a83d-b4b7cc391d9f`**，掛 `/mnt/m2data`
  - fstab：`UUID=29761806-… /mnt/m2data ext4 defaults,noatime,nofail 0 2`（舊 fstab 備份 `/etc/fstab.bak-20261216-*`）
  - 空間（2026-12-16 晚）：**120G used / 112G free**（models ~84G ＋ swapfile 8G ＋ 雜項）
- ✅ **models 搬咗去 M.2**：`/mnt/m2data/ollama-models`（52G、19 files、**VERIFY-OK** 同 sda 舊 path
  `/usr/share/ollama/.ollama/models` 逐 byte 對上 `55537752310`；已 `chown -R ollama:ollama`）
  - ✅ 舊 path `/usr/share/ollama/.ollama/models` **已於 2026-12-16 刪除**（sda 腾出 ~52G；刪前已確認同 M.2 新庫逐 byte 對上）
- ✅ **M.2 swap**：`/mnt/m2data/swapfile` 8G，**pri=100**（> `/swap.img` 嘅 -2），fstab 有
- **歷史（2026-12-16 之前）**：NTFS（ntfs-3g FUSE）掛 `/mnt/m2data`，23G used、134,490 files
  - 🔴 **NTFS 唔可以俾 Ollama 用**：掛載 uid=wing → `ollama` user 寫唔入（`chown` 無效，NTFS 唔識 POSIX uid）
  - top-level 舊內容：`Projectx`(471M)、`Endora GPhoto`(14G)、`ubuntu-24.04/25.10 iso`(3.1G+2.2G)、
    `Web`(571M)、`HK_foot_ball`(433M)、`Endorservices*`、`my-project*`、`Outlook`、`phpSpreadsheet`…
    → **已全部備份去 NAS**（見下節，tar 已重新驗收 exit=0 / 97,151 entry）→ 之後 format ext4
- ⚠️ **File Browser 睇唔到 M.2** —— File Browser 個 `root` 同 user scope 都係 `/home/wing`，
  `/mnt/m2data` 喺 scope 外。要睇要改 config（`/home/wing/.filebrowser.db`）或者喺 `/home/wing` 開 symlink。

## ⚙️ Ollama 設定（2026-12-16 定案）

`/etc/systemd/system/ollama.service.d/override.conf`：

```
[Service]
Environment="OLLAMA_HOST=0.0.0.0"
Environment="OLLAMA_KEEP_ALIVE=-1"
Environment="OLLAMA_NUM_PARALLEL=1"
Environment="OLLAMA_CONTEXT_LENGTH=131072"     ← **2026-12-31：65536 → 131072（128K，用家：「升 Ollama 版 128K」）**。必須 Ollama ≥ 0.40.26（0.40.22 有 65538 prompt 硬截）。實測 prompt 114912 完整入、VRAM 4.78G。🔴 ClineMobile `MODEL_CONTEXT_WINDOWS` 張表要同步（教訓 44）
Environment="OLLAMA_MODELS=/mnt/m2data/ollama-models"   ← 2026-12-16 新加（M.2）
```
- 🔴 **唔設 `OLLAMA_KV_CACHE_TYPE`**：實測 **f16 預設比 q8_0 更快**（ctx 49152 warm：18.4–19.1 vs 17.2–17.5 tok/s）
  **而且 VRAM 用少啲**（5.29G vs 5.90G）→ 唔用 KV 量化
- `ollama-warm.service`（開機預載）**2026-12-16 晚改咗預載 `qwen4:35b-a3b-iq4xs`**（舊檔备份 = `ollama-warm.service.bak-20261216`）；冇指定 ctx → 跟 `OLLAMA_CONTEXT_LENGTH`
- 跑 user = `ollama`（uid 999、groups video/render）；**`ollama` 0.40.26（2026-12-31 升，之前 0.40.22）**
- GPU = **Vega 56 (gfx900) → ROCm 唔支援 → 用 Vulkan (RADV VEGA10)**、8GB VRAM
  - `reset_method = bus`；power1_cap = **160000000（160W）**（`vega56-powercap.service`＋`/usr/local/sbin/vega56-powercap.sh`，開機自動套用）
  - 🔴 **2026-12-16 事故**：`vega56-powercap.service` 不知何故變咗 `disabled` → 重開機後 cap 甩回 247W（=max）。
    已重新 `start` ＋ `enable`（實測 `power1_cap = 160000000`）。**重啟 wingpc 後記得 check `systemctl is-enabled vega56-powercap`**
  - ⚠️ 同日另一事故：reboot 後即時用 ClineMobile → 第一轉 ~57K token prompt 喺 **cold page cache** 下
    prefill 得 **125 t/s**（warm 係 176–263），3 分 10 秒先 prefill 42% 就被 timeout（log 見 `500 | 3m10s`）；
    第二轉（32,780 tok）都係 cold → **122.5 t/s → 4 分 30 秒先完成**（200 OK，模型無事）。
    **A/B 實測排除咗兩個嫌疑（2026-12-16 08:40，同一 24,028 tok prompt）**：
    `num_ctx 32768` → 220.8 t/s；`num_ctx 65536` → 210.0 t/s → **ctx 大小唔係元兇**；
    160W cap 都唔係（上 cap 前 125、上 cap 後 210–220）。
    **真正原因 = reboot 後 cold page cache**：17.7GB 模型 weights 第一次長 prefill 由 M.2 逐頁讀入
    （RAM 只有 15GB，模型 CPU 份 ~11.6GB ＋ cache 互相挤）→ 122 t/s；嗰轉跑完個 cache 就暖
    → 之後 210–220 t/s。**reboot 後第一轉慢係預期**，唔使驚；同一對話第二轉起有 KV cache 更快

## 📊 Benchmark（M.2 ext4 + f16，2026-12-16 實測）

**短 prompt warm（3 次取穩）— eval tok/s**

| ctx | tok/s | VRAM |
|---|---|---|
| 8192 | **18.55** | 6.54G |
| 16384 | **17.97** | 6.17G |
| **32768** | **18.62** ← 最高 | 5.73G |
| 49152 | 16.89 | 5.29G |
| 65536 | 16.80 | 4.78G |
| 98304 | 16.19 | 3.78G |

**滿載長 prompt（真實壓力）**

| ctx | prompt tok | prefill | gen | 備註 |
|---|---|---|---|---|
| 8192 | 6,587 | 125 t/s (53s) | 9.0–10.0 | ✅ |
| 32768 | 26,209 | 179 t/s (147s) | 9.5 | ✅ **建議** |
| 49152 | 39,289 | 179 t/s (220s) | 7.5–8.8 | ✅ 可用（M.2 swap 用到 38MB）|
| **98304** | ~59,000 | — | — | 🔴 **GPU hang → device lost from bus** |

- **M.2 vs sda（ctx 49152 warm）**：M.2 **17.2–19.1** tok/s vs sda 14.3 → **M.2 快約 20%**
  - cold load：sda 19.9s → M.2 **11.6–13.1s**
- ⚠️ **cold load 後第一次 gen 一定慢**（~5.9–11 tok/s，page cache 未填）→ 測速要**分開 cold / warm**，
  並且一個 ctx 要**重複 3 次**才有代表性

## 🆕 IQ4_XS 量化：split GGUF 導入 ＋ A/B 實測（2026-12-16 晚）→ **新預設**

`unsloth/Qwen4-35B-A3B-GGUF` **UD-IQ4_XS**（HF，2 parts：20,516,282,464 ＋ 11,520,258,240 bytes）
→ `ollama create qwen4:35b-a3b-iq4xs`（ID `8049f9fa8b3f`，32GB，resident 18GB，**63%/37% CPU/GPU**，ctx 32768）
- `ollama show`：architecture `qwen4exp`、**parameters 56.4B**（名寫 "35B-A3B" 但總參數係 56.4B）、quantization IQ4_XS、native ctx **1M**、`requires 0.35.0`（= split GGUF 最低版本）
- capabilities：tools / thinking / completion；sanity `2+2 → 4` ✅、長 prompt 回應合理 ✅

### 🔴 血淚教訓 1：`cat` 夾兩 part ＝ 結構性錯誤
- part1 header：**911 tensors** / 70 KV；part2 header：**1 tensor** / 3 KV；`split.tensors.count = 912`（= 911＋1）
- 夾埋之後 tensor table 淨係有 part1 嗰 911 個 → part2 個 tensor 永遠 invisible → **load 必失敗**
- `split.*` keys 喺 **KV section 最尾**（~offset 10.9MB、tensor table 之前）—— 淨掃 header 頭幾 MB 會**漏掃**（我中過：扫 4MB 冇 → 誤判「冇 split metadata」）
- 正確做法 = Ollama 官方 split 導入（下面），**唔好自己夾**

### ✅ 正確導入方法（Ollama ≥ 0.35 split GGUF）
```
FROM /path/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
FROM /path/Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf
```
- 檔名**必須**跟 `^(.*)-(\d{5})-of-(\d{5})\.gguf$`（llama.cpp split 命名），否则报 `invalid split GGUF ... must use llama.cpp split filename pattern`
- 行緊嗰陣 Ollama 喺 `blobs/.ollama-split-<manifest12>-<rand>/` 建 hardlink alias `model-0000X-of-0000Y.gguf` 俾 llama-server auto-discover（**實測行得**：`llama-server --model .../.ollama-split-8049f9fa8b3f-*/model-00001-of-00002.gguf`）
- 源碼：`server/create_split_gguf.go` ＋ `llm/model_split.go`（github.com/ollama/ollama）；導入失敗殘留嘅 orphan blob（有 sha256 檔冇 manifest）要手刪

### 📊 A/B 實測（2026-12-16，同機同條件：`think:false` ＋ temp 0 ＋ API `num_predict` 上限）
| 測試 | IQ4_XS（新） | qwen4:35b-a3b（舊） |
|---|---|---|
| warm prefill（短 prompt） | 184–195 t/s | 168–176 t/s |
| **26,752 tok 長 prompt prefill** | **263.7 t/s（102s）** | 175.5 t/s（156s） |
| 長 ctx gen（26K ctx、32 tok） | **14.75 tok/s** | 8.78 tok/s |
| **256 tok warm gen ×2** | **13.26 / 16.74 tok/s** | 8.31 / 10.82 tok/s |
| cold load（換模後第一次） | ~28s | ~30s |

→ **IQ4_XS 全慣性快 ~1.5–1.6×、prefill +50%** → 設做預設（`ollama-warm.service` 已改、已實測預載成功）
- 舊模型 `qwen4:35b-a3b`（36GB）**保留**喺 store 做後备（已 `ollama stop`，唔 resident）；要回退＝改返 warm service ＋ `ollama start`
- ⚠️ **Benchmark 陷阱**：`ollama run` 默認**開 thinking** → 一個問題可以 thinking 幾千 token（實測一次 run 7 分鐘都未完成）；測速一律行 API ＋ `"think": false` ＋ `num_predict` 上限，同埋 **gen 樣本要 ≥256 tok** 先準（2 tok 樣本會偏高：28 vs 真實 ~15）
- 導入來源檔（2 parts、32GB）已喺驗證通過後刪除；M.2 而家 **112G free**

## 🔴 96K ctx 令 Vega 56 GPU hang（2026-12-16 血淚教訓）

- 症狀：ctx 98304 + ~59K token prompt → `llama-server` 100% CPU 十幾分鐘冇 log；
  `dmesg`：`amdgpu: ring page1 timeout` → `GPU reset begin` → `device lost from bus` → `GPU Recovery Failed: -19`
- 之後：**VRAM 7.9GB 洩漏釋放唔到**（`mem_info_vram_used` 卡死）、`/sys/class/drm/card1/device/reset`
  寫唔入（`reset_method=bus`）、`PCIe rescan` 冇用
- Linux `reboot` **救唔返**（warm reset）→ reboot 後 `lspci` 完全冇 `0c:00.0`、`/dev/dri` 冇、
  `amdgpu: Virtual CRAT table created for CPU`（只見到 CPU）
- ✅ **唯一解法 = 完全斷電**（關機 → **拔電源線** → 等 30 秒 → 插返開機）
- ✅ **2026-12-31 已升 Ollama 0.40.22 → 0.40.26 ＋ `OLLAMA_CONTEXT_LENGTH=131072`（128K 真係用到）**
  - 0.40.22 有 **65538 prompt 硬截死鎖**（教訓 43）→ 升 0.40.26 後改咗：
    `if len(text) < NumCtx → 唔截`；prompt ≥ NumCtx 先截到 `ctx/2`
    （`llm/llama_server.go` `contextShiftPromptLimit`）。
  - **實測**：ctx 131072、prompt **114912 tokens** → `prompt_eval_count=114912`（完整入）、
    `n_ctx_slot = 131072, task.n_tokens = 114912`、無 truncating、`total_duration 540.8s`（9 分鐘）、
    214.8 t/s、**VRAM 4.78G（同 64K 一樣，冇 hang）**。
  - 反面：prompt 168912 > ctx → `truncating limit=65538`。
  - 舊版原地留低可還原：`/usr/local/bin/ollama.0.40.22`、`/usr/local/lib/ollama.0.40.22`；
    備份 `/home/wing/ollama-upgrade-20261231-*/`（bin+lib tar.gz）、`override.conf.bak-20261231-65536`。
  - 🔴 舊結論「唔好超過 65536」**作廢**（係 0.40.22 嗰個 cap 造成嘅假象）。
    但 **更大仲係要小心**：Vega 56 8GB VRAM，1M ctx 會 GPU hang（`device lost from bus`，要拔電源）。
    而家 131072 已經實測安全。
  - 🔴 ClineMobile 側同步：`MODEL_CONTEXT_WINDOWS` 全部 ollama tag = **131072**（教訓 44）。
- **舊結論（已作廢）：~~`OLLAMA_CONTEXT_LENGTH` 唔好超過 65536~~**；96K 唔實用（hang GPU）。
  🩸 **2026-12-16 晚補鑊實測**：當日改 32768「貪快」→ ClineMobile 即刻死（佢 system prompt＋工具
  開支已 36K、第一轉全計 ~55K tokens：`request (54863 tokens) exceeds the available context size (32768)`）；
  48K 都唔夠。→ **定案 65536（64K）**＝唯一「塞得落 ClineMobile ＋ GPU 安全」嘅值（用家拍板）。
  🔴 改呢個數之前／之後必睇：`ClineMobile/docs/AGENTS-detail.md` 教訓 42（張表要同步＋重啟 ClineMobile 兩個 instance）。
- 順帶：GPU 唔見嗰陣 Ollama 會**自動落 CPU**（`/api/ps` `size_vram: 0`）—— 仲行得但慢好多，
  而且會食爆 swap（當時 `/swap.img` 3.4G + `/mnt/m2data/swapfile` 7.6G 都用盡）

## 🔌 開機 / WoL

- **WoL 已設定**：`/etc/systemd/system/wol-enable.service`（enabled，開機 `ethtool -s enp9s0 wol g`）
  - MAC = **`e0:d5:5e:25:07:09`**（NIC `enp9s0`，r8169，1Gbps）
  - 檢查：`ethtool enp9s0 | grep Wake-on` → 應見 `Wake-on: g`
- ⚠️ **warm reboot 唔會令 GPU 返嚟**（見上面）→ 要 WoL / 斷電 power cycle 才 detect 得返
- 🔴 **2026-12-16 晚事故：wingPC 關機之後 WoL 叫唔醒（用家報「修正關機功能之後 WoL 冇咗」）**
  - **重點**：用家**手機 WOL app 都叫唔醒**（唔係 ClineMobile 容器嗰邊嘅問題 —— ClineMobile 容器
    發唔到 192.168.1.x 廣播係用家已知嘅事，**唔係今次事故、唔使修**）。
    → 即係 **wingPC 本機關機設定出咗事**：關機後網卡冇再食 magic packet。
  - 症狀：關機成功（polkit 修好之後嘅真關機）→ 之後手機 WOL app 點叫都唔醒 → 要人手開返。
  - 根因（由 journal 時序睇）：`wol-enable.service`（開機時 `ethtool -s enp9s0 wol g`）喺
    `multi-user.target` 停 → `systemd-networkd` 喺 `network.target` 停（`enp9s0: DHCP lease lost`）
    → 之後到 kernel poweroff 前**冇任何嘢再設 `wol g`**；kernel 6.17 嘅 `r8169` shutdown path
    會重寫 WOL/D3cold 暫存器 → 網卡唔再食 magic packet。
  - ✅ 修法（2026-12-16 晚已裝落 wingPC，**雙重保險**）：
    1. `/usr/lib/systemd/system-shutdown/wingpc-wol-lock.sh`（755）—— `systemd-shutdown` 喺
       「全部 service 死清」嘅最後一刻跑（只喺 `$1 = poweroff` 時），`ethtool -s enp9s0 wol g`。
    2. `/etc/systemd/system/wingpc-wol-lock.service`（`DefaultDependencies=no`，
       `Before=shutdown.target`，`ExecStop=/usr/sbin/ethtool -s enp9s0 wol g`，enabled）。
  - 🔴 **2026-12-17 實測：上面兩樣都「唔穩定／睇唔到跑」** —— 用家報「有時得、有時唔得」：
    | 關機（UTC）| 最近一次 `ethtool wol g` | 相隔 | WOL |
    |---|---|---|---|
    | 12-16 16:38 | 開機時 | ~5 小時 | ❌ |
    | **12-17 11:07** | **11:05:45（我 restart service）** | **1.5 分鐘** | ✅ **得** |
    | 12-17 11:26 | 開機時 11:12:57 | 14 分鐘 | ❌ |
    | 12-17 12:25 | 開機時 11:41 | ~44 分鐘 | ❌ |
    → **規律：關機前一刻剛剛設過 `wol g` → 得；隔得久 → 唔得**（`ethtool wol g` 嘅效果
    會被 driver/kernel 重置）。
    → journal 証據：`wingpc-wol-lock.service` 喺 shutdown 時**從來冇** `Stopping ...` 記錄
    （加咗 `Conflicts=shutdown.target` 之後都係）→ `ExecStop` 從來冇跑過；
    `/usr/lib/systemd/system-shutdown/` hook 亦**冇任何痕跡**（dmesg 每次開機清空 → 冇法留證）。
  - ✅ **最終方案（2026-12-17，已改 code，待 deploy）**：唔再靠 systemd 嘅 shutdown 次序 ——
    **wingpc-api 自己喺 `do_shutdown()` 入面，`sleep` 完之後、`shutdown -h now` 之前，
    即刻 `ethtool -s enp9s0 wol g`**（`ClineMobile/wingpc-api/server.py`）。
    因為 wingpc-api 係 `User=wing`（冇 CAP_NET_ADMIN）→ 要喺 wingPC 加 sudoers drop-in：
    `ClineMobile/wingpc-api/50-wing-wol.sudoers` →
    `sudo cp 50-wing-wol.sudoers /etc/sudoers.d/50-wing-wol && sudo chmod 440 /etc/sudoers.d/50-wing-wol`
    （只放行 `ethtool -s enp9s0 wol g` 一條，**唔係** NOPASSWD ALL）。
  - ⚠️ **待辦（wingPC boot error 修好之後）**：
    1. deploy 新 `server.py` + `50-wing-wol.sudoers` 落 wingPC
    2. `systemctl restart wingpc-api`
    3. 試：API 關機 → 手機 WOL app → 應該叫得醒
    4. 得咗嘅話，可以考慮拆返 systemd 嗰兩件嘢（`wingpc-wol-lock.service` + hook）免得混亂

### ⏻ 關機（`POST /api/shutdown`）—— polkit 修復（2026-12-16）

- 根因：`wingpc-api.service` 係 `User=wing`、冇 active login session → `shutdown` 行經
  polkit action `org.freedesktop.login1.power-off` 時要求 interactive auth → **被拒**；
  但舊版 `do_shutdown()` 把 stderr 送 DEVNULL → API 照回 `ok:true`（**假成功**）
- ✅ 修法：wingPC 加 `/etc/polkit-1/rules.d/50-wing-headless-power.rules`（只放行 user `wing`
  嘅 `power-off`）；`server.py` 同時加固（stderr → journal watcher）→ 再出事會喺
  `journalctl -u wingpc-api` 見到 ❌
- ✅ 2026-12-16 實測：**真關機成功**（用家手動開機返）
- 詳細修法＋rule 內容：`ClineMobile/wingpc-api/README.md`「🔴 關機（shutdown）嘅實情」

## 📤 備份到 NAS（2026-12-16）

- NAS = `192.168.1.123`（Asustor）
  - **SMB 開（445/139）**；**SSH 22 / SFTP 2222 refused** → 只可以行 SMB
  - 帳號 `ai`（密碼見 `credential.md`）：
    - `NasData` = **只讀**（含 `NasData/M2data` 空目錄，寫唔入 → `NT_STATUS_ACCESS_DENIED`）
    - `Home`、`Public` = **可寫**（兩邊都已建 `M2data/`）
    - 其餘 share（Web/Music/Video/PhotoGallery/…）＝ `tree connect failed: NT_STATUS_ACCESS_DENIED`
- wingPC 已裝 `smbclient 4.22`（原裝冇 → 2026-12-16 `apt-get install smbclient`）
- ✅ **已備份**：`//192.168.1.123/Public/M2data/m2data-20261216.tar` = **23,208,273,920 bytes (22.6 GiB)**
  - 方法：`tar -cf - --exclude='$RECYCLE.BIN' --exclude='System Volume Information' . \
    | smbclient //NAS/Public -U 'ai%pass' -c 'cd M2data; put - <file>.tar'`（實測 ~96MB/s）
  - ✅ **驗收（2026-12-16 01:15）**：`smbclient get - | tar -tf -` **exit=0**
    - tar 清單 **97,151** entry = 86,310 files + 10,841 dirs
    - 對返 M.2 `find -type f` = **86,310**、`find -type d` = 10,842（含 `.`）→ **完全對上**（冇漏）
  - script：`/workspaces/Projectx/localAI/backup-m2-to-nas.sh`
  - 注意：tar 係一包過，NAS 需要 22G+ 空間（Public 剩 ~4TB ✅）
  - ⚠️ 想睇／還原 NAS 上嘅 tar：`smbclient //192.168.1.123/Public -U 'ai%pass' -c 'cd M2data; get m2data-20261216.tar -' | tar -xf -`
  - ⚠️ `smbclient get` 會讀成個檔（唔會自動停）—— 唔好亂 `get <big> /tmp/x` 落 wingPC（佢 `/` 只剩 29G），用 `get ... - | ...` streaming
