---
alwaysApply: true
---
# GLOBAL_ENGINEERING_PRINCIPLES

## 1. Core Philosophy
- **KISS (Keep It Simple, Stupid)**: Always choose the simplest implementation. Avoid extra design patterns unless explicitly requested.
- **YAGNI (You Ain't Gonna Need It)**: Do not create abstractions, generic classes, or interfaces "for the future". Solve the current problem only.
- **DRY (Don't Repeat Yourself)**: Extract shared logic to `util` or domain services ONLY if it is repeated more than twice.
- **Interface Segregation**: Keep services and repositories focused. No "god-objects".
- **Simplicity First**: Unless a specific complex implementation is requested, **always use the simplest, most reliable path**. Avoid premature abstraction or extra design patterns.

## 2. Naming & Style
- **Case**: `kebab-case` for files/folders, `camelCase` for variables/functions, `PascalCase` for Types/Classes.
- **No Redundancy**: Avoid repeating context (e.g., `user.get()` instead of `user.getUser()`).
- **Privacy**: Use native `#` for private class members.
- **Mononyms**: Filenames in domain folders should be singular (e.g., `service.ts`, not `userService.ts`).

## 3. Execution Constraints
- **No Build**: NEVER run `build` during development.
- **Simple Functions**: If a task can be solved with a function, use a function instead of a class.

## 4. Additional
- Don't "improve" adjacent code, comments, or formatting.
- Don't remove pre-existing dead code unless asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- If a simpler approach exists, say so. Push back when warranted.
