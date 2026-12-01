# F28335 FLASH 运行配置：两条构建路径分歧 + 宏 option id 写错

## 身份与适用范围

- 器件、板卡版本、目标核：TMS320F28335，用户自制板（3.LED_Flash 工程），单核
- 模块/接口、工程与版本：FLASH 运行配置（链接 `.cmd`、`codestart`、`ramfuncs`、CSM 密码段）；工程 `E:\1.My_CCS_DSP28335\3.LED_Flash`
- CCS、编译器、C2000Ware/其他库、探针：CCS 12.8.1（`F:\ccs`）；`.cproject` 声明 `15.12.1.LTS`，CCS GUI 实际调用 `22.6.1.LTS`；库 `E:\DSP2833x_Libraries`；XDS100v2
- 状态：**已定位（构建层）**；上板运行**未验证**（未下载、未断电重启）
- 已验证的器件/板卡：F28335 + 3.LED_Flash 工程编译。未验证范围：其他工程、28379D、真实 Flash 启动行为

## 现象和复现

### 现象 1：链接失败，`.text` 没有可用内存

```
error #10265: no valid memory range(NULL) available for placement of ".text"
error #10099-D: program will not fit into available memory ... section ".text" size 0x586 page 0
error #10099-D: ... ".cinit" / ".adc_cal" / "ramfuncs" / "codestart" / ".stack" 同类
error #10010: errors encountered during linking
```

同时构建脚本给出：

```
WARNING : linked resource missing on disk -> C:/Users/Jordon/Desktop/28335_Flash/DSP2833x_CSMPasswords.asm
WARNING : linked resource missing on disk -> C:/Users/Jordon/Desktop/28335_Flash/F28335.cmd
linkcmd : DSP2833x_Headers_nonBIOS.cmd          ← 只剩头文件 cmd
DEFINES : <none>                                 ← 宏也没定义
```

### 现象 2：修好路径后，CCS GUI 构建报宏名被当源文件

```
Fatal error #1965: cannot open source file "FLASH"
1 catastrophic error detected in the compilation of "FLASH"
```

失败命令行的关键片段（宏位置出现裸 `FLASH`）：

```
cl2000 ... --diag_wrap=off FLASH --preproc_with_compile --preproc_dependency=...
```

### 现象 3：同一时刻两条构建路径结论相反

同一份源码、同一个工程：

- skill 脚本 `ti_c2000_build.ps1` → `RESULT: OK`（`compile OK / link OK / 0 warnings`）
- CCS GUI 的 `Debug\makefile` → 失败（现象 2）

### 复现条件与最小步骤

1. 工程用 **linked resource** 方式引用 `F28335.cmd` / `DSP2833x_CSMPasswords.asm`，且目标路径被删除或移动 → 现象 1
2. `.cproject` 里宏写成 `compilerID.DEFINES` + `valueType="stringList"` → 现象 2
3. 只用 skill 脚本编译、或只用 CCS GUI 编译，都会漏掉另一条路径的差异 → 现象 3

### 原始证据

- skill 构建输出（2026-12-01 14:22 / 14:31，工程 `3.LED_Flash`，config Debug）：
  - 失败：`compile : OK` / `link : FAILED (10 message(s))` / `FAILURE: LINK_ERRORS` / `RESULT: FAIL` / exit 1
  - 成功：`sources : 13   warnings: 0` / `linkcmd : F28335.cmd, DSP2833x_Headers_nonBIOS.cmd` / `RESULT: OK` / exit 0
- CCS GUI 路径（`Debug\makefile` + `C:\ti\ccsv6\utils\bin\gmake.exe`）：
  - 失败：`error #1965 ... "FLASH"`，exit 2
  - 成功：`Finished building target: "3-1LED_Flash.out"`，exit 0，`3-1LED_Flash.out` 150719 B
- `.map` 判据（CCS GUI 成功那次）：`codestart` 在 `0x33fff6`，`.text` 在 `0x328000` 区，`ramfuncs` LOAD 在 `0x320000`(FLASHD) / RUN 在 `0x008000`(RAML0)

## 排查与结论

### 查过的当前器件资料与工程配置

- 本工程 `.project`（linked resources）、`.cproject`（`LINKER_COMMAND_FILE`、`compilerID.DEFINE`、`linkerID.ENTRY_POINT`）、`Debug\makefile`、`Debug\*\subdir_rules.mk`
- `F28335.cmd`、`DSP2833x_CodeStartBranch.asm`、`DSP2833x_CSMPasswords.asm`、`DSP2833x_MemCopy.c`、`DSP2833x_SysCtrl.c`
- MTG 参考工程 `4-1Two_Level_CloseLoop\Reference\MTG_Logic_New`：`.cproject`、`KW_PDC_EVM\makefile`、`Mcu_DevicesInit.c`、`DSP2833x_usDelay.asm`
- 本机 TI 例程 `8-128379_test\*\cpu01\ccs\.cproject` 中 `_FLASH` 宏的标准写法

### 已排除的原因及证据

- 不是源码语法错误：`compile : OK`、`0 warnings`
- 不是 `main.c` 的 `#ifdef FLASH` 逻辑错误：失败发生在链接期（现象 1）和编译期参数拼接（现象 2）
- 不是 CSM 密码内容问题：`DSP2833x_CSMPasswords.asm` 8 个 PWL 全 `0xFFFF`，属解锁状态
- 不是探针/目标问题：全程未连接目标，纯构建

### 根因（已证实）

**根因 1（现象 1）**：`F28335.cmd` 与 `DSP2833x_CSMPasswords.asm` 以 Eclipse **linked resource** 形式指向 `C:/Users/Jordon/Desktop/28335_Flash/`，该目录已被移走/删除，文件实际在 `E:\4-1Flash配置\28335_Flash\`。链接时主 Flash `.cmd` 完全没参与，只剩 `DSP2833x_Headers_nonBIOS.cmd`（它不含 `MEMORY` 定义），因此所有段找不到 Flash 内存范围。同时 `.cproject` 的 `LINKER_COMMAND_FILE` 仍写着 `28335_RAM_lnk.cmd`，而该文件已被 Exclude，形成"声明 RAM、实际无 cmd"的矛盾。

**根因 2（现象 2）**：`.cproject` 里宏的 option id 写成了 **`com.ti.ccstudio.buildDefinitions.C2000_15.12.compilerID.DEFINES`** 且 `valueType="stringList"`。这个 id **不存在**于 TI 的构建定义中；CCS 不认识该 option，就把 `<listOptionValue value="FLASH"/>` 的内容当作裸参数拼进命令行，`cl2000` 于是把 `FLASH` 当成要打开的源文件。
正确写法（本机 TI 例程同款，已核实）：

```xml
<option IS_BUILTIN_EMPTY="false" IS_VALUE_EMPTY="false"
        id="com.ti.ccstudio.buildDefinitions.C2000_15.12.compilerID.DEFINE.<任意数字>"
        name="Pre-define NAME (--define, -D)"
        superClass="com.ti.ccstudio.buildDefinitions.C2000_15.12.compilerID.DEFINE"
        valueType="definedSymbols">
    <listOptionValue builtIn="false" value="FLASH"/>
</option>
```

**根因 3（现象 2 的续）**：`.cproject` 改对后，`Debug\makefile` 与 `Debug\*\subdir_rules.mk` 是上一次配置生成的**旧产物**，里面仍留着裸 `FLASH`（编译命令行与链接命令行各一处）。不执行 Clean、不让 CCS 重新生成 makefile，构建依旧失败。临时手改生成物可绕过，但下次配置变动会被覆盖。

**根因 4（现象 3）**：两条构建路径读的配置源不同——skill 脚本自己扫描工程内 `*.cmd` 并解析 defines；CCS GUI 走 `LINKER_COMMAND_FILE` tag + 生成的 makefile。因此 **"skill 编译通过"不能证明"CCS GUI 能编过"**，反之亦然。

### MTG 同款 FLASH 配置的实际组成（本次核准）

| 项 | MTG 实际做法 | 证据 |
|---|---|---|
| 宏 | 宏名 **`FLASH`**（不是 `_FLASH`），`compilerID.DEFINE` + `definedSymbols` | `MTG_Logic_New\Working Folder\.cproject`；`KW_PDC_EVM\makefile` 的 `--define=FLASH` |
| 入口点 | **不设置**，用默认 `_c_int00`；真实上电靠 Boot ROM 固定跳 `0x33FFF6` 的 `codestart` | `.cproject` 无 `linkerID.ENTRY_POINT`；makefile 无 `-e`/`--entry_point` |
| codestart | `DSP2833x_CodeStartBranch.asm` 的 `.sect "codestart"`，`code_start → wd_disable（关狗）→ _c_int00` | 汇编源文件 |
| ramfuncs 成员 | `InitFlash()`（`#pragma CODE_SECTION(...,"ramfuncs")`）+ `DELAY_US()`（`.sect "ramfuncs"`） | `DSP2833x_SysCtrl.c`、`DSP2833x_usDelay.asm` |
| ramfuncs 双地址 | `LOAD = FLASHD(0x320000)` / `RUN = RAML0(0x008000)` | `F28335.cmd` |
| 搬移顺序 | `InitSysCtrl()` → PIE 初始化 → `#ifdef FLASH` `MemCopy` + `InitFlash()` → 外设初始化 | `Mcu_DevicesInit.c` 的 `vMcuInitial()` |
| 搬移安全前提 | MTG 的 `InitSysCtrl()` 只做 `DisableDog`/`InitPll`/`InitPeripheralClocks`，不调用任何 ramfuncs 成员 | `DSP2833x_SysCtrl.c` |
| CSM | `DSP2833x_CSMPasswords.asm`，8 个 PWL 全 `0xFFFF` | 汇编源文件 |

补充判据：`#pragma CODE_SECTION(InitFlash, "ramfuncs")` 里的段名取决于输出格式——COFF 用 `ramfuncs`，EABI 用 `.TI.ramfunc`；F28335 工程 `.cproject` 里 `OUTPUT_FORMAT=COFF`，所以用 `ramfuncs`。

### 修复措施与代码位置

1. 把 `F28335.cmd`、`DSP2833x_CSMPasswords.asm` 实体复制进工程目录 `DSP2833x_Libraries\`，并删除 `.project` 里两条失效的 `<link>` 节点
2. `DSP2833x_MemCopy.c` 同样进工程（该工程原本没有此文件，直接调用 `MemCopy` 会链接报未定义）
3. `.cproject`：`LINKER_COMMAND_FILE` 改为 `F28335.cmd`（Debug/Release 两处）
4. `.cproject`：宏改成 `compilerID.DEFINE` + `valueType="definedSymbols"`（Debug/Release 两处）
5. `.cproject`：入口点填 `code_start`（TI 风格，非 MTG 原样；出现 `warning #10063-D` 属正常）
6. Clean 后重建，让 CCS 重新生成 `Debug\makefile` 与 `subdir_rules.mk`

### 回归方式、构建结果

- skill 路径：`ti_c2000_build.ps1 -ProjectPath E:\1.My_CCS_DSP28335\3.LED_Flash -CcsRoot F:\ccs` → `RESULT: OK`、exit 0、`sources : 13`、`warnings: 0`、`linkcmd : F28335.cmd, DSP2833x_Headers_nonBIOS.cmd`
- CCS GUI 路径：`gmake -f Debug\makefile clean` + `gmake -f Debug\makefile` → exit 0、`3-1LED_Flash.out` 150719 B、仅 `warning #10063-D`（入口点）
- `.map`：`codestart=0x33fff6`、`.text` 在 FLASHA、`ramfuncs` LOAD=FLASHD / RUN=RAML0
- **上板：未上板**。未做下载，未做"断电重启后 LED2(GPIO67) 仍闪烁"的 Flash 启动验证

### 与旧案例的相同点和差异

- 与 `f28379d/2026-11-18-code-start-entry-point-blocks-download` 的差异：那篇的故障源是**入口点短形式 `-e` 未生效**导致下载跑飞；本例入口点不是故障源，故障在**链接文件缺失**与**宏 option id 错误**，且器件是 28335、阶段是纯构建
- 与 `f28379d/2026-11-18-text-cross-block-and-flash-erase-brick` 的差异：那篇讲 `>>` 跨片与擦空 Flash 变砖；本例是"主 Flash cmd 根本没进链接"，`.text` 无任何可用范围
- 新增可复用判据：① 见到 `#10265` 先查**主 Flash cmd 是否真正参与链接**（`linkcmd` 行是否含它）② 见到 `#1965 cannot open source file "宏名"`，先查 `.cproject` 的宏 option id 是否为 `compilerID.DEFINE` + `definedSymbols`，并确认已 Clean 重新生成 makefile ③ 两条构建路径必须分别验证

## 检索词

FLASH 运行、Flash 配置、`#10265`、`no valid memory range`、`#10099-D`、`.text` 放不进 Flash、`#1965`、`cannot open source file "FLASH"`、`compilerID.DEFINES`、`compilerID.DEFINE`、`definedSymbols`、`stringList`、裸 FLASH、linked resource missing、`LINKER_COMMAND_FILE`、`28335_RAM_lnk.cmd`、`F28335.cmd`、`csmpasswds` 未定义、codestart、`0x33FFF6`、ramfuncs、`LOAD=FLASHD`、`RUN=RAML0`、MemCopy、`#pragma CODE_SECTION`、MTG、skill 编译通过但 CCS 报错

## 可复用资产

完整的 MTG 同款配置手册与本模板文件：`E:\4-1Flash配置\28335_Flash\`（`MTG_FLASH配置完全手册.md`、`F28335.cmd`、`DSP2833x_CSMPasswords.asm`、`DSP2833x_MemCopy.c`、`main.c`）
