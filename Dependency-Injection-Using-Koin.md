## Dependency Injection Using Koin
We use dependency injection to define the necessary classes so that they can be injected into the application. We start the Koin container at the start of the spplication.  
### Installation
`implementation 'org.koin:koin-android:2.0.1'` <br />
`testImplementation 'org.koin:koin-test:2.0.1'`
### Network Module
This function provides the necessary definitions the network related dependencies
```Kotlin
fun getNetworkModule(): Module {

    fun provideOkhttpClient(context: Context): OkHttpClient {
        return OkHttpClient.Builder()
            .cache(Cache(File(context.cacheDir, "http"), 10 * 1024 * 1024L))
            .connectTimeout(2, TimeUnit.SECONDS)
            .readTimeout(30, TimeUnit.SECONDS)
            .writeTimeout(10, TimeUnit.SECONDS)
            .retryOnConnectionFailure(true)
            //.addNetworkInterceptor(get())
            .build()
    }

    fun provideRetrofit(client: OkHttpClient, gson: Gson) : Retrofit {
        return Retrofit.Builder()
            .baseUrl("https://fetch-hiring.s3.amazonaws.com/")
            .client(client)
            .addConverterFactory(ScalarsConverterFactory.create())
            .addConverterFactory(GsonConverterFactory.create(gson))
            .addCallAdapterFactory(RxJava2CallAdapterFactory.create())
            .build()

    }

    fun provideGson(): Gson {return GsonBuilder().create()}

    fun provideHiringApi(retrofit: Retrofit): HiringApi {
        return  retrofit.create(HiringApi::class.java)
    }

    val networkModule = module(createdAtStart = true) {

        // Gson instance creation
        single {provideGson() }

        // OkHtttpClient creation
        single{ provideOkhttpClient(androidContext()) }

        // Retrofit creation
        single{ provideRetrofit(get(), get()) }

        // Restapi creation
        single { provideHiringApi(get()) }

    }
    return networkModule
}
```

### Usage
Start the koin Container in the onStart() of the application

```Kotlin
class App : MultiDexApplication() {
    override fun onCreate() {
        super.onCreate()
        MultiDex.install(this)
        startKoin {
            androidContext(this@App)
            modules(listOf(getNetworkModule()))
        }
    }
}
```

Get the respective module with the help of an auxiliary function
``` Kotlin
/*auxiliary function that wraps Koin Component and gives out the desired instance*/
inline fun <reified T> getDIInstance(): T {
    return object : KoinComponent {
        val value: T by inject()
    }.value
}
```
Use it within the code like this
```Kotlin
val hiringApi = getDIInstance<HiringApi>()
```

  