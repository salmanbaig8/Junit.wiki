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