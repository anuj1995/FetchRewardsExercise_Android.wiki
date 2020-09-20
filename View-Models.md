## View Models (Business Layer)
The ViewModel class is designed to store and manage UI-related data in a lifecycle conscious way. 
The ViewModel class allows data to survive configuration changes such as screen rotations.
We implement the view model in the following way
```Kotlin
class HiringInfoViewModel():ViewModel() {

    private val hiringInfoData: MutableLiveData<Map<Int, List<HiringInfo>>> = MutableLiveData()
    private lateinit var hiringApi: HiringApi

    @TestOnly
    constructor(hiringApi: HiringApi) : this() {
        this.hiringApi = hiringApi
    }

    fun fetchData(){
        if(!this::hiringApi.isInitialized) hiringApi = getDIInstance()

        hiringApi.getHiringInfo()
            .distinctUntilChanged()
            .toFlowable(BackpressureStrategy.LATEST)
            .subscribeOn(Schedulers.io())
            .observeOn(AndroidSchedulers.mainThread())
            .map {
                // filter out the null or blank
                it.filter { !(  it.name.isNullOrBlank() ) }
                    // group by listId and sort the map
                    .groupBy { it.listId }.toSortedMap()
                    // sort each list by it name lexicographically
                    .map {
                        val x = it.value.sortedWith(AlphanumComparator())
                        Pair(it.key, x)
                    }.associateBy ({it.first},{it.second})
            }.subscribeBy(
                onError = { Log.d("fetchData ViewModel","on Error"); it.printStackTrace()} ,
                onNext = { hiringInfoData.value = it ; println(it)},
                onComplete = {Log.d("fetchData ViewModel","on complete") })
            .addTo(CompositeDisposable())
    }

    fun getHiringInfoData() = this.hiringInfoData
}
```
The live data `hiringInfoData` object is observed by the UI (Activity/Fragments)
Its value is set by calling the retrofit instance and then performing some transformation on the data(as mentioned in the requirements) 
The constructor is only used for testing purposes. 