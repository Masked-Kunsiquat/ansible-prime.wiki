# 🛠️ Ansible Repo Wiki

Welcome to the **Ansible Monorepo Wiki**! This wiki serves as a **central knowledge base** for managing, contributing to, and using the repository.

---

## 📌 Overview
This repository contains **modular Ansible playbooks and roles** to automate infrastructure deployment and management.

- **Idempotency:** Playbooks can run multiple times without side effects.
- **Security:** Uses **1Password CLI for secrets management**.
- **Standardization:** Follows **structured coding conventions**.

---

## 📂 Repository Structure
| Section | Description |
|---------|------------|
| [`README.md`](../blob/main/README.md) | Main documentation for the repo |
| [`CODE_STANDARDS.md`](../blob/main/CODE_STANDARDS.md) | Coding guidelines and best practices |
| [`CONTRIBUTING.md`](../blob/main/CONTRIBUTING.md) | How to contribute, PR guidelines |
| [`CHANGELOG.md`](../blob/main/CHANGELOG.md) | Version history of changes |

---

## 🚀 Getting Started
### Prerequisites
- Install **Ansible**:
  ```sh
  sudo apt install ansible

- Install **1Password CLI** for secrets:
  ```sh
  brew install 1password-cli  # macOS
  sudo apt install 1password-cli  # Linux
  ```

### Clone the Repository
```sh
git clone https://github.com/Masked-Kunsiquat/ansible-prime.git
cd ansible-monorepo
```

## 🛠️ Contribution Guidelines
📖 **Before contributing**, please read:

- [`CODE_STANDARDS.md`](../blob/main/CODE_STANDARDS.md)
- [`CONTRIBUTING.md`](../blob/main/CONTRIBUTING.md)

To submit a Pull Request (PR):

1. Fork the repository.
2. Create a new feature branch:

    ```sh
    git checkout -b feature/my-new-feature
    ```

3. Follow [commit message guidelines](https://github.com/Masked-Kunsiquat/ansible-prime/blob/main/CONTRIBUTING.md#pull-request-guidelines).
4. Submit a **well-documented PR**.

## 🔄 CI/CD & Testing
- Lint before committing:
  ```sh
  ansible-lint playbooks/*.yml
  ```

- **GitHub Actions CI/CD** ensures all PRs meet quality standards before merging.
- **Pre-commit hooks** are enforced for YAML and Ansible linting.

## 📌 Versioning & Release Process
- All changes are tracked in [`CHANGELOG.md`](../blob/main/CHANGELOG.md).
- Releases follow semantic versioning (`vX.Y.Z`).
- Run `npx semantic-release` to generate a new release.

## 📜 License
This project is licensed under the [**MIT License**](../blob/main/LICENSE.md).

## 🔥 Need Help? Join the discussions!
## 👉 [Open an Issue](https://github.com/Masked-Kunsiquat/ansible-prime/issues/new/choose) if you have questions or suggestions.