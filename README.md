# QuizMe

QuizMe is a Spring MVC practice application for programming quizzes. Learners choose a subject, answer questions and use their score history to decide what to practice next. Administrators maintain the question bank and review learner feedback.

[Build checks](https://github.com/bharathreddy55/Quiz---Me/actions/workflows/build.yml) · [Maven configuration](pom.xml) · [Servlet routes](src/main/webapp/WEB-INF/web.xml)

## Application flow

```mermaid
flowchart TD
  A["HTML, CSS and JavaScript"] --> B["Spring MVC and Java servlets"]
  B --> C[("MySQL")]
  C --> D["Question and response history"]
  D --> E["Topic recommendations and rankings"]
  C --> F["Feedback for administrators"]
```

## Build the WAR

Use JDK 8 for this legacy Java web application and Maven 3.8 or newer. From the repository root:

```sh
mvn -B -ntp clean verify
```

The expected output is `target/abc.war`. Build from source rather than relying on the checked-in target directory. Packaging does not start MySQL or test a deployed application.

## Local setup and verification

Use an isolated development environment with a Java EE servlet container supporting `javax.servlet`. Review database configuration under [src/main/java](src/main/java/) before running. Use disposable local data. A reproducible MySQL migration and seed set still need to be documented.

| Action | Expected result |
| --- | --- |
| Choose a programming topic and submit a practice quiz | The result shows a score and the attempt appears in history. |
| Retake the quiz | Earlier attempts remain available for comparison. |
| Review the leaderboard | The ranking reflects saved performance. |
| Submit feedback and review it as an administrator | The administrator can inspect feedback for question updates. |

The deployment descriptor maps `/QuestionServlet`, `/ExamServlet` and `/LeaderBoard` under the application context. This project uses older Spring and MySQL dependencies. Modernizing dependencies, automating the database setup and adding integration tests come before public deployment.

## Future work

Add timed practice, a short diagnostic quiz and opt-in notifications for new material.
