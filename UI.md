## UI
We use the `ExpandableListView` to display the data that is grouped by 'ListId'. This provides us the two levels of list view.
The xml layout of the `MainActivity` class
### MainActivity.xml
```Kotlin
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <ExpandableListView
        android:id="@+id/expandableListView"
        android:layout_height="match_parent"
        android:layout_width="match_parent"
        android:indicatorLeft="?android:attr/expandableListPreferredItemIndicatorLeft"
        android:divider="@android:color/darker_gray"
        android:dividerHeight="0.5dp" />
</androidx.constraintlayout.widget.ConstraintLayout>
```

### CustomExpandableListAdapter
We have to implement the CustomExpandableListAdapter adapter in order to populate the list
```Kotlin
class CustomExpandableListAdapter(var context:Context, var listTitles: List<Int>, val listDetails:
    Map<Int, List<HiringInfo>>): BaseExpandableListAdapter() {
    override fun getGroup(groupPosition: Int): Any {
        return listTitles[groupPosition]
    }

    override fun isChildSelectable(groupPosition: Int, childPosition: Int): Boolean {
        return true
    }

    override fun hasStableIds(): Boolean {
        return false
    }

    override fun getGroupView(
        groupPosition: Int,
        isExpanded: Boolean,
        convertView: View?,
        parent: ViewGroup?
    ): View {
        var convertView = convertView
        val listTitle = getGroup(groupPosition) as Int
        if (convertView == null) {
            val layoutInflater =
            this.context.getSystemService(Context.LAYOUT_INFLATER_SERVICE) as LayoutInflater
            convertView = layoutInflater.inflate(R.layout.list_group, null)
        }
        val listTitleTextView = convertView!!.findViewById<TextView>(R.id.listTitle)
        listTitleTextView.setTypeface(null, Typeface.BOLD)
        listTitleTextView.text = "List id:$listTitle"
        return convertView
    }

    override fun getChildrenCount(groupPosition: Int): Int {
        return listDetails[listTitles[groupPosition]]?.size ?: 0
    }

    override fun getChild(groupPosition: Int, childPosition: Int): Any {
        return listDetails[listTitles[groupPosition]]!![childPosition]
    }

    override fun getGroupId(groupPosition: Int): Long {
        return groupPosition.toLong()
    }

    override fun getChildView(
        groupPosition: Int,
        childPosition: Int,
        isLastChild: Boolean,
        convertView: View?,
        parent: ViewGroup?
    ): View {
        var convertView = convertView
        val hiringInfo = getChild(groupPosition,childPosition) as HiringInfo
        if(convertView == null){
            val layoutInflater = context.getSystemService(Context.LAYOUT_INFLATER_SERVICE) as LayoutInflater
            convertView = layoutInflater.inflate(R.layout.list_item,null)
        }
        val nameTextView = convertView!!.findViewById<TextView>(R.id.expandedListItem1)
        nameTextView?.text = "Name: ${hiringInfo.name}"
        val idTextView = convertView.findViewById<TextView>(R.id.expandedListItem2)
        idTextView?.text = "Id: ${hiringInfo.id}"
        return convertView
    }

    override fun getChildId(groupPosition: Int, childPosition: Int): Long {
        return childPosition.toLong()
    }

    override fun getGroupCount(): Int {
        return listTitles.size
    }

}
```


### `MainActivity`
Here the main activity is kept as simple and short as possible. 
```Kotlin
class MainActivity : AppCompatActivity() {

    lateinit var expandableListView: ExpandableListView
    lateinit var customExpandableListAdapter: CustomExpandableListAdapter

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        expandableListView = findViewById(R.id.expandableListView)
        val viewModel = ViewModelProvider(this).get(HiringInfoViewModel::class.java)
        viewModel.fetchData()
        viewModel.getHiringInfoData().observe(this, Observer {
            // update UI
            customExpandableListAdapter = CustomExpandableListAdapter(this, it.keys.toList(), it)
            expandableListView.setAdapter(customExpandableListAdapter)

        })
    }
}
```
 