## Data Repository
Here we are going to take a look at the data repository module which is responsible for the performing the network operation, fetching the data and loading it into appropriate data classes. We make use of the beloved retrofit, okHttp and RxJava. The definition and building of these objects is done through Dependency Injection.

### Data model
```Kotlin
data class HiringInfo(var id:Int, var listId: Int, var name:String?)
```

### Retrofit Api Interface
```Kotlin
interface HiringApi {
    @GET("hiring.json")
    fun getHiringInfo(): Observable<List<HiringInfo>>
}
```

### usage to fetch data.
```Kotlin

val hiringApi = getDIInstance<HiringApi>()

hiringApi.getHiringInfo()
            .distinctUntilChanged()
            .toFlowable(BackpressureStrategy.LATEST)
            .subscribeOn(Schedulers.io())
            .observeOn(AndroidSchedulers.mainThread())
            .subscribe()  
```

