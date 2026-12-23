# 蜕变寻种 1.1.1 · 引擎接入

适配蜕变地牢 0.3.2fix1，内容规则 v6，接口版本 1。宿主负责界面、游戏状态和任务调度。引擎只接收一批查询参数，返回该批结果。运行时不需要 WebView、独立 APK、网络权限、磁盘数据或游戏对象。

## 在游戏里打开完整界面

[项目源码](https://github.com/JIUBlE/SeedLens/releases/download/v1.1.1/SeedLens-1.1.1-source.zip) 中的 `src/integration/host/README.md` 针对 0.3.2fix1 的标题页查找按钮。宿主可以按需加载整套前端，支持开局参数、返回键及可选地图接口。种子回传默认关闭。示例仅在源码中提供，独立 APK 和通用 Rust 引擎不加载这些宿主代码。

## Android 游戏

在源码根目录按 README 的 Android 构建步骤运行 `./build.ps1 -SkipPC`，从 `outputs` 中取出 `SeedLens-1.1.1-engine-arm64.aar`，放进 Android 模块的 `libs`。Groovy Gradle 在 dependencies 中加入下列一行。

```groovy
implementation files('libs/SeedLens-1.1.1-engine-arm64.aar')
```

本包只提供 arm64-v8a，最低 Android API 28，原生库按 16 KB 对齐。保留包内的 consumer ProGuard 规则。宿主若还支持更旧的系统或其他 ABI，请为兼容版本单独配置构建变体，保留原有查种入口。不要同时引入 AAR 和第二份同名原生库。仅在加载成功、游戏规则以及接口版本相符时使用。若遇到链接失败或协议不匹配，回到游戏原有实现。

下面的方法在宿主已有的后台任务中调用。对接时检查返回的 JSON，拒绝将含有 error 的请求记作已扫描。示例使用 Android 提供的 org.json。

```java
import lab.seed.SeedLens;
import org.json.JSONObject;
import org.json.JSONArray;

final class SearchExample {
    static JSONObject checked(String text) throws Exception {
        JSONObject value = new JSONObject(text);
        if (value.has("error")) throw new IllegalArgumentException(value.getString("error"));
        return value;
    }

    static JSONObject searchBatch(long start, int count) throws Exception {
        JSONObject info = checked(SeedLens.metadata());
        if (info.getInt("api") != 1 || info.getInt("generation") != 6 ||
                !"0.3.2fix1".equals(info.getString("game"))) {
            throw new IllegalStateException("SeedLens version mismatch");
        }
        JSONObject term = new JSONObject().put("name", "财富之戒")
                .put("exact", true).put("min", 1).put("curse", "clean");
        JSONObject query = new JSONObject().put("from", 1).put("to", 26)
                .put("smart", true).put("hero", 0).put("random", false)
                .put("terms", new JSONArray().put(term));
        JSONObject job = new JSONObject().put("q", query).put("start", start)
                .put("count", count).put("threads", 4).put("limit", 40)
                .put("reuse", false);
        return checked(SeedLens.search(job.toString()));
    }
}
```

### 按顺序找第一条

1.1.1 保持接口版本 1。先检查 metadata 的 firstMatch 为 true，seedCount 为 5429503678976。旧版引擎可能忽略未知参数。

给每批顶层请求添加 `"firstMatch": true`，设置 limit 为 1，reuse 为 false。引擎仍然以 count 作为本批上限。线程抢到的工作块按起点递增，任一块命中后停止发放新块，等待较早分配的块完成，最后返回序号最小的一条。未命中时 found 为 0，count 为本批长度。命中时 found 为 1，返回的 count 是从本批起点到首个命中为止的长度，包含命中本身。limit 为 0 时只省略预览。

下一批从 (start + 返回的 count) % seedCount 开始。每次请求长度不超过 maxCount 和 seedCount - start 中的较小值。命中或收到手动停止请求后停止调度，再继续时用这个新起点。不要用请求的 count 计算续查位置。generated 和 impRejected 是线程实际工作量，可能包含其他线程提前计算的后续种子。首次命中模式不建立或复用装备页。

### 定量搜索

实际连续搜索时，版本检查只需在接入时做一次。批次间传入下一段起点，通过游戏主线程更新 UI。停止时等当前批完成，在批次间停止提交。可从 4096 个种子开始，按实测批耗时调整，保留游戏渲染所需 CPU。请勿每颗种子单独调用 JNI。进度按返回的 count 累加。每批的 hits 已按种子排序，预览填满后把 limit 设为 0 仍会统计完整命中数。上层需要全部编号时，用不超过 500 的批次且 limit 等于 count，或从最后一条预览 seed 加 1 继续取剩余范围。重复覆盖的区间不能重复计入总数。

## Rust 直接接入

在源码树内使用路径依赖。保留 `src/web/catalog.json` 作为编译期目录数据。关闭默认特性不编译 JNI，运行时无需前端文件。

```toml
[dependencies]
seedlens = { path = "../SeedLens/src/native", default-features = false }
```

```rust
let metadata = seedlens::handle(6, "")?;
let result = seedlens::handle(1, &job_json)?;
```

返回类型为 `Result<serde_json::Value, String>`。Java 入口将失败转为带 error 的 JSON，Rust 调用直接处理 Err。Rust 与 Java 的 op 对应关系如下。

| op | Java 方法 | 输入及用途 |
| --- | --- | --- |
| 0 | catalog(day) | 本地日历日距 1970 年 1 月 1 日的整数天数。items、fx、heroes、trinkets、pool、rooms、searchable 与 blocked 用于渲染词典 |
| 1 | search(job) | 运行一批，返回 count、found、hits、ms、digest、generated、indexed、reused、impRejected、path |
| 2 | parse(text) | 原始十进制字符串或九位字母种子码，返回 seed 和 code |
| 3 | detail(view) | 传入含 text 和 q 的对象。floors 数组下标 0 对应第 1 层，共 26 层。choices 为触媒首炼 |
| 4 | validate(query) | 校验 q。设置 explain 为 true 会返回逐项楼层掩码 allowed、上限 caps、来源 sources 以及 why |
| 5 | clearIndex() | 释放进程内装备索引。适合停止批处理后调用 |
| 6 | metadata() | 查看 api、generation、game、version、批量和线程上限 |
| 7 | options(query) | 返回 options，每项为若干 [来源编号, 词条编号, 绑定标记, 等级上限]。采用物品和楼层推导，其他字段由 UI 交叉过滤，饰品走首炼单独控件 |

## 参数与结果

- `q.challenges` 是游戏实际开启的挑战位掩码，范围 0–65535，省略时为 0。查询、校验、选项和反查均使用这一字段。请传入开局最终值，包含游戏自动追加的挑战。查询结果详情返回同一掩码，装备索引按职业、随机模式和挑战分别缓存。
- `metadata()` 返回 `challenges` 和 `distinctItems` 能力位。宿主切换版本时需核对游戏版本、生成规则和所需能力。重复物品命中预览可能含有 `copies` 数组，每行对应一项实际来源。跨层检索请用同一查询参数展开完整详情。
- 操作 8 是独立界面的地图扩展，由宿主注入隔离的地图提供者后才启用。该操作不属于 Rust 引擎的 0–7 号接口。

- start 从 0 到 5429503678975，count 从 1 到 2000000，区间是左闭右开且不能跨越上限。threads 为 1 到 8，limit 为 0 到 500。区间起止使用 64 位整数。
- q 的 from 和 to 必填，闭区间 1 至 26。hero 是目录中的职业下标。random 选择随机模式，鼠王始终按标准模式。conditional 表示计入铁匠第二批。any 为 false 时要求所有物品同时满足，每个物品单位只能分配给一行，重复行的最低数量累加。堆叠物品可以按数量分配给多行，互斥奖励只能取同一方案。any 为 true 时只需满足一行。smart 为 false 时走不使用索引的参考路径。scope 一般为 all。查询负面天赋时务必传与 catalog 相同的 day。
- terms 最多八项。name 用规范中文物品名或类别，完整物品建议传 exact=true，类别用 false。min 是最低初始等级，qty 是至少数量，fx 为附魔或刻印名称，curse 可以为空或用 clean、cursed、badfx、good、none、unbound。source 缺省为不限。模糊输入和错字候选由源码中的 src/web/words.js 处理，宿主可直接使用自己的物品选择器。
- floors 是指定楼层的位掩码，第 d 层对应 1 左移 d 位，第 0 位不用。条件的非零掩码覆盖全局，0 表示继承。q.rules 是楼层规则数组，每层最多一项，键为 floor、room、feeling。所有楼层规则必须满足。
- source 编号依次是 0 自然掉落、1 补给、2 房间、3 任务房间、4 任务奖励、5 商店、6 固定目标、7 终层、8 首炼明选、9 首炼随机。item 和 fx 是目录下标，不能跨游戏内容版本持久化。优先持久化种子与查询文本。
- found 统计整段真实命中，hits 仅为预览，包含 seed、code、at 和 skin。digest 为命中种子加一后的无符号 64 位累加值，便于回归检查，不能代替完整编号比对。ms 是原生处理时间，未计入跨语言传递和界面渲染。
- reuse 默认关闭。开启时在智能剪枝、1–26 层、实际需要推演到第 21 层及以后、纯装备条件且没有额外角色或楼层规则时，按每 512 个种子建立一页。建议固定起点和职业，把中间批次设为 512 的整数倍。索引只在当前进程使用，按种子起点、职业、随机模式和挑战隔离。发布页的容量预算为 64 MiB，计算中的临时内存另计。未命中的页回到正常计算。reused 和 generated 可重叠，预览需要逐层恢复详细信息。没有修改游戏存档或生成器的全局状态。
- 宿主升级游戏生成逻辑时，先锁定新的源码提交、重导数据，再用逐条 Java 样本对照。适配新版本或自定义职业状态时，请重新验证生成规则。

## 验收

在电脑 JVM 上运行 `src/tests/CheckEmbed.java`，需要 AAR 中的 classes.jar 和 Windows 本地构建的 seedlens.dll。安卓包中没有 Windows DLL。用默认特性运行 `cargo build --manifest-path src/native/Cargo.toml --lib --release --locked` 即可生成该库。发布验证用同一份 classes.jar 分别调用 8 个入口。当前仅完成 PC 验证与 Android 静态打包检查，发布到游戏前仍需在游戏宿主真机复核 ABI、后台调度、帧率和温升。
