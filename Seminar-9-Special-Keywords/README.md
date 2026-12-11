# Seminar 9 — Kotlin Special Keywords

Completed solutions for all 15 tasks from Lecture 11. Each task is in its own package (`task01` … `task15`) and has a separate `Main.kt`, so each can be run independently from IntelliJ IDEA or Android Studio.

## Requirements
- JDK 17
- Kotlin 2.2.0 (Task 5 uses non-local `break`/`continue` support)
- IntelliJ IDEA or Android Studio with Kotlin support

## Run
Open this folder as a Gradle project. To run a task, open its `Main.kt` and click the green run icon next to `fun main()`. Because the tasks have interactive input, run one task at a time.

## Task map
| Package | Topic |
|---|---|
| task01 | `inline` and captured variables |
| task02 | `noinline` and storing lambdas |
| task03 | non-local and local returns |
| task04 | `crossinline` and Runnable |
| task05 | `break` / `continue` in inline lambdas |
| task06 | `reified` typed input |
| task07 | reified type filtering |
| task08 | inline properties |
| task09 | `@PublishedApi` and lazy log messages |
| task10 | type aliases for collections |
| task11 | function aliases and alias limitations |
| task12 | `Any`, `equals`, `hashCode`, `toString` |
| task13 | `is`, `as`, `as?` and smart casts |
| task14 | `Nothing` and validation |
| task15 | `Nothing`, command loop, coupon, empty list |

## Important notes
- Task 5 intentionally uses Kotlin 2.2 language/compiler support for non-local `break` and `continue` in inline lambdas.
- Task 9 uses `@PublishedApi internal` because a public inline function cannot directly access a private/internal declaration otherwise.
- Task 12 compares contacts by phone number; the matching `hashCode()` implementation is included.
- Task 13 uses a safe `as? String` in the finished version so every settings key can be demonstrated without terminating the program. The worksheet's original `as String` is an intentionally unsafe cast.
- Task 15 includes the requested `reset` and `mul N` commands. The coupon check runs before the calculator; use `student` or `friend`.

## Submission
Upload the whole project folder (including `build.gradle.kts`, `settings.gradle.kts`, `README.md`, and `src`) to your GitHub repository. Do not upload `.gradle/`, `build/`, or IDE cache folders.
