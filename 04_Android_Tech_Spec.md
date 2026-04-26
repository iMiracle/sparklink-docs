# Sparklink Android 技术开发文档

## 1. 技术栈

### 1.1 核心技术选型

| 类别 | 技术选型 | 版本 | 说明 |
|------|---------|------|------|
| 开发语言 | Kotlin | 2.0.21 | 现代Android开发语言 |
| UI框架 | Jetpack Compose | BOM 2024.09.00 | 声明式UI |
| 架构 | MVVM + Clean Architecture | - | 分层架构 |
| DI框架 | Hilt | 2.51 | 依赖注入 |
| 网络 | Retrofit + OkHttp | 2.9.0 / 4.12.0 | HTTP客户端 |
| 本地数据库 | Room | 2.6.1 | SQLite ORM |
| 加密存储 | EncryptedSharedPreferences | 1.1.0-alpha06 | 安全存储 |
| 状态管理 | StateFlow + Compose State | - | 响应式状态 |
| 协程 | Kotlin Coroutines | 1.8.0 | 异步处理 |
| JSON | Kotlinx Serialization | 1.6.0 | JSON解析 |
| Protobuf | Protobuf-javalite | 3.25.0 | 高效序列化 |

### 1.2 VPN核心技术

| 类别 | 技术选型 | 说明 |
|------|---------|------|------|
| VPN框架 | Android VpnService | 原生VPN框架 |
| WireGuard协议 | wireguard-android | Go实现Android端 |
| V2Ray协议 | xray-core (Android) | 复杂环境混淆 |
| OpenVPN | openvpn-android | 备用协议 |

### 1.3 广告与统计

| 类别 | 技术选型 | 说明 |
|------|---------|------|------|
| 广告聚合 | AppLovin MAX | 主广告平台 |
| 广告备用 | Google AdMob | 备用平台 |
| 统计 | Firebase Analytics | 事件统计 |
| 推送 | Firebase Cloud Messaging | 消息推送 |

---

## 2. 模块架构

### 2.1 模块划分

```
Sparklink/
├── app/                          # 主模块
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/lambda/sparklink/
│       └── res/
├── core/                         # 核心模块
│   ├── vpn/                    # VPN核心
│   │   ├── VpnService.kt      # VPN服务
│   │   ├── VpnController.kt  # VPN控制
│   │   ├── WireGuardImpl.kt # WireGuard实现
│   │   ├── V2RayImpl.kt   # V2Ray实现
│   │   └── OpenVpnImpl.kt  # OpenVPN实现
│   └── security/              # 安全模块
│       ├── KillSwitch.kt     # 断网保护
│       └── SplitTunneling.kt # 分应用代理
├── data/                        # 数据层
│   ├── repository/           # 仓库实现
│   │   ├── UserRepositoryImpl.kt
│   │   ├── NodeRepositoryImpl.kt
│   │   └── AdRepositoryImpl.kt
│   ├── remote/               # 远程API
│   │   ├── ApiClient.kt
│   │   ├── ApiService.kt
│   │   └── dto/
│   └── local/                # 本地数据库
│       ├── AppDatabase.kt
│       ├── dao/
│       └── entity/
├── domain/                     # 领域层
│   ├── model/               # 领域模型
│   │   ├── User.kt
│   │   ├── Node.kt
│   │   └── Subscription.kt
│   ├── repository/           # 仓库接口
│   │   ├── UserRepository.kt
│   │   ├── NodeRepository.kt
│   │   └── AdRepository.kt
│   └── usecase/             # 用例
│       ├── ConnectVpnUseCase.kt
│       ├── GetNodesUseCase.kt
│       └── ClaimRewardUseCase.kt
├── ui/                        # UI层
│   ├── home/               # 首页
│   ├── servers/            # 节点列表
│   ├── settings/          # 设置页
│   ├── rewards/          # 激励中心
│   ├── subscription/      # 订阅页
│   └── components/         # 公共组件
├── common/                   # 公共组件
│   ├── components/        # 复用组件
│   ├── theme/           # 主题配置
│   └── utils/          # 工具类
└── di/                     # DI模块
    ├── AppModule.kt
    ├── NetworkModule.kt
    └── DatabaseModule.kt
```

### 2.2 Clean Architecture 分层

```
┌─────────────────────────────────────────────┐
│              UI Layer (View)                 │
│   Composables + ViewModels               │
├─────────────────────────────────────────────┤
│           Domain Layer (UseCase)              │
│   Business Logic                         │
├─────────────────────────────────────────────┤
│           Data Layer (Repository)           │
│   Repository Impl + Data Sources       │
├─────────────────────────────────────────────┤
│           Data Sources                │
│   Remote API + Local DB              │
└─────────────────────────────────────────────┘
```

---

## 3. 核心功能实现

### 3.1 VPN服务实现

#### 3.1.1 VpnService 核心类

```kotlin
// VpnService.kt
class SparkVpnService : VpnService() {

    private var vpnInterface: ParcelFileDescriptor? = null
    private var isRunning = false

    override fun onCreate() {
        super.onCreate()
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        when (intent?.action) {
            ACTION_CONNECT -> startVpn()
            ACTION_DISCONNECT -> stopVpn()
        }
        return START_STICKY
    }

    private fun startVpn() {
        // 1. 构建VPN配置
        val builder = Builder()
            .setSession("Sparklink")
            .addAddress("10.0.0.2", 32)
            .addRoute("0.0.0.0", 0)
            .addDnsServer("8.8.8.8")
            .setMtu(1500)

        // 2. 设置Kill Switch
        if (prefs.killSwitchEnabled) {
            builder.allowBypass(false)  // 阻断非隧道流量
        }

        // 3. 设置分应用代理
        if (prefs.splitTunnelingEnabled) {
            setupSplitTunneling(builder)
        }

        // 4. 建立VPN接口
        vpnInterface = builder.establish()
        isRunning = true
    }

    override fun onDestroy() {
        stopVpn()
        super.onDestroy()
    }

    companion object {
        const val ACTION_CONNECT = "com.sparklink.action.CONNECT"
        const val ACTION_DISCONNECT = "com.sparklink.action.DISCONNECT"
    }
}
```

#### 3.1.2 VPN状态机

```kotlin
// VpnController.kt
sealed class VpnState {
    object Idle : VpnState()
    object Connecting : VpnState()
    data class Connected(val server: Node) : VpnState()
    object Reconnecting : VpnState()
    object Disconnecting : VpnState()
    data class Error(val message: String) : VpnState()
}

class VpnController(
    private val wireGuardImpl: WireGuardImpl,
    private val v2RayImpl: V2RayImpl,
    private val openVpnImpl: OpenVpnImpl
) {
    private val _state = MutableStateFlow<VpnState>(VpnState.Idle)
    val state: StateFlow<VpnState> = _state.asStateFlow()

    suspend fun connect(node: Node): Result<Unit> {
        _state.value = VpnState.Connecting

        return try {
            when (node.protocol) {
                "wireguard" -> wireGuardImpl.connect(node)
                "v2ray" -> v2RayImpl.connect(node)
                "openvpn" -> openVpnImpl.connect(node)
            }.also {
                _state.value = VpnState.Connected(node)
            }
        } catch (e: Exception) {
            // 自动切换协议重试
            retryWithAlternateProtocol(node)
        }
    }

    private suspend fun retryWithAlternateProtocol(node: Node) {
        val protocols = listOf("wireguard", "v2ray", "openvpn")
            .filter { it != node.protocol }

        for (protocol in protocols) {
            try {
                val altNode = node.copy(protocol = protocol)
                connect(altNode)
                return
            } catch (e: Exception) {
                continue
            }
        }

        _state.value = VpnState.Error("连接失败")
    }
}
```

### 3.2 多协议实现

#### 3.2.1 WireGuard实现

```kotlin
// WireGuardImpl.kt
class WireGuardImpl(
    private val context: Context,
    private val wgQuick:WgQuick
) : VpnProtocol {

    override suspend fun connect(node: Node): Result<Unit> {
        // 1. 生成WireGuard配置
        val config = buildWireGuardConfig(node)

        // 2. 加载配置
        wgQuick.load(config)

        // 3. 启动连接
        wgQuick.bringUp()

        // 4. 等待连接成功
        return if (wgQuick.isRunning) {
            Result.success(Unit)
        } else {
            Result.failure(Exception("WireGuard连接失败"))
        }
    }

    private fun buildWireGuardConfig(node: Node): String {
        return """
            [Interface]
            Address = 10.0.0.2/32
            PrivateKey = ${node.privateKey}
            DNS = 8.8.8.8

            [Peer]
            PublicKey = ${node.publicKey}
            Endpoint = ${node.host}:${node.port}
            AllowedIPs = 0.0.0.0/0
            PersistentKeepalive = 25
        """.trimIndent()
    }

    override suspend fun disconnect() {
        wgQuick.tearDown()
    }

    override fun isRunning(): Boolean = wgQuick.isRunning
}
```

#### 3.2.2 V2Ray实现

```kotlin
// V2RayImpl.kt
class V2RayImpl(
    private val xrayCore: XrayCore
) : VpnProtocol {

    override suspend fun connect(node: Node): Result<Unit> {
        // 1. 生成V2Ray配置 (VMess/VLESS)
        val config = buildV2RayConfig(node)

        // 2. 启动V2Ray
        xrayCore.start(config)

        return if (xrayCore.isRunning()) {
            Result.success(Unit)
        } else {
            Result.failure(Exception("V2Ray连接失败"))
        }
    }

    private fun buildV2RayConfig(node: Node): Config {
        // VMess配置
        return Config(
            log = LogConfig(level = "warning"),
            policy = PolicyConfig(level = 0, handshake = 30, connIdle = 300),
            inbound = InboundConfig(
                listen = "127.0.0.1",
                port = 10808,
                protocol = "socks",
                settings = SocksInboundSettings(auth = "noauth")
            ),
            outbound = OutboundConfig(
                protocol = "vmess",
                settings = VmessOutboundSettings(
                    vnext = listOf(
                        VnextConfig(
                            address = node.host,
                            port = node.port,
                            users = listOf(VnextUser(id = node.uuid, alterId = 0))
                        )
                    )
                )
            )
        )
    }

    override suspend fun disconnect() {
        xrayCore.stop()
    }

    override fun isRunning(): Boolean = xrayCore.isRunning()
}
```

### 3.3 Kill Switch实现

```kotlin
// KillSwitch.kt
class KillSwitchManager(
    private val prefs: SharedPreferences
) {
    fun isEnabled(): Boolean = prefs.getBoolean(KEY_KILL_SWITCH, false)

    fun enable() {
        prefs.edit().putBoolean(KEY_KILL_SWITCH, true).apply()
    }

    fun disable() {
        prefs.edit().putBoolean(KEY_KILL_SWITCH, false).apply()
    }

    // 应用到VpnService
    fun applyToBuilder(builder: Builder): Builder {
        return if (isEnabled()) {
            builder.allowBypass(false)  // 阻断所有非VPN流量
        } else {
            builder.allowBypass(true)
        }
    }
}
```

### 3.4 分应用代理实现

```kotlin
// SplitTunneling.kt
class SplitTunnelingManager(
    private val context: Context
) {
    private val prefs = context.getSharedPreferences("split_tunneling", MODE_PRIVATE)

    fun getMode(): SplitTunnelingMode {
        val mode = prefs.getString(KEY_MODE, "global")!!
        return SplitTunnelingMode.valueOf(mode.uppercase())
    }

    fun setMode(mode: SplitTunnelingMode) {
        prefs.edit().putString(KEY_MODE, mode.name.lowercase()).apply()
    }

    fun getAllowedApps(): Set<String> {
        return prefs.getStringSet(KEY_ALLOWED_APPS, emptySet()) ?: emptySet()
    }

    fun getDisallowedApps(): Set<String> {
        return prefs.getStringSet(KEY_DISALLOWED_APPS, emptySet()) ?: emptySet()
    }

    fun addAllowedApp(packageName: String) {
        val apps = getAllowedApps().toMutableSet()
        apps.add(packageName)
        prefs.edit().putStringSet(KEY_ALLOWED_APPS, apps).apply()
    }

    fun removeAllowedApp(packageName: String) {
        val apps = getAllowedApps().toMutableSet()
        apps.remove(packageName)
        prefs.edit().putStringSet(KEY_ALLOWED_APPS, apps).apply()
    }

    // 应用到VpnService
    fun applyToBuilder(builder: Builder, mode: SplitTunnelingMode): Builder {
        return when (mode) {
            SplitTunnelingMode.GLOBAL -> builder
            SplitTunnelingMode.SMART -> {
                // 国内App绕过代理
                val disallowedApps = getDefaultChineseApps()
                builder.addDisallowedApps(*disallowedApps.toTypedArray())
            }
            SplitTunnelingMode.CUSTOM -> {
                val allowedApps = getAllowedApps()
                if (allowedApps.isNotEmpty()) {
                    builder.addAllowedApps(*allowedApps.toTypedArray())
                }
                builder
            }
        }
    }

    private fun getDefaultChineseApps(): List<String> {
        return listOf(
            "com.tencent.mm",      // 微信
            "com.taobao.taobao",    // 淘宝
            "com.alipay",          // 支付宝
            "com.sankuai.meituan", // 美团
            "com.dianping.v1",    // 大众点评
            "cn.12306",          // 12306
            "com.baidu.BaiduMap"  // 百度地图
        )
    }
}

enum class SplitTunnelingMode {
    GLOBAL,   // 全局代理
    SMART,   // 智能模式
    CUSTOM   // 自定义
}
```

---

## 4. 广告平台扩展性

### 4.1 广告平台接口

```kotlin
// AdPlatform.kt
interface AdPlatform {
    fun initialize(context: Context)
    fun loadRewardedVideo()
    fun showRewardedVideo(activity: Activity, callback: AdCallback)
    fun isAvailable(): Boolean
    fun getPlatformName(): String
}

interface AdCallback {
    fun onAdLoaded()
    fun onAdFailedToLoad(error: String)
    fun onAdShown()
    fun onAdRewardEarned(reward: AdReward)
    fun onAdClosed()
}
```

### 4.2 AppLovin适配器

```kotlin
// AppLovinAdapter.kt
class AppLovinAdapter(
    private val sdkKey: String
) : AdPlatform {

    private lateinit var maxAdView: MaxRewardedAd
    private var callback: AdCallback? = null

    override fun initialize(context: Context) {
        MaxAdSdk.getInstance().initialize(context, sdkKey)
    }

    override fun loadRewardedVideo() {
        maxAdView = MaxRewardedAd.getInstance(AD_UNIT_ID, activity)
        maxAdView.setListener(object : MaxAdListener {
            override fun onAdLoaded(ad: MaxAd) {
                callback?.onAdLoaded()
            }

            override fun onAdLoadFailed(error: MaxError) {
                callback?.onAdFailedToLoad(error.message)
            }

            override fun onAdDisplayed(ad: MaxAd) {
                callback?.onAdShown()
            }

            override fun onUserEarnedReward(
                ad: MaxAd,
                reward: MaxReward
            ) {
                callback?.onAdRewardEarned(
                    AdReward(
                        platform = "AppLovin",
                        amount = reward.amount,
                        currency = reward.currency
                    )
                )
            }

            override fun onAdHidden(ad: MaxAd) {
                callback?.onAdClosed()
            }
        })

        maxAdView.loadAd()
    }

    override fun showRewardedVideo(activity: Activity, callback: AdCallback) {
        this.callback = callback
        if (maxAdView.isReady) {
            maxAdView.showAd()
        }
    }

    override fun isAvailable(): Boolean = ::maxAdView.isInitialized && maxAdView.isReady

    override fun getPlatformName(): String = "AppLovin"
}
```

### 4.3 AdMob适配器

```kotlin
// AdMobAdapter.kt
class AdMobAdapter(
    private val appId: String
) : AdPlatform {

    private lateinit var rewardedAd: RewardedAd
    private var callback: AdCallback? = null
    private var activity: Activity? = null

    override fun initialize(context: Context) {
        MobileAds.initialize(context) {
            loadRewardedVideo()
        }
    }

    override fun loadRewardedVideo() {
        val request = RewardedAdLoadAdRequest.Builder()
            .build()

        RewardedAd.load(
            context,
            AD_UNIT_ID,
            request,
            object : RewardedAdLoadCallback() {
                override fun onAdLoaded(ad: RewardedAd) {
                    rewardedAd = ad
                    callback?.onAdLoaded()
                }

                override fun onAdFailedToLoad(error: LoadAdError) {
                    callback?.onAdFailedToLoad(error.message)
                }
            }
        )
    }

    override fun showRewardedVideo(activity: Activity, callback: AdCallback) {
        this.activity = activity
        this.callback = callback

        rewardedAd.show(activity) { reward ->
            callback.onAdRewardEarned(
                AdReward(
                    platform = "AdMob",
                    amount = reward.amount,
                    currency = reward.type
                )
            )
        }
    }

    override fun isAvailable(): Boolean = ::rewardedAd.isInitialized

    override fun getPlatformName(): String = "AdMob"
}
```

### 4.4 广告聚合管理器

```kotlin
// AdMediatorManager.kt
class AdMediatorManager(
    private val platforms: List<AdPlatform>,
    private val callback: AdCallback
) {
    private var currentPlatform: AdPlatform? = null

    init {
        platforms.forEach { it.initialize(ContextProvider.context) }
    }

    fun loadAd() {
        // 按优先级加载
        platforms.firstOrNull { it.isAvailable() }?.let {
            currentPlatform = it
            it.loadRewardedVideo()
        } ?: callback.onAdFailedToLoad("No ad platform available")
    }

    fun showAd(activity: Activity) {
        currentPlatform?.showRewardedVideo(activity, callback)
            ?: callback.onAdFailedToLoad("No ad loaded")
    }

    // 回调转发
    private val callbackWrapper = object : AdCallback {
        override fun onAdLoaded() = callback.onAdLoaded()
        override fun onAdFailedToLoad(error: String) = callback.onAdFailedToLoad(error)
        override fun onAdShown() = callback.onAdShown()
        override fun onAdRewardEarned(reward: AdReward) = callback.onAdRewardEarned(reward)
        override fun onAdClosed() = callback.onAdClosed()
    }
}
```

---

## 5. 安全模块

### 5.1 SSL证书锁定

```kotlin
// CertificatePinning.kt
class CertificatePinningInterceptor : OkHttpInterceptor {

    private val pinnedHosts = mapOf(
        "api.sparklink.app" to listOf(
            "sha256/BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB="
        )
    )

    override fun intercept(chain: Interceptor.Chain): Response {
        val request = chain.request()
        val host = request.url.host

        if (pinnedHosts.containsKey(host)) {
            val certificateChainChainValidator = CertificateChainChainValidator { _, _ ->
                true // 自定义验证逻辑
            }
            // 使用已知证书固定
        }

        return chain.proceed(request)
    }
}
```

### 5.2 App签名校验

```kotlin
// SignatureVerify.kt
class SignatureVerify {

    fun verifySignature(context: Context): Boolean {
        val packageInfo = context.packageManager.getPackageInfo(
            context.packageName,
            PackageManager.GET_SIGNATURES
        )

        val signatures = packageInfo.signatures
        val bytes = signatures[0].toByteArray()
        val hash = MessageDigest.getInstance("SHA-256").digest(bytes)

        return hash.contentEquals(EXPECTED_SIGNATURE)
    }

    companion object {
        private val EXPECTED_SIGNATURE = "..." // 正确的SHA-256
    }
}
```

### 5.3 混淆配置

```kotlin
// build.gradle.kts
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}

// proguard-rules.pro
# 保持VPN协议
-keep class com.wireguard.** { *; }
-keep class com.xray.** { *; }

# 保持广告SDK
-keep class com.applovin.** { *; }
-keep class com.google.android.gms.** { *; }

# 保持数据模型
-keep class com.lambda.sparklink.domain.model.** { *; }
-keepclassmembers class * {
    @com.google.gson.annotations.SerializedName <fields>;
}
```

---

## 6. 加密存储

### 6.1 EncryptedSharedPreferences

```kotlin
// SecurityStorage.kt
class SecurityStorage(context: Context) {

    private val masterKey = MasterKey.Builder(context)
        .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
        .build()

    private val encryptedPrefs = EncryptedSharedPreferences.create(
        context,
        "sparklink_secure",
        masterKey,
        EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
        EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
    )

    // 存储用户敏感数据
    fun saveUserToken(token: String) {
        encryptedPrefs.edit().putString(KEY_USER_TOKEN, token).apply()
    }

    fun getUserToken(): String? {
        return encryptedPrefs.getString(KEY_USER_TOKEN, null)
    }

    fun saveExpireTime(time: Long) {
        encryptedPrefs.edit().putLong(KEY_EXPIRE_TIME, time).apply()
    }

    fun getExpireTime(): Long {
        return encryptedPrefs.getLong(KEY_EXPIRE_TIME, 0)
    }

    fun clear() {
        encryptedPrefs.edit().clear().apply()
    }

    companion object {
        private const val KEY_USER_TOKEN = "user_token"
        private const val KEY_EXPIRE_TIME = "expire_time"
    }
}
```

---

## 7. API对接

### 7.1 Retrofit配置

```kotlin
// ApiClient.kt
class ApiClient(
    private val baseUrl: String,
    private val securityStorage: SecurityStorage
) {

    private val okHttpClient = OkHttpClient.Builder()
        .addInterceptor { chain ->
            val original = chain.request()
            val token = securityStorage.getUserToken()

            val request = original.newBuilder()
                .header("Content-Type", "application/json")
                .header("Accept", "application/json")
                .apply {
                    token?.let { header("Authorization", "Bearer $it") }
                }
                .method(original.method, original.body)
                .build()

            chain.proceed(request)
        }
        .addInterceptor(CertificatePinningInterceptor())
        .connectTimeout(30, TimeUnit.SECONDS)
        .readTimeout(30, TimeUnit.SECONDS)
        .writeTimeout(30, TimeUnit.SECONDS)
        .build()

    private val retrofit = Retrofit.Builder()
        .baseUrl(baseUrl)
        .client(okHttpClient)
        .addConverterFactory(Json.asConverterFactory("application/json".toMediaType()))
        .build()

    fun <T> create(service: Class<T>): T = retrofit.create(service)
}
```

### 7.2 API服务定义

```kotlin
// ApiService.kt
interface ApiService {

    @GET("/api/v1/nodes/list")
    suspend fun getNodes(
        @Query("protocol") protocol: String? = null,
        @Query("type") type: String? = null,
        @Query("region") region: String? = null
    ): Response<List<Node>>

    @GET("/api/v1/nodes/{id}")
    suspend fun getNode(@Path("id") id: Int): Response<Node>

    @GET("/api/v1/rewards/credits")
    suspend fun getCredits(): Response<CreditsInfo>

    @POST("/api/v1/rewards/video")
    suspend fun claimVideoReward(@Body request: AdRewardRequest): Response<Unit>

    @POST("/api/v1/rewards/daily")
    suspend fun dailyCheckin(): Response<Unit>

    @GET("/api/v1/subscription/plans")
    suspend fun getPlans(): Response<List<Plan>>

    @GET("/api/v1/user/profile")
    suspend fun getProfile(): Response<UserProfile>
}
```

---

## 8. 数据本地化

### 8.1 Room数据库

```kotlin
// AppDatabase.kt
@Database(
    entities = [
        NodeEntity::class,
        FavoriteEntity::class,
        TrafficLogEntity::class
    ],
    version = 1,
    exportSchema = false
)
abstract class AppDatabase : RoomDatabase() {
    abstract fun nodeDao(): NodeDao
    abstract fun favoriteDao(): FavoriteDao
    abstract fun trafficDao(): TrafficDao
}
```

### 8.2 Node实体

```kotlin
@Entity(tableName = "nodes")
data class NodeEntity(
    @PrimaryKey val id: Int,
    val name: String,
    val country: String,
    val city: String,
    val protocol: String,
    val nodeType: String,
    val host: String,
    val port: Int,
    val publicKey: String?,
    val latency: Int,
    val load: Int,
    val status: String,
    val updatedAt: Long
)

@Dao
interface NodeDao {
    @Query("SELECT * FROM nodes WHERE protocol = :protocol")
    suspend fun getByProtocol(protocol: String): List<NodeEntity>

    @Query("SELECT * FROM nodes WHERE nodeType = :type")
    suspend fun getByType(type: String): List<NodeEntity>

    @Query("SELECT * FROM nodes ORDER BY latency ASC LIMIT :limit")
    suspend fun getTopByLatency(limit: Int): List<NodeEntity>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertAll(nodes: List<NodeEntity>)

    @Query("DELETE FROM nodes")
    suspend fun deleteAll()
}
```

---

## 9. MVP开发阶段

### 9.1 版本任务分配

| 版本 | 周期 | 任务 |
|------|------|------|
| v1.0 MVP | Week 1-3 | 基础连接+节点列表+激励视频 |
| v1.1 正式 | Week 4-6 | VIP系统+多协议+Kill Switch |
| v1.2 完善 | Week 7-8 | 流量统计+测速+主题切换 |

### 9.2 MVP任务清单

- [ ] 项目初始化 + Gradle配置
- [ ] 主题系统 + 颜色/字体
- [ ] 首页 + 连接按钮
- [ ] 节点列表 + 筛选
- [ ] 激励视频广告接入
- [ ] VPN基础连接
- [ ] 设置页 + 协议选择
- [ ] 用户登录/注册
- [ ] API对接

### 9.3 后续版本任务

- [ ] Kill Switch功能
- [ ] 分应用代理
- [ ] 订阅系统
- [ ] 流量统计
- [ ] 测速工具
- [ ] 诊断工具
- [ ] 深色/浅色主题
- [ ] 每日签到
- [ ] FCM推送
- [ ] 性能优化

---

## 10. 附录

### 10.1 权限配置

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_SPECIAL_USE" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<uses-permission android:name="android.permission.QUERY_ALL_PACKAGES" />
```

### 10.2 组件依赖

```kotlin
// build.gradle.kts
dependencies {
    // Core
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.lifecycle.runtime.ktx)
    implementation(libs.androidx.activity.compose)

    // Compose
    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.androidx.ui)
    implementation(libs.androidx.ui.graphics)
    implementation(libs.androidx.material3)
    implementation(libs.androidx.navigation.compose)

    // Hilt
    implementation(libs.hilt.android)
    kapt(libs.hilt.compiler)

    // Network
    implementation(libs.retrofit)
    implementation(libs.okhttp)
    implementation(libs.kotlinx.serialization)

    // Database
    implementation(libs.room)

    // Security
    implementation(libs.security.crypto)
}
```

### 10.3 AndroidManifest配置

```xml
<application
    android:name=".SparklinkApp"
    android:allowBackup="true"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:supportsRtl="true"
    android:theme="@style/Theme.Sparklink">

    <activity
        android:name=".MainActivity"
        android:exported="true"
        android:theme="@style/Theme.Sparklink">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>

    <service
        android:name=".core.vpn.SparkVpnService"
        android:permission="android.permission.BIND_VPN_SERVICE"
        android:exported="false">
        <intent-filter>
            <action android:name="android.net.VpnService" />
        </intent-filter>
    </service>

</application>
```

---

*文档版本：v1.0*
*最后更新：2024-xx-xx*