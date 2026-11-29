---
name: bump-kubernetes-version
description: Bumps the Kubernetes version strings to a target X.Y across the pinned files in ansible-kubernetes (canonical default, CI matrix, and doc/test literals).
license: Apache-2.0
---

# Bump Kubernetes Version

The user supplies the target Kubernetes version in the format `X.Y`. If the supplied version does not match the pattern X.Y (two dot-separated integers, no leading v), respond with: "Invalid version format. Please supply the version as X.Y, e.g. 1.37." If the supplied version is less than or equal to the `kubernetes_version` currently set in `roles/kubernetes-defaults/defaults/main.yml`, respond with: "Supplied version X.Y is not newer than the current pinned version. Please supply a higher target version." Otherwise, apply it to every place the version is hardcoded, leaving dynamic placeholders untouched:

Update only these files and no others unless explicitly instructed.

- `.github/ISSUE_TEMPLATE/bug_report.md` — any references to the Kubernetes version.
- `.github/copilot-instructions.md` — any references to the Kubernetes version. Every enumeration of supported versions (range notation, comma-separated lists, matrix descriptions) must contain exactly three entries derived arithmetically from the target: the two immediately preceding minor versions and the target itself, i.e. `X.(Y-2)`, `X.(Y-1)`, `X.Y` (e.g. for target `1.38`: `1.36`, `1.37`, `1.38`). Ignore whatever versions happen to be listed today.
- `.github/workflows/cluster-tests.yml` — the `kubernetes_version` CI matrix entry for the install-cluster job. In the test-upgrade job, the `start_version` list must contain exactly two dictionaries (use the exact YAML key names `start`, `intermediate`, and `end`):
  1. Item 1: `start: X.(Y-2)`, `intermediate: X.(Y-1)`, `end: X.Y`
  2. Item 2: `start: X.(Y-1)`, `intermediate: Skip` (the literal string `"Skip"`), `end: X.Y`
- `.github/workflows/conformance.yaml` - the KUBERNETES_VERSION environment variable.
- `ci-cd/test/install.sh` — any references to the Kubernetes version.
- `ci-cd/test/tofu/variables.tf` — any references to the Kubernetes version.
- `ci-cd/test/upgrade.sh` — any references to the Kubernetes version.
- `roles/kubernetes-defaults/defaults/main.yml` — update three spots:
  1. Set the canonical `kubernetes_version:` default to `X.Y`.
  2. Set `kubernetes_supported_versions` to exactly `[X.(Y-2), X.(Y-1), X.Y]`.
  3. Update the version number in the URL within the `kubernetes_admission_control_plugins_versioned` comment string to `X.Y`.
- `test/install.sh` — any references to the Kubernetes version.
- `test/main.tf` — any references to the Kubernetes version.
- `test/upgrade.sh` — any references to the Kubernetes version.

Create new versioned template files and no others unless explicitly instructed.

- `roles/kubernetes-control-plane/templates/admission-configuration-<versioned>.yaml.j2` — create a new versioned template file for the target Kubernetes version based on the previous versioned template. Update all hardcoded Kubernetes version references within the template to the new target version. Replace `<versioned>` within the filename with the target version `X.Y`.
- `roles/kubernetes-control-plane/templates/encryption-<versioned>.yaml.j2` — create a new versioned template file for the target Kubernetes version based on the previous versioned template. Update all hardcoded Kubernetes version references within the template to the new target version. Replace `<versioned>` within the filename with the target version `X.Y`.
- `roles/kubernetes-control-plane/templates/etcd-patch-<versioned>.yaml.j2` — create a new versioned template file for the target Kubernetes version based on the previous versioned template. Update all hardcoded Kubernetes version references within the template to the new target version. Replace `<versioned>` within the filename with the target version `X.Y`.
- `roles/kubernetes-control-plane/templates/kube-api-authentication-<versioned>.yaml.j2` — create a new versioned template file for the target Kubernetes version based on the previous versioned template. Update all hardcoded Kubernetes version references within the template to the new target version. Replace `<versioned>` within the filename with the target version `X.Y`.
- `roles/kubernetes-control-plane/templates/kube-api-authorization-<versioned>.yaml.j2` — create a new versioned template file for the target Kubernetes version based on the previous versioned template. Update all hardcoded Kubernetes version references within the template to the new target version. Replace `<versioned>` within the filename with the target version `X.Y`.
- `roles/kubernetes-control-plane/templates/kubeadm-init-<versioned>.yaml.j2` — create a new versioned template file for the target Kubernetes version based on the previous versioned template. Update all hardcoded Kubernetes version references within the template to the new target version. Replace `<versioned>` within the filename with the target version `X.Y`.
- `roles/kubernetes-control-plane/templates/kubeadm-join-<versioned>.yaml.j2` — create a new versioned template file for the target Kubernetes version based on the previous versioned template. Update all hardcoded Kubernetes version references within the template to the new target version. Replace `<versioned>` within the filename with the target version `X.Y`.
- `roles/kubernetes-upgrade/templates/kubeadm-upgrade-<versioned>.yml.j2` — create a new versioned template file for the target Kubernetes version based on the previous versioned template. Update all hardcoded Kubernetes version references within the template to the new target version. Replace `<versioned>` within the filename with the target version `X.Y`.
- `roles/kubernetes-worker/templates/worker-kubeadm-<versioned>.yaml.j2` — create a new versioned template file for the target Kubernetes version based on the previous versioned template. Update all hardcoded Kubernetes version references within the template to the new target version. Replace `<versioned>` within the filename with the target version `X.Y`.

Do not touch shell-script variables such as `${KUBERNETES_VERSION}`/`${TF_VAR_kubernetes_version}`; those derive from the inputs above. If a listed file is not found or contains no matching version string, include a note in the diff output stating the file was skipped and why. Report the change as a unified diff showing every modified line.
