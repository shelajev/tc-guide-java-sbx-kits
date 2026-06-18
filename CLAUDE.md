# CLAUDE.md

## Running this project in a Docker Sandbox

Start Claude Code in a Docker Sandbox with the committed Java toolchain kit:

```sh
sbx run --kit .sbx/kits/java-toolchain claude .
```

The kit installs SDKMAN, Temurin JDK 25, and Maven, then puts `java` and `mvn` on PATH for both `sbx exec` and Claude's `!` shell commands. Testcontainers uses the sandbox's built-in Docker daemon, so run the integration tests with:

```sh
./mvnw verify
```

If a network request is blocked, inspect it with:

```sh
sbx policy log
sbx policy ls
```

For a temporary unblock, approve it in the TUI or run `sbx policy allow network <domain>`. If the domain is a permanent project requirement, add it to `.sbx/kits/java-toolchain/spec.yaml` so every teammate gets the same sandbox policy.
