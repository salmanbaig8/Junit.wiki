Welcome to the Junit wiki!

@RunWith(PowerMockRunner.class)
@PrepareForTest(Util.class)
@PowerMockIgnore({"javax.net.ssl.*", "javax.management.*"})
public class UtilTest {
}

import static org.junit.jupiter.api.Assertions.assertThrows;

Exception exception = assertThrows(CustomException.class, () -> {
    		  Util.getZone("100", map);
        });
        String expectedMessage = "Check the Mapping";
        String actualMessage = exception.getMessage();
        assertTrue(actualMessage.contains(expectedMessage));

#private method with param
impl mock= PowerMockito.spy(new impl(repo1, repo2));
PowerMockito.when(mock, PowerMockito.method(impl.class, "methodname", String.class))
        .withArguments(Mockito.anyString()).thenReturn(list);