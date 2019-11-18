## Table of Contents

- [Best Practices](#best-practices)
  - [Volume Mounts](#volume-mounts)
- [Troubleshooting](#troubleshooting)
  - [My pod can't find another (internal or external) service](#my-pod-cant-find-another-internal-or-external-service)
  - [I applied a different configuration / Kubernetes secret but my pod still uses the old value](#i-applied-a-different-configuration--kubernetes-secret-but-my-pod-still-uses-the-old-value)

## Best Practices

### Volume Mounts

Suppose your container receives a specific file (e.g. configuration files or secrets) via a mounted Kubernetes Volume (i.e. using `volume_mount` in the spec of the container). In this case, changes to the file in the volume don't trigger a redeployment of your pods by default, which might lead to stale files. Therefore, you should also pass an environment variable with the checksum of the mounted file since changes to environment variables trigger a redeployment of the pods.

```.hcl
resource "kubernetes_deployment" "foo" {
  # ...
  spec {
    # ...
    template {
      # ...
      spec {
        container {
          # ...

          env {
            name  = "SECRETS_CHECKSUM"
            value = sha256(data.template_file.secrets_template.rendered)
          }

          env {
            name  = "BAR_CHECKSUM"
            value = sha256(data.template_file.bar_template.rendered)
          }

          volume_mount {
            mount_path = "/foo/bar"
            sub_path   = "bar"
            name       = "bar-volume"
            read_only  = true
          }
        }

        volume {
          name = "secrets-volume"

          secret {
            secret_name = kubernetes_secret.foo.metadata.0.name

            items {
              key  = "secrets"
              path = "secrets"
              mode = "0444"
            }
          }
        }

        volume {
          name = "bar-volume"

          config_map {
            name = kubernetes_config_map.bar.metadata.0.name

            items {
              key  = "bar"
              path = "bar"
              mode = "0444"
            }
          }
        }
      }
    }
  }
}

resource "kubernetes_secret" "foo" {
  # ...
  data = {
    "secrets" = data.template_file.secrets_template.rendered
  }
}

resource "kubernetes_config_map" "bar" {
  # ...
  data = {
    "bar" = data.template_file.bar_template.rendered
  }
}

data "template_file" secrets_template {
  # ...
  template = file("${path.module}/secrets")
}

data "template_file" bar_template {
  # ...
  template = file("${path.module}/bar")
}
```

## Troubleshooting

### My pod can't find another (internal or external) service

There a couple of things to consider when DNS / IP addresses don't work correctly
- Check if the issue only occurs on pods on a specific node. One way to determine the node your pods is `kubectl get pods --output wide` (with `--all-namespaces` or `--namespace foo`).
- If the problem only occurs on specific nodes, the node is most likely broken (this is especially true if the `node-health` pod for that specific node fails. The health check doesn't cover all possible cases though). Nudge @inyono to replace that node
- If the problem occurs on all nodes, the problem might be in your app or in the other service. You might check whether you can reach other services via the same method (i.e. if Cluster-internal IP addresses don't seem to work, check if you can access other Cluster-internal IP addresses)

### I applied a different configuration / Kubernetes secret but my pod still uses the old value

You probably need to recreate your pods. See [Best Practice for Volume Mounts](#volume-mounts) on how to automate that with Terraform.
