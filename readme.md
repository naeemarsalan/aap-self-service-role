
# 🚀 AAP Self-Service Portal

Automated deployment of Red Hat Ansible Automation Platform (AAP) Self-Service Portal on OpenShift using Ansible and Helm.

## 📋 Table of Contents

- [Overview](#-overview)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [Configuration](#-configuration)
- [Plugin Management](#-plugin-management)
- [Usage](#-usage)
- [Workflows](#-workflows)
- [Troubleshooting](#-troubleshooting)
- [Architecture](#-architecture)

## 🎯 Overview

This project provides a complete automation solution for deploying the AAP Self-Service Portal, featuring:

- **🔄 Dynamic Plugin Management** - Automatically discover and configure plugins
- **🔐 OAuth Integration** - Seamless AAP authentication setup
- **📦 Helm-based Deployment** - Cloud-native deployment patterns
- **🔧 Plugin Upgrades** - Update plugins without full redeployment
- **🧹 Complete Cleanup** - Remove all components cleanly

## ✅ Prerequisites

### Required Access
- **OpenShift cluster** with admin permissions
- **AAP instance** with admin credentials
- **Local tools**: `ansible`, `oc`, `kubectl`

### Required Collections
```bash
ansible-galaxy collection install redhat.openshift
ansible-galaxy collection install kubernetes.core
ansible-galaxy collection install ansible.platform
```

## 🚀 Quick Start

### 1. Clone and Setup
```bash
git clone <repo-url>
cd aap-self-service
```

### 2. Create Configuration
Create `secrets.yml` (add to `.gitignore`):
```yaml
controller_username: admin
controller_password: your_aap_password
controller_host: "https://your-aap-host.com"
github_token: your_github_token    # Optional
gitlab_token: your_gitlab_token    # Optional
```

### 3. Add Plugins
Place plugin files in `self-service/files/plugins/`:
```
plugins/
├── ansible-plugin-backstage-self-service-dynamic-1.5.0.tgz
├── ansible-plugin-backstage-self-service-dynamic-1.5.0.tgz.integrity
├── ansible-backstage-plugin-catalog-backend-module-rhaap-dynamic-1.5.0.tgz
├── ansible-backstage-plugin-catalog-backend-module-rhaap-dynamic-1.5.0.tgz.integrity
└── ... (other plugins)
```

### 4. Deploy
```bash
# Full deployment
ansible-playbook test-role.yml

# macOS with virtual environment
ansible-playbook test-role.yml -e "ansible_python_interpreter=$(which python)"
```

---

## ⚙️ Configuration

### Environment Settings
Customize deployment in `self-service/defaults/main.yml`:

```yaml
# Namespace and naming
openshift_namespace: self-service-dev
helm_release_name: self-service-dev
aap_oauth_client_name: "Self Service - Dev"

# Helm settings
helm_chart_version: "1.0.1"
helm_repo_url: "https://charts.openshift.io"
helm_chart_name: "redhat-rhaap-self-service-preview"

# Security settings
controller_verify_ssl: true
aap_ssl_verify: true
```

### Optional Settings
```yaml
# Optional: Custom namespace
openshift_namespace: my-custom-namespace

# Optional: SCM tokens for source control integration
github_token: your_github_token
gitlab_token: your_gitlab_token
```

## 🔌 Plugin Management

### Plugin File Requirements
- **Package files**: `*.tgz` containing the plugin code
- **Integrity files**: `*.tgz.integrity` containing SHA512 hash
- **Naming convention**: `plugin-name-version.tgz` (version is optional)

### Supported Plugin Types
The system automatically configures plugins based on their names:

| Plugin Type | Detection Pattern | Configuration |
|-------------|------------------|---------------|
| **Scaffolder Backend** | `scaffolder-backend-module` | Backend with null config |
| **Self-Service Frontend** | `self-service` | Frontend with routes & extensions |
| **Auth Backend** | `auth-backend-module` | Backend with empty config |
| **Catalog Backend** | `catalog-backend-module` | Basic configuration |

### Dynamic Features
- **🔍 Auto-discovery**: Finds all plugins in the directory
- **📝 Version extraction**: Reads versions from filenames
- **🔒 Integrity validation**: Uses SHA512 hashes for security
- **🌐 Clean URLs**: Removes version numbers from registry URLs

## 📋 Usage

### Main Workflows

```bash
# 🚀 Full Installation
ansible-playbook test-role.yml

# 🔄 Upgrade Plugins Only
ansible-playbook upgrade-plugins.yml

# 🧹 Complete Cleanup
ansible-playbook cleanup-role.yml
```

### Granular Control

```bash
# Individual components
ansible-playbook test-role.yml --tags create_oauth
ansible-playbook test-role.yml --tags create_token
ansible-playbook test-role.yml --tags create_namespace
ansible-playbook test-role.yml --tags create_secrets
ansible-playbook test-role.yml --tags build_plugin
ansible-playbook test-role.yml --tags deploy_plugin
ansible-playbook test-role.yml --tags helm
ansible-playbook test-role.yml --tags update_oauth

# Combined operations
ansible-playbook test-role.yml --tags "build_plugin,deploy_plugin"
```

### 🚀 **Installation Workflow**
Complete deployment from scratch:

1. **🔐 OAuth Setup** - Creates OAuth2 application in AAP
2. **🔑 Token Generation** - Generates AAP access token  
3. **🛠️ Infrastructure** - Creates OpenShift namespace
4. **🔒 Secrets Management** - Configures AAP and SCM secrets
5. **📦 Plugin Registry** - Builds and deploys plugin registry
6. **⚙️ Helm Deployment** - Deploys AAP Self-Service with dynamic plugins
7. **🔄 OAuth Update** - Updates OAuth with final routes

### 🔄 **Plugin Upgrade Workflow**
Update plugins in existing deployment:

1. **📁 Plugin Discovery** - Finds all plugin files automatically
2. **📝 Version Processing** - Extracts versions and generates clean URLs
3. **🔒 Integrity Reading** - Reads SHA512 hashes from `.integrity` files
4. **🏗️ Registry Rebuild** - Rebuilds plugin registry with new plugins
5. **📦 Registry Deploy** - Redeploys plugin registry service
6. **⚡ Helm Upgrade** - Updates Helm chart with new plugin configuration

### 🧹 **Cleanup Workflow** 
Complete environment removal:

1. **📦 Helm Removal** - Removes Helm release and charts
2. **💾 PVC Cleanup** - Discovers and removes orphaned PVCs
3. **🔧 Service Cleanup** - Removes plugin registry components
4. **🔒 Secret Cleanup** - Removes application secrets
5. **🔐 OAuth Cleanup** - Removes AAP OAuth application and tokens
6. **🗂️ Namespace Cleanup** - Optionally removes namespace

## 🔍 Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| **Plugin build fails** | `.integrity` files uploaded | Fixed: Only `.tgz` files uploaded now |
| **OAuth errors** | Wrong redirect URI | Check route after Helm deployment |
| **Permission denied** | Missing cluster admin | Verify OpenShift admin access |
| **Plugin not loading** | Missing integrity file | Ensure `.tgz.integrity` file exists |

### Debug Commands
```bash
# Check plugin registry logs
oc logs deployment/plugin-registry -n <namespace>

# Verify Helm deployment
helm list -n <namespace>

# Check AAP OAuth apps
curl -u admin:password https://aap-host/api/v2/applications/

# View plugin files in registry
oc exec deployment/plugin-registry -- ls -la /opt/app-root/src/
```

## 🏗️ Architecture

### Component Overview
```mermaid
graph TB
    A[AAP Controller] --> B[OAuth Application]
    B --> C[Self-Service Portal]
    C --> D[Plugin Registry]
    D --> E[Dynamic Plugins]
    C --> F[OpenShift Routes]
    G[Ansible Role] --> H[Helm Chart]
    H --> C
```

### File Structure
```
aap-self-service/
├── 📜 Playbooks
│   ├── test-role.yml          # Main installation
│   ├── upgrade-plugins.yml    # Plugin upgrades
│   └── cleanup-role.yml       # Complete cleanup
├── 🔧 Configuration
│   ├── secrets.yml           # User credentials (create this)
│   └── requirements.yml      # Ansible collections
└── 🎭 Role: self-service/
    ├── 📂 defaults/          # Default variables
    ├── 📂 files/
    │   ├── 📂 helm/          # Helm values
    │   └── 📂 plugins/       # Plugin packages + integrity
    └── 📂 tasks/             # Ansible automation
        ├── main.yml          # Main workflow
        ├── oauth.yml         # AAP OAuth setup
        ├── create_token.yml  # Token generation
        ├── namespace.yml     # OpenShift namespace
        ├── oc_secrets.yml    # Secret management
        ├── plugins.yml       # Plugin registry build
        ├── plugin_deploy.yml # Plugin registry deploy
        ├── helm_values.yml   # Helm deployment
        ├── upgrade_plugins.yml # Plugin upgrades
        ├── update_aap_oauth.yml # OAuth route update
        └── cleanup.yml       # Environment cleanup
```

### Technology Stack
- **🎭 Ansible** - Automation and orchestration
- **☸️ OpenShift/Kubernetes** - Container platform
- **📦 Helm** - Application deployment
- **🔐 AAP OAuth** - Authentication integration
- **🔌 Backstage** - Developer portal framework

---

*For additional support, check the troubleshooting section or review the task-specific documentation in each YAML file.*

