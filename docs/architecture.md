# OrderMealApp 架构说明

## 模块

- `app`：壳工程。`MyApplication`、启动任务（`ModuleServiceTask`、`XGPushTask`）、TPNS 接入。依赖 `common`、各 `module/*`、各 `module-api/*`。
- `common`：通用能力——基类（`BaseActivity`、`BaseFragment`、`BaseViewModel`）、网络（`NetworkManager`、`HostUtil`）、数据库（`AppDatabase`、`DbManager`、`UserDao`）、路由（`Router`、`Navigation`、`PageInfo`）、工具类（`GlideUtil`、`FileUtil`、`SharedPreferenceUtil`、`LogUtil` 等）、公共模型（`User`、`Food`、`Order`）。
- `module/*`：业务模块（login、meal、order、manager、main），每个模块包含自己的 ViewModel、Activity/Fragment、Adapter。
- `module-api/*`：跨模块接口与常量（login-api、meal-api、common-api、app-api），只放接口，不放实现。

## 跨模块通信

- 接口定义在 `module-api/*`（如 `IMealService`、`IAppService`），实现在 `module/*`（如 `MealServiceImp`、`AppServiceImp`）。
- `MyApplication.onCreate` 调用 `ModuleServiceTask.excute`，把接口与实现注册进 `ModuleServiceLoader` 的 `serviceMap`。
- 调用方通过 `ModuleServiceLoader.instance.get(IXxxService::class.java)` 获取实现；未注册时返回 null，需要判空。

## 路由

- `Router` 维护 `PageInfo("com.example.xxx.XxxActivity")` 常量；`Navigation.jump/jumpWithBundle/jumpForResult` 通过 `Class.forName` 反射启动 Activity。
- 新增或重命名 Activity 时必须同步修改 `Router`；页面参数的 bundle key 由 `Navigation` 统一（`extra_data`）。

## 数据与网络

- `HostUtil` 定义 base URL（当前为 http 演示地址）与接口路径常量；`NetworkManager` 提供 Retrofit 单例。
- 业务 ViewModel 通过 `NetworkManager.getApi(IXxxApi::class.java)` 发起请求（Retrofit + Gson）。
- `DbManager` 创建 Room 数据库 `AppDatabase`（当前只有 `User` 表，版本 1）；`UserDao` 存取用户信息。
- `SharedPreferenceUtil` 封装 SharedPreferences；`GLIDE_SIGN` 用作 Glide 缓存签名；`SharedPreferenceConst` 集中 key。
- `GlideUtil` 封装图片加载（普通/无缓存/带签名）与缓存清理。

## 启动流程

`MyApplication.onCreate` → `MultiDex.install` → `ModuleServiceTask`（注册跨模块服务）→ `XGPushTask`（TPNS）→ 设置单例 → `super.onCreate`。

## 其他

- 推送：腾讯 TPNS（`MyXGPushReceiver`、`XGPushTask`、`AppServiceImp.addXGPushNotifyCallback`）。
- 路由/网络/数据库的常量分散在 `common` 各处，改动时需同步调用方。
