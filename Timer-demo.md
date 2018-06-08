`class MainActivity : AppCompatActivity() {`

    `var timer: Timer? = null`
    `lateinit var timerTask: TimerTask`
    `internal val handler = Handler()`

    `override fun onCreate(savedInstanceState: Bundle?) {`
        `super.onCreate(savedInstanceState)`
        `setContentView(R.layout.activity_main)`

        `timer = Timer()`
        `initializeTimerTask()`
        `timer!!.schedule(timerTask, 0, 1000)`
    `}`


    `fun initializeTimerTask() {`
        `timerTask = object : TimerTask() {`
            `override fun run() {`
                `handler.post {`
                    `val calendar = Calendar.getInstance()`
                    `val simpleDateFormat = SimpleDateFormat("ss")`
                    `val strDate = simpleDateFormat.format(calendar.time)`

                    `textview.text = strDate`
                `}`
            `}`
        `}`
    `}`
`}`