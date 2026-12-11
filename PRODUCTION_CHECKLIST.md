# Production checklist

Marks: [x] done here, [ ] still to do here, N/A with the reason, OWNER = needs the owner's own action.

This repo is Java practice code, not an app that runs for users, so most of the list doesn't apply.

## 1. Code and tests
- [x] CI on every push and pull request: `.github/workflows/ci.yml` compiles every Java file
- [ ] Two files don't compile: `ArrayListDemo.java` (adds an int, a String and a double to a `List<Long>`) and
      `StudentArray.java` (uses `Student` without `import org.tnsif.java.Student;`). CI skips them until fixed
- [ ] Unit tests: none (JUnit would need a build tool such as Maven or Gradle)
- N/A Smoke and regression tests: practice programs, each with its own `main`
- N/A Dependency audit: no libraries are used (MySQL's driver is loaded at run time, not stored here)
- [x] Secret scan in CI: `.github/workflows/security.yml` runs gitleaks on every push and every Monday
- [ ] No secrets in the repo: `DatabaseUtil.java` has a MySQL root password written in it. Better: read it with
      `System.getenv("DB_PASSWORD")`
- N/A Logging: practice programs
- [x] README: what it does, how the code is laid out, how to run it, tech used

## 2. APIs and web apps, 3. LLM apps, 4. Deploys
- N/A: no server, no model, not deployed
- OWNER: the repo is public, so treat the MySQL password in `DatabaseUtil.java` as known to anyone. If you use it on
  any database, change it. Removing it from the code does not remove it from the git history
