해당 오류는 applicationContext가 Spring에서 초기화되기 전에 extensions() 메서드에서 접근되기 때문입니다. 이 문제는 extensions()가 실행되는 시점이 Spring의 컨텍스트 초기화보다 앞서기 때문에 발생합니다.

```kotlin
class DatabaseCleanerExtension : TestCaseExtension {

    lateinit var context: ApplicationContext

    override suspend fun intercept(testCase: TestCase, execute: suspend (TestCase) -> TestResult): TestResult {
        val testResult = execute(testCase)
        cleanupDatabase()
        return testResult
    }

    private fun cleanupDatabase() {
        val entityManager = context.getBean(EntityManager::class.java)
        val transactionTemplate = context.getBean(TransactionTemplate::class.java)

        transactionTemplate.execute {
            entityManager.clear()
            disableReferentialIntegrity(entityManager)
            truncateAllTables(entityManager)
            enableReferentialIntegrity(entityManager)
        }
    }

    // ...
}

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
abstract class BaseControllerTest : AnnotationSpec() {

    @Autowired
    protected lateinit var ticketRepository: TicketRepository

    @Autowired
    protected lateinit var applicationContext: ApplicationContext

    private val databaseCleanerExtension = DatabaseCleanerExtension()

    override fun extensions(): List<Extension> {
        databaseCleanerExtension.context = applicationContext
        return listOf(SpringExtension, RestAssuredExtension, databaseCleanerExtension)
    }
}

/*
lateinit property applicationContext has not been initialized
kotlin.UninitializedPropertyAccessException: lateinit property applicationContext has not been initialized
	at lotto.controller.BaseControllerTest.getApplicationContext(BaseControllerTest.kt:18)
*/
```