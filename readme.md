# Task 1 - Simple Spring Boot MVC Application

This is the first Java Spring Framework task. It shows a small Spring Boot web application with one plain text response and one Thymeleaf HTML page.

## Technologies

| Tool | Version |
| --- | --- |
| Java | 21 |
| Spring Boot | 3.2.0 |
| Build tool | Maven |
| Template engine | Thymeleaf |

## How to Run

```bash
mvn spring-boot:run
```

The application starts at:

```text
http://localhost:8000
```

## Use Cases

### GET /

This endpoint uses `@ResponseBody`, so Spring writes the returned text directly to the HTTP response body.

Request:

```http
GET http://localhost:8000/
```

Response:

```text
Hello from my first Spring controller.
```

![Home endpoint screenshot](images/home.png)

### GET /greeting

This endpoint returns the `greeting` view. Spring looks for `src/main/resources/templates/greeting.html`, renders it with Thymeleaf, and displays the image from `src/main/resources/static/images`.

Request:

```http
GET http://localhost:8000/greeting?name=Vistula
```

Response:

```text
HTML page with the message: Hello, Vistula!
```

![Greeting page screenshot](images/greeting.png)

## Important Code

The controller is in `src/main/java/pl/edu/vistula/simpletask1/controller/HelloController.java`.

```java
@Controller
public class HelloController {

    @GetMapping(value = "/")
    @ResponseBody
    public String hello() {
        return "Hello from my first Spring controller.";
    }

    @GetMapping("/greeting")
    public String greeting(@RequestParam(name = "name", required = false, defaultValue = "World") String name,
                           Model model) {
        model.addAttribute("name", name);
        return "greeting";
    }
}
```

`@ResponseBody` means that the string is returned as the response content, not as the name of an HTML template.

`@RequestParam` reads the `name` value from the URL, for example `?name=Vistula`.

`model.addAttribute("name", name)` sends the value to Thymeleaf, where it is displayed in `greeting.html`.
