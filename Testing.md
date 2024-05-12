# Тестирование

---

Тестирование нужно для того, чтобы сразу (пред-продакшен версию) проверить
на возможные ситуации работы программы. Это делается для того, чтобы в
какой-то крайней ситуации программа не дала сбой.

Основные методы используемые в Unit тестировании начинаются на
`Assertions.assert` а дальше то, что вам нужно проверить. Будь то
исключение или вывод определенной инфы.

Когда пишутся методы тестов не трудно заметить как часто приходится
писать `Assertions`. Его можно убрать нажав на alt+enter посредством
чего сделать static import. И теперь можно использовать статические
методы класса `Assertions` без его указания.

В тестировании принято называть тестируемые объекты специальными
названиями, это не обязательно, но желательно.

По концепции, изложенной в книге xUnit Patterns от Gerard
Meszaros, тестируемые объекты должны называться акронимом
OUT (object under test). Аналогично этому акрониму используются
CUT (class), SUT (system), MUT (method) и т. д.

В зависимости `spring-boot-starter-test` уже включены и 
`JUnit` и `Mockito` поэтому добавлять их отдельно нет 
необходимости.




---

Maximum code for testing

```java

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
public class AnimalAvatarServiceTest {


    @Mock
    private AnimalAvatarRepository animalAvatarRepository;

    @Mock
    private AnimalsService animalsService;

    @InjectMocks
    private AnimalAvatarService out;

    @BeforeEach
    public void initOut() {
        out = new AnimalAvatarService(
                animalsService,
                animalAvatarRepository
        );  
    }


}

```


