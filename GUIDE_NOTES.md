# Guide implementation notes

These notes are for the docs guide author. They record the manual sandbox setup path first, then the final kit path that makes the setup reproducible.

## Version targets

- Java: Temurin JDK 25, installed with SDKMAN as `25.0.3-tem`.
- Maven: SDKMAN Maven `3.9.16`.
- Spring Boot: `4.1.0`.
- Testcontainers: `2.0.5`.
- Sample images: `confluentinc/cp-kafka:7.6.1`, `mysql:8.0.32`, and Ryuk from Testcontainers.
- sbx used during implementation: `v0.33.0-rc1-9-g32d40da2`.

## Manual shell sandbox flow

Start with a shell sandbox so readers see the raw VM setup before kits:

```sh
sbx create --name java-shell-lab shell .
sbx run java-shell-lab
```

Install SDKMAN prerequisites as root from another terminal:

```sh
sbx exec -u root java-shell-lab bash -lc 'apt-get update && apt-get install -y zip unzip curl'
```

Install SDKMAN, JDK, and Maven as the agent user:

```sh
sbx exec java-shell-lab bash -lc '
set -eo pipefail
export SDKMAN_DIR="$HOME/.sdkman"
curl -fsSL "https://get.sdkman.io?rcupdate=false" | bash
mkdir -p "$SDKMAN_DIR/etc"
{
  echo "sdkman_auto_answer=true"
  echo "sdkman_selfupdate_feature=false"
} >> "$SDKMAN_DIR/etc/config"
. "$SDKMAN_DIR/bin/sdkman-init.sh"
sdk install java 25.0.3-tem
sdk install maven 3.9.16
java -version
mvn -v
'
```

Persist PATH for both `sbx exec` and agent shell calls. Do not add SDKMAN completion scripts here.

```sh
sbx exec -u root java-shell-lab bash -lc '
agent_home="$(getent passwd 1000 | cut -d: -f6)"
[ -n "$agent_home" ] || agent_home="/home/agent"
touch /etc/sandbox-persistent.sh
if ! grep -q "java-toolchain-kit-path" /etc/sandbox-persistent.sh; then
  cat >> /etc/sandbox-persistent.sh <<EOF

# java-toolchain-kit-path
export SDKMAN_DIR="$agent_home/.sdkman"
case ":\$PATH:" in
  *:"$agent_home/.sdkman/candidates/java/current/bin":*) ;;
  *) export PATH="$agent_home/.sdkman/candidates/java/current/bin:\$PATH" ;;
esac
case ":\$PATH:" in
  *:"$agent_home/.sdkman/candidates/maven/current/bin":*) ;;
  *) export PATH="$agent_home/.sdkman/candidates/maven/current/bin:\$PATH" ;;
esac
EOF
fi
chmod 0644 /etc/sandbox-persistent.sh
'
```

Prove persistence:

```sh
sbx exec java-shell-lab bash -lc 'java -version && mvn -v'
```

Inside the shell or Claude agent, run:

```sh
java -version
mvn -v
```

After the raw VM is configured, save the sandbox as a template:

```sh
sbx template save java-shell-lab java-toolchain:manual
```

In `sbx v0.33.0-rc1-9-g32d40da2`, `sbx template save SANDBOX TAG` is the supported syntax. Use `--output /tmp/java-toolchain.tar` if the guide wants to show exporting the template for another host.

## Claude sandbox manual flow

For a Claude sandbox, keep Claude attached in one terminal and do setup from another terminal:

```sh
sbx create --name java-claude-lab claude .
sbx exec -u root java-claude-lab bash -lc 'apt-get update && apt-get install -y zip unzip curl'
sbx exec java-claude-lab bash -lc '<SDKMAN/JDK/Maven install command from above>'
sbx exec -u root java-claude-lab bash -lc '<PATH persistence command from above>'
sbx run java-claude-lab
```

Then in Claude, verify with:

```sh
!java -version
!mvn -v
!./mvnw test
```

## Network discovery observed

Start with a deliberately incomplete allowlist and run the install/test workflow. The first real block captured during implementation:

- blocked: `api.sdkman.io:443`
- reason: `No matching allow rule (default deny)`
- command: `sbx policy log java-sbx-network-probe --limit 50`
- capture: `captures/network-probe-policy-log.txt`

After allowing SDKMAN API access, the JDK download exposed:

- blocked: `broker.sdkman.io:443`
- reason: `No matching allow rule (default deny)`
- command: `sbx policy log java-sbx-toolchain-a2 --limit 100`
- capture: `captures/toolchain-a2-policy-log-after-download-fail.txt`

The successful SDKMAN install contacted:

- `get.sdkman.io:443`
- `api.sdkman.io:443`
- `broker.sdkman.io:443`
- `github.com:443`
- `release-assets.githubusercontent.com:443`
- `repo.maven.apache.org:443`

The Maven/Testcontainers workflow requires Maven Central and Docker Hub endpoints:

- `repo.maven.apache.org:443`
- `auth.docker.io:443`
- `registry-1.docker.io:443`
- `production.cloudfront.docker.com:443`

This host also has broad default local policy rules for common package managers, GitHub, and Docker Hub. The final guide should mention when a block is visible because no broader host policy already allowed it.

## Final kit flow

The committed end state is:

```sh
sbx run --kit .sbx/kits/java-toolchain claude .
```

The kit automates:

- `apt-get install -y zip unzip curl`
- SDKMAN install with non-interactive config
- `sdk install java 25.0.3-tem`
- `sdk install maven 3.9.16`
- PATH persistence in `/etc/sandbox-persistent.sh`
- minimal network allowlist for SDKMAN, Maven Central, and Docker Hub image pulls

## PATH approach decision

Approach A, direct SDKMAN candidate `current/bin` paths, is the recommended final kit behavior. It gives fast `java` and `mvn` startup for every `bash -lc` call and avoids sourcing SDKMAN on each command. The tradeoff is that `sdk` itself is not available until the user manually sources `$SDKMAN_DIR/bin/sdkman-init.sh`.

Approach B, sourcing `sdkman-init.sh` from `/etc/sandbox-persistent.sh`, makes `sdk` available in every shell but adds the init cost to every command. A direct timing capture on this machine showed a trivial raw `bash -lc true` around `0.001s`, while sourcing SDKMAN first took about `0.005s` to `0.007s`. That overhead is small, but Approach A is still cleaner for the guide because agents mostly need `java` and `mvn`, not `sdk`, during normal project work.
