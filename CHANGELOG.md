# 1.0.0 (2026-12-20)

### Features

* add support for specifying CA cert KV path in Vault Kubernetes Secrets Engine module ([73ca296](https://github.com/bouola/opentofu-module-vault-kubernetes-secrets-engine/commit/73ca2963f47a9ebf87ee0b8b8b2f2c0d7e62744e))
* add Vault Kubernetes Secrets Engine module with support for role configuration and policy management ([21d34dc](https://github.com/bouola/opentofu-module-vault-kubernetes-secrets-engine/commit/21d34dc5139d35dd7f86084d2c293707744a31c4))
* **roles:** reject a default TTL above the max TTL at plan time ([987c6fc](https://github.com/bouola/opentofu-module-vault-kubernetes-secrets-engine/commit/987c6fcc9a69269dee58fda6fb29b8435e1e393e))
* update token TTL inputs in Vault Kubernetes Secrets Engine module to use numeric values and add dependency on backend config ([c817e01](https://github.com/bouola/opentofu-module-vault-kubernetes-secrets-engine/commit/c817e019051211cdc1a31f5d253dd4384acf86ae))
