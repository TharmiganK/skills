# Deployment Rules

Read when deploying a Ballerina program or packaging it for a container platform. For failures, see [../troubleshooting/deployment.md](../troubleshooting/deployment.md).

1. **Verify in JVM mode first.** `bal build` and `bal test` pass, and `bal run` works with a local `Config.toml`.
2. **Pick the target and generate artifacts with the build**, not by hand:
   - Docker: `bal build --cloud=docker` (or `cloud = "docker"` under `[build-options]` in `Ballerina.toml`). The image context is in `target/docker/<package>/`.
   - Kubernetes: `bal build --cloud=k8s` (or `cloud = "k8s"`). Manifests are in `target/kubernetes/<package>/`, and the image is built too.
   - GraalVM native image: `bal build --graalvm`. Add `--cloud=docker` for a native container image.
   - A hand-written `Dockerfile` that runs the jar needs a base image with the distribution's Java version (Java 25 for 2201.14.x, Java 21 for 2201.13.x).
3. **Describe the deployment in `Cloud.toml`** at the package root: image repository, name and tag, resource limits, replicas, readiness and liveness probes, and the config files and secrets to mount. The reference is in the Kubernetes section of [../troubleshooting/deployment.md](../troubleshooting/deployment.md).
4. **Supply configuration at run time, never in the image.** Use `BAL_CONFIG_VAR_<NAME>` or `BAL_CONFIG_DATA` for secrets and `BAL_CONFIG_FILES` for mounted `Config.toml` files; on Kubernetes, a ConfigMap for config and a Secret for credentials.
5. **Expose health endpoints** for the probes (a small resource on the service's listener or a separate one), and point the `Cloud.toml` probes at them.
6. **Build, push, apply, verify.** Push the image to the registry named in `Cloud.toml`, apply the generated manifests, and confirm the pod is ready and the endpoint answers before reporting done.
7. **CI:** run the project's definition of done (`bal build`, `bal test`, the format check, `bal scan`) before the cloud build, on the same distribution version as local.
