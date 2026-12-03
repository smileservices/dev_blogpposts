Title: Secrets management with HashiCorp Vault: AppRole and Vault Agent done right
Category: Security
Tags: vault, hashicorp-vault, secrets-management, approle, vault-agent, security, devops
Slug: vault-approle-and-vault-agent
Summary: Stop putting secrets in env vars, config files, and git. Vault centralizes secrets with leases, audit, and encryption as a service - but only if you solve the secret-zero problem with AppRole and Vault Agent.
Date: 2026-12-03 11:00
Modified: 2026-12-03 11:00

### Why bother with Vault
Secrets in environment variables, committed config files, and container images
have three problems: they leak with a large blast radius, they are painful to
rotate, and nobody can prove who read them. Vault addresses all three by keeping
secrets in one place, issuing them with leases and TTLs, encrypting with Transit,
and writing an audit record for every request.

The catch is that Vault only helps if your workload can authenticate to it
without carrying a secret in the first place. That is the secret-zero problem,
and it is where most "we use Vault" setups quietly fail.

### What Vault actually gives you
- **Auth methods** that map an identity (a machine, a role, a Kubernetes service
  account) to a token.
- **Secrets engines**: KV v2 for versioned static secrets, Transit for encryption
  and signing, and database engines for dynamic, short-lived credentials.
- **Policies**: path-based and least privilege.
- **Leases and TTLs**, response wrapping, and audit devices.

### The secret-zero problem
How does the application get its first credential? A static token pasted into a
config file is just a secret in a different place. The real options are cloud or
Kubernetes identity, certificate auth, or AppRole when you run on a plain VM.

### AppRole, briefly
AppRole is machine authentication built from two parts: a `role_id`, which is an
identifier and not a secret, and a `secret_id`, which is the secret. Neither
works alone.

Harden the role: short `secret_id_ttl`, `secret_id_num_uses=1`, an optional CIDR
binding, and a tightly scoped policy. Hand the `secret_id` over with response
wrapping so it is not exposed in transit or in logs.

### Vault Agent
Vault Agent runs next to the application. It authenticates with AppRole, renews
its own token, renders secrets from templates to files, and can cache responses.
The application never talks to Vault and never holds a token.

Render secrets into `tmpfs` (for example `/run/secrets`) with tight ownership and
`0600` permissions, and let systemd reload the app when the file changes.

### A minimal walkthrough
Enable audit first, so every request is recorded:

```shell
vault audit enable file file_path=/var/log/vault/audit.log
```

A least-privilege policy for the application:

```hcl
path "secret/data/myapp/*" {
  capabilities = ["read"]
}
```

An AppRole role with short-lived, single-use secret IDs:

```shell
vault auth enable approle
vault write auth/approle/role/myapp \
  token_ttl=1h token_max_ttl=4h \
  secret_id_ttl=10m secret_id_num_uses=1 \
  policies=myapp
```

Fetch the `role_id` and a response-wrapped `secret_id`, and unwrap the latter
only at runtime. A trimmed Agent configuration ties it together:

```hcl
auto_auth {
  method "approle" {
    config = {
      role_id_file_path   = "/etc/vault/role_id"
      secret_id_file_path = "/etc/vault/secret_id"
    }
  }
  sink "file" {
    config = { path = "/run/vault/token" }
  }
}

template {
  source      = "/etc/vault/myapp.ctmpl"
  destination = "/run/secrets/myapp.env"
}
```

Start the Agent before the application under systemd, then let the app read the
rendered file.

### Hardening checklist
- TLS, and mutual TLS where possible, on every hop.
- An audit device writing to an append-only sink; alert when it fails.
- Least-privilege policies; never keep a root token in production.
- Short token TTLs, short `secret_id` TTLs, single use.
- Response-wrap secret IDs; never bake them into images or repositories.
- Auto-unseal with a KMS and separate the seal/unseal trust.
- Render to `tmpfs` with `0600`, owned by the service user.
- Disable auth methods and secrets engines you do not use.
- Monitor lease expiry and authentication failures.

### Anti-patterns
- A `secret_id` or token committed to the image or the repo.
- Long-lived tokens with broad policies.
- Secrets injected as environment variables at container start, visible through
  `docker inspect` and `/proc`.
- Static KV secrets where a dynamic database engine would rotate for free.
- No audit trail, so you cannot prove who read what.

### Operations notes
Run the Agent under systemd with `Restart=on-failure`, and make template
rendering fail closed rather than silently serving a stale secret. Cache
last-known-good secrets deliberately, expose a health signal, and renew leases on
rotation instead of restarting the world.

### Conclusion
Vault is only as secure as its bootstrap. AppRole gives a workload a short-lived,
single-use credential; Vault Agent turns that into rendered, permission-tight
files so the application never handles a token. Add audit and least privilege on
top, and you have removed the most common ways secrets sprawl.
