1. [Статические импорты](#static)

2. [Создание и отправка запроса](#create_and_send_request)

3. [Спецификиция запроса](#reqeust_specification)<br>
	3.1 [Port](#port)<br>
	3.2 [Parameters](#parameters)<br>
	3.3 [Route parameters](#route_parameters)<br>
	3.4 [Headers](#headers)<br>
	3.5 [Cookies](#cookies)<br>
	3.6 [Body](#body)

4. [Глобальные значения](#global_values)<br>

5. [Валидация ответа](#response_validation)<br>
	5.1 [Status code validation](#status_code_validation)<br>
	5.2 [Status line validation](#status_line_validation)<br>
	5.3 [Cookies validation](#cookies_validation)<br>
	5.4 [Headers validation](#headers_validation)<br>
	5.5 [Body validation](#body_validation)<br>
	5.6 [Response time validation](#time_validation)<br>
	5.7 [Content type validation](#content_type_validation)<br>
	5.8 [Object mapping validation](#object_validation)<br>
	5.8 [Объединение валидаций](#combine_validation)<br>
	5.9 [Условная валидация](#condition_validation)<br>
	5.10 [Валидация по умолчанию](#default_validation)<br>

6. [Response](#response)<br>
	6.1 [Cookies, Headers, Status Code...](#cookies_headers_statuscode)<br>
	6.2 [NameValueList](#namevaluelist)<br>

7. [Authentication](#authentication)<br>
	7.1 [Basic](#basic)<br>
	7.2 [Bearer](#bearer)<br>

8. [Session](#session)<br>
	8.1 [Session Config](#session_config)<br>

9. [Processors](#processors)<br>
	9.1 [Process request](#process_request)<br>
	9.2 [Process response](#process_response)<br>
	9.3 [Process ordering](#process_ordering)<br>

<a name="static"></a>
## Статические импорты:
Для более удобного использования функционала библиотеки рекомендуется использовать статичекие импорты из следующих классов:
* com.restsecure.RestSecure.* - основной класс библиотеки, он содержит всё необходимое для создания и отправки запросов;
* com.restsecure.Validations.* - содержит валидации ответов;
* com.restsecure.Configs.* - содержит различные конфиги, которые можно применять к запросам;
* com.restsecure.Matchers.* - содержит hamcrest матчеры для более удобной валидации ответа.

<a name="create_and_send_request"></a>
## Создание и отправка запроса

Для начала, давайте отправим небольшой запрос, чтобы понять, как работает библиотека:

```java
Response response = post("http://localhost/users")
	.param("first_name", "firstName")
	.param("last_name", "lastName")
	.param("email", "email")
	.param("phone", "phone")
	.header("x-custom-header", "custom header")
	.cookie("myCookie", "cookie value")
	.validate(
		statusCode(200),
		body("result.first_name", equalTo("firstName"))
	)
	.send();
```

Параметры, заголовки и куки передаются с помощью методов *param()*, *header()* и *cookie()*.

В методе *validate()* указаны валидации, которые проверяют ответ сервера.

В данном случае мы проверяем, что статус код ответа равен 200 и, с помощью JsonPath, находим имя пользователя и проверяем, что оно соответствует тому имени, что мы передали в запросе.

Запрос будет отправлен при вызове метода *send()*, который вернёт объект *Response*.

Помимо метода *post()* класс *RestSecure* содержит и другие методы для отправки различных запросов.
* <i>get()</i>
* <i>post()</i>
* <i>put()</i>
* <i>delete()</i>

Эти методы возвращяют экземпляр *RequestSpecification*, где, с помощью цепочки вызова методов, вы можете указать всю информацию, необходимую для запроса.

Для более удобной отправки нескольких запросов можно использовать метод *send()* из класса *RestSecure*. Метод возвращает *Response* последнего запроса:

```java
Response response = send(
	post("http://localhost:8080/users"),
	get("http://localhost:8080/users/1")
);
```
```java
List<RequestSpecification> requests = Arrays.asList(
	get("url"),
	get("other_url")
);

 send(requests);
```

<a name="reqeust_specification"></a>
## Спецификиция запроса
Рассмотрим методы *RequestSpecification*, с помощью которых можно указать информацию для отправки запроса:

<a name="port"></a>
### Port

```java
get("http://localhost/users")
	.port(8080)
	.send();
```

<a name="parameters"></a>
### Parameters 

Rest Secure автоматически определит тип параметра (запроса или формы) на основе выбранного метода:

```java
get("http://localhost/users")
	.param("name", "Sam")
	.param("age", 20)
	.send();
```

```java
Parameter param = new Parameter("name", "Sam");

get("http://localhost/users")
	.param(param)
	.send();
```

```java
List<Parameter> params = Arrays.asList(
	new Parameter("name", "value"),
	new Parameter("name2", "value2")
);

get("http://localhost/users")
	.params(params)
	.send();
```

<a name="route_parameters"></a>
### Route parameters

Иногда необходимо добавить динамические параметры в URL, вы можете это сделать с помощью метода *routeParam()*:

```java
get("http://localhost/users/{user_id}")
	.routeParam("user_id", 1)
	.send();
```

<a name="headers"></a>
### Headers 

```java
get("http://localhost/users")
	.header("MyHeader", "headerValue")
	.send();
```

```java
Header header = new Header("MyHeader", "headerValue");

get("http://localhost/users")
	.header(header)
	.send();
```

```java
List<Header> headers = Arrays.asList(
	new Header("name", "value"),
	new Header("name2", "value2")
);

get("http://localhost/users")
	.headers(headers)
	.send();
```

<a name="cookies"></a>
### Cookies

```java
get("http://localhost/users")
	.cookie("MyCookie", "cookieValue")
	.send();
```

```java
Cookie cookie = new Cookie("MyCookie", "cookieValue");

get("http://localhost/users")
	.cookie(cookie)
	.send();
```

```java
List<Cookie> headers = Arrays.asList(
	new Cookie("name", "value"),
	new Cookie("name2", "value2")
);

get("http://localhost/users")
	.cookies(headers)
	.send();
```

В качестве значений параметров (кроме параметров пути), заголовков и куки, вы можете передать строку, число или объект.
В случае, если передан объект, он будет сериализован с помощью указанного сериализатора либо сериализатора по умолчанию, если он не указан.

<a name="body"></a>
### Body

Вы можете легко размещать объекты в виде всего тела.

```java
post("http://localhost/users")
	.body("This is the request body")
	.send();
```

Eсли передан объект, он будет сериализован в JSON с помощью указанного сериализатора либо сериализатора по умолчанию, если он не указан.

```java
post("http://localhost/users")
	.body(new User())
	.send();
```

<a name="global_values"></a>
## Глобальные значения

Вы можете настроить базовый URL-адрес по умолчанию, который будет использоваться для всех запросов, которые не содержат полный URL-адрес:

```java
RestSecure.baseUrl = "http://myhost";

get("/users").send();
```
Также вы можете настроить глобальную спецификацию, которая будет применяться ко всем запросам. Здесь вы можете указать различные конфигурации, процессоры, авторизацию итд.

```java
RestSecure.globalSpecification
	.config(
		sessionConfig().setSessionIdName("PHPSESSID")
	)
	.process(basicAuth("name", "pass"))
```
<a name="response_validation"></a>
## Валидация ответа

Чтобы добавить валидацию ответа в *RequestSpecification*, необходимо использовать метод *validate()*.

Полный набор валидаций представлен в классе *com.restsecure.Validations*.
Валидации, помимо конкретных значений, могут принимать матчеры Hamcrest для более удобной проверки.

<a name="status_code_validation"></a>
### Status code validation

```java
get("http://localhost/users")
	.validate(statusCode(200))
	.send();
```
```java
get("http://localhost/users")
	.validate(statusCode(lessThan(400)))
	.send();
```

<a name="status_line_validation"></a>
### Status line validation

```java
get("http://localhost/users")
	.validate(
		statusLine("HTTP/1.1 302 Moved Temporarily")
	)
	.send();
```
```java
get("http://localhost/users")
	.validate(
		statusLine(containsString("HTTP/1.1 302"))
	)
	.send();
```

<a name="cookies_validation"></a>
### Cookies validation

```java
get("http://localhost/users")
	.validate(cookie("name", "value"))
	.send();
```
```java
Cookie expectedCookie = new Cookie("name", "value");

get("http://localhost/users")
	.validate(cookie(expectedCookie))
	.send();
```
```java
get("http://localhost/users")
	.validate(
		cookie("name", containsString("value"))
	)
	.send();
```

Вы можете указать функцию, которая преобразует строковое значение в числовое, и затем использовать матчер для проверки уже числового значения.

```java
get("http://localhost/users")
	.validate(
		cookie("name", Integer::parseInt, lessThan(1000))
	)
	.send();
```

Так же вы можете использовать предоставляемые RestSecure матчеры для удобной проверки элементов NameValueList

```java
get("http://localhost/users")
	.validate(
		cookies(containsName("name")),
		cookies(containsValue("value")),
		cookies(containsPair("name2", "value2"))
	)
	.send();
```

<a name="headers_validation"></a>
### Headers validation

```java
get("http://localhost/users")
	.validate(header("name", "value"))
	.send();
```
```java
Header expectedHeader = new Header("name", "value");
get("http://localhost/users")
	.validate(header(expectedHedaer))
	.send();
```
```java
get("http://localhost/users")
	.validate(
		hedaers("name", containsString("value"))
	)
	.send();
```

Вы можете указать функцию, которая преобразует строковое значение в числовое, и затем использовать матчер для проверки уже числового значения.

```java
get("http://localhost/users")
	.validate(
		header("Content-Length", Integer::parseInt, lessThan(1000))
	)
	.send();
```

Так же вы можете использовать предоставляемые RestSecure матчеры для удобной проверки элементов NameValueList

```java
get("http://localhost/users")
	.validate(
		hedaers(containsName("name")),
		hedaers(containsValue("value")),
		hedaers(containsPair("name2", "value2"))
	)
	.send();
```

<a name="body_validation"></a>
### Body validation

Для валидации тела ответа вы можете использовать метод валидации *body(String jsonPath, Matcher<?> matcher)*.
Первым параметром вы должны передать JsonPath элемента, а вторым - матчер для его проверки.

```java
get("http://localhost/users")
	.param("name", "Sam")
	.validate(
		body("user.login", equalTo("Sam"))
	)
	.send();
```

<a name="time_validation"></a>
### Response time validation

Вы можете проверять время ответа сервера.

```java
get("http://localhost/users")
	.validate(
		time(lessThan(2000L))
	)
	.send();
```

```java
get("http://localhost/users")
	.validate(
		time(lessThan(2L), TimeUnit.SECONDS)
	)
	.send();
```

<a name="content_type_validation"></a>
### Content type validation

```java
get("http://localhost/users")
	.validate(
		contentType("application/json; charset=UTF-8")
	)
	.send();
```

```java
get("http://localhost/users")
	.validate(
		contentType(containsString("application/json"))
	)
	.send();
```

<a name="object_validation"></a>
### Object mapping validation

Rest Secure может смапить json в указанный класс и, с помощью предикатов, вы можете валидировать полученный объект:

```java
get("http://localhost/users")
	.param("id", "1")
	.validate(
		as(User.class, user -> user.getName().equal("username"))
	)
	.send();
```

Так же вы можете написать свой Hamcrest матчер для объекта и использовать его.
```java
public class UserMatcher extends TypeSafeMatcher<User> {
    private final Matcher<String> loginMatcher;

    public UserMatcher(Matcher<String> loginMatcher) {
        this.loginMatcher = loginMatcher;
    }

    @Override
    protected boolean matchesSafely(User user) {
        return  loginMatcher.matches(user.getLogin());
    }

    @Override
    public void describeTo(Description description) {
        description.appendText("User should be <")
                .appendText("login: ")
                .appendDescriptionOf(loginMatcher);
    }

    public static Matcher<User> loginIs(String login) {
        return new UserMatcher(equalTo(login));
    }

    public static Matcher<User> loginIs(Matcher<String> loginMatcher) {
        return new UserMatcher(loginMatcher);
    }
}
```

```java
get("http://localhost/users")
	.param("id", "1")
	.validate(
		as(User.class, loginIs("Sam"))
	)
	.send();
```

<a name="combine_validation"></a>
### Объединение валидаций

Вы можете объединить несколько валидаций в одну с помощью метода *combine()*.

Для того что бы указать как именно вычислсять итоговый результат объединенной валидации, между валидацями можно указывать логические операторы *AND* и *OR*. Если между валидациями не указан логический оператор, то подразумевается *AND*.

С помощью объединения можно легко создавать свои собственные валидации:

```java
public static Validation statusCodeBetween(int min, int max) {
     return combine(
		statusCode(greaterThan(min)),
		AND,
		statusCode(lessThan(max))
     );
}
```
```java
get("http://localhost/users")
	.param("id", id)
	.validate(statusCodeBetween(200, 300))
	.send();
```

<a name="condition_validation"></a>
### Условная валидация

Условная валидация будет выполняться только если указанное условие истинно.<br>
В качестве условия может выступать:
* Другая валидация ответа (считается истинным, если валидация закончилась успешно);
* boolean выражение;
* Функциональный интерфейс Condition.

Метод when() принимает первым параметром условие, а затем валидацию ответа.

Рассмотрим несколько примеров:

Валидация текста ошибки будет выполнена, если статус код ответа равен 400:
```java
get("http://localhost/users")
	.param("id", id)
	.validate(
		when(statusCode(400),
			body("error.message", containsString("One of the specified parameters is invalid."))
		)
	)
	.send();
```

Валидация текста ошибки будет выполнена, если id меньше 0:
```java
get("http://localhost/users")
        .param("id", id)
        .validate(
                when(id < 0,
                        body("error.message", containsString("One of the specified parameters is invalid."))
                )
        )
        .send();
```

Для удобства можно использовать метод *then()*, который работает так же, как и *combine()* и объединяет несколько валидаций в одну.
Таким образом можно составить блок условной валидации *when-then*.
```java
get("http://localhost/users")
        .param("id", id)
        .validate(
                when(id < 0, then(
                        statusCode(400),
                        body("error.message", containsString("One of the specified parameters is invalid."))
                ))
        )
        .send();
```

Также метод *when()* после условия может принимать не одну, а две валидации. В этом случае первая будет выполнена, если условие истинно, а вторая если условие не истинно. Для удобства можно использовать метод *orElse()*, который работает так же как и *then()*. Таким образом можно составить блок условной валидации *when-then-orElse*.

```java
get("http://localhost/users")
        .param("id", id)
        .validate(
                when(id < 0, then(
                        body("error.message", containsString("One of the specified parameters is invalid."))
                ), orElse(
			body("user.id", equalTo(id))
		))
        )
        .send();
```

<a name="default_validation"></a>
### Валидация по умолчанию

*RequestSpecification* может иметь только одну валидацию по умолчанию.
При добавлении второй, первая не будет выполнена.
При добавлении любой другой валидации, валидация по умолчанию не будет выполнена.

Рассмотрим на примере:

У нас есть метод *getUser(int id)*, который возвращает *RequestSpecification* для запроса на получение пользователя по id.
По умолчанию мы считаем, что этот запрос должен отрабатывать корректно и возвращать 200-й код ответа. При этом id  пользователя, которого мы получим, должен соответствовать тому id, который мы передали в запросе.
```java
public static RequestSpecification getUser(int id) {
    return get("http://localhost/users")
            .param("id", id)
            .validate(
                    byDefault(
                            statusCode(200),
                            body("user.id", equalTo(id))
                    )
            );
}
```

Предположим, что теперь мы указали невалидный параметр и хотим проверить, что сервер возвращает ошибку.
Для этого добавим новую валидацию для ошибки, и валидация по умолчанию не будет выполнена.

```java
getUser(-1)
    .validate(
           statusCode(400),
           body("error.message", containsString("One of the specified parameters is invalid."))
    )
    .send();
```

<a name="response"></a>
## Response

Вы можете получить полное тело ответа  из объекта Response несколькими способами:

```java
Response response = get("http://localhost/users").send();

String bodyAsString = response.getBody().asString();
byte[] bodyAsByteArray = response.getBody().asByteArray();
InputStream bodyAsInputStream = Response.getBody().asInputStream();
```

Либо,  извлечь конкретное значение из тела при помощи JSONPath:

```java
Response response = get("http://localhost/users").send();

List<String> contacts = response.getBody().get("user.contacts");
int id = response.getBody().get("user.id");
```
<a name="cookies_headers_statuscode"></a>
### Cookies, Headers, Status Code...

Так же вы можете получить заголовки, куки, статус код и время ответа:

```java
Response response = get("http://localhost/users").send();

int statusCode = response.getStatusCode();
String statusLine = response.getStatusLine();

long responseTime = response.getTime();

NameValueList<Cookie> cookies = response.getCookies();
NameValueList<Header> headers = response.getHeaders();
```

<a name="namevaluelist"></a>
### NameValueList

Куки и заголовки могут содержать несколько значений для одного и того же имени. Они хряняться в объекте *Response* в виде *NameValueList*.

Для того, что бы получить все значения заголовков и куки вы можете использовать метод *getAllValues()*:

```java
List<String> myCookieValues = response.getCookies().getAllValues("myCookieName");
List<String> myHeaderValues = response.getHeaders().getAllValues("myHeaderName");
```
Для того, что бы получить первое значение заголовка и куки вы можете использовать метод *getFirst()*. Если значение с указанным именем не найдено вернется *null*:

```java
String myCookieValue = response.getCookies().getFirst("myCookieName");
String myHeaderValue = response.getHeaders().getFirst("myHeaderName");
```

Если необходимо преобразовать *NameValueList* в обычный *List*, то это можно легко сделать с помощью метода *asList()*:

```java
List<Cookie> cookies = response.getCookies().asList();
```
<a name="authentication"></a>
## Authentication

Rest Secure поддерживает несколько способов аутентификации:

<a name="basic"></a>
### Basic

Вы можете использовать базовую аутентификацию. Rest Secure закодирует переданную информацию в Base64 и добавит к запросу заголовок авторизации:

```java
get("http://localhost/users")
        .param("id", id)
        .process(basicAuth("name", "password"))
        .send();
```

<a name="bearer"></a>
### Bearer

Rest Secure добавит к запросу заголовок авторизации с указанным токеном:

```java
get("http://localhost/users")
        .param("id", id)
        .process(bearerAuth("MY_TOKEN"))
        .send();
```

Для более простого применения аутентификации к нескольким запросам, вы можете использовать метод *send()* из класса *RestSecure*. Он принимает первым параметром процессор и применяет его ко всем указанным запросам.

```java
send(
	basicAuth("name", "password"),
	get("url"),
	get("other_url")
);
```
<a name="session"></a>
## Session

Для того что бы отправить несколько запросов в рамках одной сессии, вам нужно к каждому добавить сессионную куку. Это довольно не удобно. Чтобы упростить работу с сессиями вы можете использовать процессор *Session*. Он автоматически определяет значение сессионной куки и добавляет его в следующие запросы.

```java
Session session = new Session();

get("url")
	.process(session)
	.send();

get("other_url")
	.process(session)
	.send();
```

Для более простого использования процессора *Session* с несколькими запросами, вы можете использовать метод *send()* из класса *RestSecure*. Он принимает первым параметром процессор и применяет его ко всем указанным запросам.

```java
Session session = new Session();

send(
	session,
	get("url"),
	get("other_url")
);
```

<a name="session_config"></a>
### Session config

По умолчанию процессор *Session* пытается найти сессионную куку с именем *JSESSIONID*. Если имя вашей сессионной куки другое, то вы можете указать его с помощью *SessionConfig*:

```java
Session session = new Session();
Config sessionIdNameConfig = sessionConfig().setSessionIdName("PHPSESSID");

get("url")
	.config(sessionIdNameConfig)
	.process(session)
	.send();

get("other_url")
	.config(sessionIdNameConfig)
	.process(session)
	.send();
```

Или установить в глобальной спецификации, чтобы это применялось ко всем запросам 

```java
RestSecure.globalSpecification
	.config(
		sessionConfig().setSessionIdName("PHPSESSID")
	);
```

<a name="processors"></a>
## Processors

Процессоры позволяют изменять запрос до его отправки и ответ до его проверки валидациями.
На основе процессоров реализована поддержка сессий, авторизации и логирования. Также RestSecure имеет ряд собственных процессоров для обработки, изменения и сериализации данных, которые содержит *ReqeustSpecification*. Эти процессоры обрабатывают каждый отправляемый запрос.

Вы можете добавлять процессоры в *RequestSpecification* с помощью метода *process(Processor processor)*:

Что бы создать собственный процессор вы должны реализовать интерфейс *Processor*.

<a name="process_request"></a>
### Process request

Для того что бы обработать запрос необходимо переопределить метод *processRequest(RequestContext context)*.
В этом методе доступен объект ReqeustCotext, который предоставляет доступ к *RequestSpecification* и всем конфигам, которые были указаны перед отправкой.

```java
public class MyRequestProcessor implements Processor {

    @Override
    public void processRequest(RequestContext context) {
        RequestSpecification spec = context.getSpecification();
        MyConfig myConfig = context.getConfig(MyConfig.class);

        //your request process logic...
    }
}
```
```java
get("http://localhost/users")
        .param("id", id)
        .process(new MyRequestProcessor())
        .send();
```

Пару слов про метод getConfig().
Для того чтобы получить конкретный конфиг, из *RequestContext* вы должны передать в метод класс конфига:

```java
MyConfig myConfig = context.getConfig(MyConfig.class);
```

В случае, если ReqeustSpecification не содержит запрашиваемым конфиг, то будет создан конфиг с настройками по умолчанию:

```java
get("http://localhost/users")
        .param("id", id)
        .config(new MyConfig())
        .send();
```

```java
MyConfig myConfig = context.getConfig(MyConfig.class);
```

В этом случае будет возвращен указанный *MyConfig* в методе *config()*

```java
get("http://localhost/users")
        .param("id", id)
        .send();
```

```java
MyConfig myConfig = context.getConfig(MyConfig.class);
```

В этом случае будет возвращен новый экземпляр *MyConfig* с настройками по умолчанию.

<a name="process_response"></a>
### Process response

Для того что бы обработать ответ необходимо переопределить метод *processResponse(RequestContext context, Response response)*.
В этом методе доступны объекты *ReqeustCotext* и *Response*.


```java
public class MyResponseProcessor implements Processor {

    @Override
    public void processResponse(RequestContext context, Response response) {
        RequestSpecification spec = context.getSpecification();
        MyConfig myConfig = context.getConfig(MyConfig.class);

        //your response process logic...
    }
}
```
```java
get("http://localhost/users")
        .param("id", id)
        .process(new MyResponseProcessor())
        .send();
```

<a name="process_ordering"></a>
### Process ordering

Если вам необходимо управлять порядком выполнения процессоров то вы можете переопределить методы *getRequestProcessOrder()* и *getResponseProcessOrder()*, которые возвращают целое число.
Они управляют приоритетом выполнения методов *processRequest()* и *processResponse()* соответственно.
Чем меньше число, тем выше приоритет. Максимальное значение - *Integer.MIN_VALUE*, минимальное - *Integer.MAX_VALUE*. По умолчанию приоритет равен 1000.