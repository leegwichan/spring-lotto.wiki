

```kotlin
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
abstract class BaseControllerTest : AnnotationSpec() {

    @Autowired
    protected lateinit var ticketRepository: TicketRepository

    @Autowired
    protected lateinit var applicationContext: ApplicationContext

    override fun extensions(): List<Extension> {
        val databaseCleanerExtension = applicationContext.getBean(DatabaseCleanerExtension::class.java)
        return listOf(SpringExtension, RestAssuredExtension, databaseCleanerExtension)
    }
}

class DatabaseCleanerExtension(private val context: ApplicationContext) : TestCaseExtension {

    override suspend fun intercept(testCase: TestCase, execute: suspend (TestCase) -> TestResult): TestResult {
        val testResult = execute(testCase)
        cleanupDatabase()
        return testResult
    }

    // ...
}
```