测试方法一/*第一种方式：@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT) +@LocalServerPort+testRestTemplate*/
`import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.test.context.junit4.SpringRunner;
import org.springframework.test.web.servlet.MockMvc;

import static org.hamcrest.CoreMatchers.containsString;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultHandlers.print;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.content;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@RunWith(SpringRunner.class)
/*@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)*/
/*第一种方式：@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT) +@LocalServerPort+testRestTemplate*/
/*@AutoConfigureMockMvc*/
/*@WebMvcTest(RedisTestController.class)*/
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public class JunitTest {

    @Autowired
    private BossService bossService;

    @Autowired
    private StringRedisTemplate stringRedisTemplate;

    @Autowired
    private TestRestTemplate testRestTemplate;

/*    @Autowired
    private MockMvc mockMvc;*/

    @Tangoport
    private String port;

    private String baseUrl = "http://localhost:";


    @Test
    public void testRedisTestController(){
        boolean hello = testRestTemplate.getForEntity(baseUrl + port, String.class).getBody().contains("hello");
        System.out.println(testRestTemplate.getForEntity(baseUrl + port+"/hello", String.class).getBody());
        System.out.println("hello_______________________======"+hello);
    }
}`

