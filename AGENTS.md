# 代码审查规则

> reviewer 每次读取本文件作为审查规则。只写“能判定”的规则，不写“注意代码质量”这类空话。

## 项目背景

- 语言 / 框架：Kotlin + Android（Gradle 多模块，AGP 4.2.1，Kotlin 1.5.0，compileSdk 30，minSdk 19）
- 架构：组件化。`app` 壳工程依赖 `common`、`module/*`、`module-api/*`；`common` 放基类、网络、数据库、路由、工具；`module/*` 是业务模块；`module-api/*` 是跨模块接口
- 跨模块通信：接口在 `module-api/*`，实现在 `module/*`，启动时在 `app/.../ModuleServiceTask` 注册到 `ModuleServiceLoader`，调用方用 `ModuleServiceLoader.instance.get(IXxxService::class.java)`
- 路由：`common/router`（`Router` + `Navigation` + `PageInfo`），按 Activity 全类名反射跳转
- 网络：Retrofit + Gson；base URL 和路径常量在 `common/network/HostUtil.kt`，`NetworkManager` 提供 Retrofit
- 数据库：Room 2.1（`AppDatabase` + `DbManager` + `UserDao`）
- 图片：Glide（`common/util/GlideUtil.kt`，用 SharedPreferences 的 `glide_sign` 作缓存签名）
- 推送：TPNS（`MyApplication` 启动初始化）
- 参考：`docs/architecture.md`

## 架构约束（违反即 major 以上）

1. 模块边界：`module/*` 之间不得直接依赖或 import 对方实现类；跨模块能力必须通过 `module-api/*` 的接口 + `ModuleServiceLoader`；`common` 不得依赖任何 `module/*` 或 `module-api/*`。
2. 新增跨模块接口：接口放对应的 `module-api/*`，实现在 `module/*`，并在 `ModuleServiceTask` 里注册；只加接口不注册、或调用方直接拿实现类，算 major。
3. 新增/重命名 Activity 必须同步更新 `Router`；页面跳转走 `Navigation`，不要在业务代码里散落 `Class.forName` / 手写 Intent 跳转。
4. 网络请求：URL / 路径统一走 `HostUtil`（或同类常量文件），不要在业务代码里硬编码 IP、端口、完整 URL；Retrofit 通过 `NetworkManager.getApi` 获取。
5. 数据库：不得在主线程访问 Room；修改实体或表结构必须升级 `AppDatabase.version` 并提供 Migration，不得用 `fallbackToDestructiveMigration` 掩盖；`DbManager` 应复用单例，不要每次 new。
6. 线程：网络、文件 IO、数据库、图片压缩不得在主线程同步执行；异步回调里更新 UI 必须回到主线程；不要在 `companion object` / 单例中持有 Activity/Context 长引用。
7. SharedPreferences：关键状态需要同步落盘才用 `putXxxSync`（commit），普通状态用 `apply`；key 放 `SharedPreferenceConst`，不要散落字符串。
8. 跨模块接口或路由类名被删除/重命名时，必须检查所有实现方和调用方（用 search_code 确认），否则算 blocker。

## 高风险区域

| 区域 | 关注点 |
|---|---|
| `common/ModuleServiceLoader.kt` | 全局 HashMap；注册时机、重复注册、get 返回 null 的处理、线程安全 |
| `common/router/*` | 反射类名与实际 Activity 不一致、混淆/重命名、页面参数 Bundle key 一致性 |
| `common/util/GlideUtil.kt` | 缓存签名（`glide_sign`）、`System.currentTimeMillis()` 默认值、`clearCache` 线程与主线程切换、内存泄漏 |
| `common/database/*`、`common/dao/*` | Room 单例、主线程查询、cursor/io 关闭、迁移、并发写 |
| `common/network/*` | Host 写死、超时/重试缺失、错误处理、Retrofit 单例线程安全 |
| `common/util/FileUtil.kt` | 流未关闭、URI 权限、大图压缩、`@RequiresApi` 分支（minSdk 19 兼容） |
| `module/order/*`、`module/meal/*`、`module/manager/*` | 订单状态流转、isManager 权限判断、菜品 CRUD 与图片上传的失败处理 |
| `app/MyApplication.kt`、`app/task/*` | 启动初始化顺序（先注册服务再使用）、重复初始化、单例赋值时机 |
| `module/login/*` | 注册/登录表单校验、密码处理、SharedPreferences 读写 |

## 编码规范（违反报 minor）

- 新增代码不要吞异常（空 catch / 裸 catch），至少记录日志或重新抛出。
- 新增代码不要提交临时调试输出（`Log.d/Log.w/println`），项目统一用 `LogUtil`。
- 新增代码不要硬编码密钥、签名、token、内网地址（`HostUtil` 里的演示地址除外）。
- 新增代码不要持有 Activity 的静态引用；Handler 用弱引用或静态 + 生命周期管理。
- 异步/回调代码注意回调线程与生命周期，避免内存泄漏和空指针。
- 跨模块改动要同步调用方；删除类前用 `search_code` 确认无引用。
- 常量（路由类名、SharedPreferences key、接口路径）集中定义，不要散落魔法字符串（UI 文案除外）。

## 明确不要报的

- UI 资源与文案：`res/layout`、`res/values`、`strings.xml` 里的硬编码中文、颜色、图标、样式、dp/sp 等（本项目 UI 未资源化，不作为审查范围）。
- 依赖版本过旧、Kotlin / Gradle / AGP / SDK 升级建议、第三方库替换建议。
- 已存在的废弃 API 用法（如 `ViewModelProviders.of`、`startActivityForResult`、`WifiManager.connectionInfo` 等），除非本次改动直接引入 bug。
- HTTP 明文：当前演示服务器使用 `http://`，不要求改成 HTTPS；只报新引入的 URL 硬编码、超时/错误处理问题。
- `.idea/**`、`.gradle/**`、`*.iml`、`local.properties`、构建产物、模板生成的测试文件。
- 缺少单元测试/测试覆盖（项目目前没有测试基础设施；除非改动破坏已有测试）。
- 未改动代码的历史问题（除非本次改动使其出错）。
- 纯格式、命名偏好、注释中英文混用、import 顺序。
- 从代码层面无法确认的运行时/服务端行为（例如图片 URL 不变时 Glide 缓存是否命中、接口实际返回值、并发时序、UI 实际渲染效果）：不要作为 finding；确有必要放 openQuestions。
- nit 级问题（纯风格偏好、无证据的潜在问题，例如猜测 `background` 会被主题 tint 覆盖、图片密度适配效果）：不要上报；只有能由代码或本规则直接证明的问题才报。

## 输出偏好

- 语言：中文。
- 每条问题必须给 `文件:行号` 和可执行的修改建议。
- 只报与本次 diff 相关的问题；不确定的放 `openQuestions`。
- 级别参考：崩溃/数据错误/越权/安全 = blocker；明确缺陷/线程问题/资源泄漏/接口不兼容 = major；边界/可维护性 = minor；风格/无证据猜测 = nit（不上报）。
