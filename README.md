# PR16m18

[Versi Bahasa Indonesia](README.id.md)

JayJay Bootcamp, homework 16, module 18: a custom Gradle task and added libraries.

## Criteria

1. A simple Gradle task takes a CLI parameter and prints it in a greeting.
2. The Gradle script project is created in a separate repository and pushed to GitHub.

## Details

- The new Gradle project comes from the `gradle init --type java-library` command, with its first folder structure and a `build.gradle` file.
- Gradle runs the task with this command: `./gradlew greetingTask -Pname=YourName`
- Libraries are added with Gradle's built-in dependency management.
- Dependency code is added to the `build.gradle` file.
- The project was pushed to GitHub by creating the repository "PR1618".
- [Work documentation](https://docs.google.com/spreadsheets/d/1QxEHJ_e1e3lqSnD0GBWfq7_6bhcucOFk/edit?usp=sharing&ouid=102679944825117484129&rtpof=true&sd=true)

## Explanation of each step

1. **`gradle init --type java-library`**

   This command starts a Gradle project of the `java-library` type. It creates a basic project structure for developing a Java library.

2. **The `greetingTask()` Gradle task**

   This defines a Gradle task named `greetingTask`. Its `doLast` action prints a greeting with the name given as a property, or the default value "Gradle User" if no name is given.

3. **`./gradlew greetingTask -Pname=YourName`**

   This runs the new task from a terminal with `./gradlew` (or `gradlew.bat` on Windows), followed by the task name (`greetingTask`) and an optional property (`-Pname=YourName`).

4. **Dependency configuration**

   This part of `build.gradle` lists the project's dependencies: `com.google.guava:guava:29.0-jre` and `junit:junit:4.13`. The project therefore uses Guava 29.0-jre and JUnit 4.13.

5. **Start the repository and push to GitHub**

   These steps start a local Git repository, add all changes, create a commit, add a GitHub remote, and push the changes to GitHub.
