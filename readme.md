
## 🧾 AAP Self Service Role

This document provides step-by-step instructions to install and configure the Red Hat AAP Self Service Portal using an Ansible role and a Helm chart on OpenShift.

---

## 📁 Repository Structure

```
aap-ss/
├── test-role.yml
├── requirements.yml
├── secrets.yml               # <== You create this file manually
├── role/
│   └── self-service/
│       ├── defaults/
│       ├── files/
│       │   ├── helm/
│       │   │   └── values.yml         # <== Static Helm values (dynamic plugins now in set_values)
│       │   └── plugins/
│       │       ├── ansible-plugin-backstage-*.tgz         # <== Plugin packages
│       │       ├── ansible-plugin-backstage-*.tgz.integrity # <== Integrity files  
│       │       └── ...
│       ├── tasks/
│       │   ├── main.yml
│       │   ├── oauth.yml
│       │   ├── create_token.yml
│       │   ├── namespace.yml
│       │   ├── oc_secrets.yml
│       │   ├── plugins.yml
│       │   ├── plugin_deploy.yml
│       │   ├── helm_values.yml
│       │   ├── upgrade_plugins.yml    # <== New upgrade functionality
│       │   └── update_aap_oauth.yml
│       └── templates/
```

---

## 🔐 Step 1: Create `secrets.yml` and Update `defaults/main.yml`

This file holds the required variables. It is **not** committed to version control (add it to `.gitignore`).

```yaml
# secrets.yml

controller_username: admin
controller_password: your_aap_admin_password
github_token: github-scm 
gitlab_token: gitlab-scm 

# AAP OAuth/user token will be created automatically

# defaults/main.yml
namespace: self-service #change if you want a different ns/project
controller_host: "" # AAP Route Endpoint
```

---

## 📦 Step 2: Add Dynamic Plugins

Place your `.tgz` plugin packages and their corresponding `.integrity` files in:

```
role/self-service/files/plugins/
```

Example:

```
role/self-service/files/plugins/
├── ansible-plugin-backstage-self-service-dynamic-1.5.0.tgz
├── ansible-plugin-backstage-self-service-dynamic-1.5.0.tgz.integrity
├── ansible-plugin-backstage-rhaap-dynamic-1.5.0.tgz
├── ansible-plugin-backstage-rhaap-dynamic-1.5.0.tgz.integrity
├── ansible-backstage-plugin-catalog-backend-module-rhaap-dynamic-1.5.0.tgz
├── ansible-backstage-plugin-catalog-backend-module-rhaap-dynamic-1.5.0.tgz.integrity
├── ansible-backstage-plugin-auth-backend-module-rhaap-provider-dynamic-1.5.0.tgz
├── ansible-backstage-plugin-auth-backend-module-rhaap-provider-dynamic-1.5.0.tgz.integrity
├── ansible-plugin-scaffolder-backend-module-backstage-rhaap-dynamic-1.5.0.tgz
├── ansible-plugin-scaffolder-backend-module-backstage-rhaap-dynamic-1.5.0.tgz.integrity
└── ...
```

**Important:** Each `.tgz` plugin file must have a corresponding `.integrity` file containing the SHA512 integrity hash. These will be used as the source for the plugin registry build and dynamically loaded during deployment.

---

## 🚀 Step 3: Run the Ansible Role

### Full Installation
You can run all steps using:

```bash
ansible-playbook test-role.yml

# MAC venv: 
ansible-playbook test-role.yml -e "ansible_python_interpreter=$(which python)"
```

### Individual Steps
You can also run individual steps using tags:

```bash
# Create OAuth2 application
ansible-playbook test-role.yml --tags create_oauth

# Create AAP token
ansible-playbook test-role.yml --tags create_token

# Create namespace
ansible-playbook test-role.yml --tags create_namespace

# Create secrets
ansible-playbook test-role.yml --tags create_secrets

# Build and deploy plugins
ansible-playbook test-role.yml --tags build_plugin,deploy_plugin

# Deploy helm chart
ansible-playbook test-role.yml --tags helm

# Update OAuth with route
ansible-playbook test-role.yml --tags update_oauth

# Upgrade plugins only (new feature)
ansible-playbook test-role.yml --tags upgrade_plugins
```

---

## 🔧 Step 4: What the Role Does

 Summary: What Happens in This Ansible Role
🔐 Create OAuth2 Application in AAP

File: oauth.yml

Tag: create_oauth

Description: Registers a new OAuth2 application in Ansible Automation Platform (AAP), to support authentication for a plugin or external service.

🔑 Create AAP Token

File: create_token.yml

Tag: create_token

Description: Generates a token (possibly personal or client credential-based) for the OAuth2 app in AAP to allow access to its APIs.

🛠️ Create OpenShift Namespace

File: namespace.yml

Tag: create_namespace

Description: Provisions the target namespace/project in OpenShift where the app will be deployed (e.g., self-service or self-service-dev).

🔐 Create OpenShift Secrets

File: oc_secrets.yml

Tags: create_secrets, create_rhaap_secret, create_scm_secret

Description: Creates Kubernetes secrets in the namespace, including:

secrets-rhaap: holding AAP token/config

secrets-scm: holding GitHub/GitLab tokens for source control integration

📦 Build Plugin Registry

File: plugins.yml

Tag: build_plugin

Description: Builds custom Backstage plugins and pushes them to an OpenShift ImageStream (via BuildConfig).

🚀 Deploy Plugin Registry App

File: plugin_deploy.yml

Tag: deploy_plugin

Description: Deploys the plugin registry to OpenShift using a Deployment + Service + Route.

🧮 Deploy AAP Self Service Helm Chart 

File: helm_values.yml

Tags: helm, helm_plugins, generate_helm_values

Description: Deploys AAP Self Service Helm chart with dynamic plugin configuration. Plugin configurations are now dynamically generated and applied via Helm set_values, with integrity hashes read from corresponding .integrity files.

🔁 Update AAP OAuth2 Application with RHAAP Route

File: update_aap_oauth.yml

Tag: update_oauth

Description: Once RHAAP is deployed, retrieves its Route and updates the AAP OAuth2 app with the correct redirect URI (e.g., /oauth2/callback/).

🔄 Upgrade Plugins (New Feature)

File: upgrade_plugins.yml

Tag: upgrade_plugins

Description: **New functionality** for upgrading existing plugin deployments:
- Automatically discovers all plugin files in the plugins directory
- Dynamically reads integrity values from .integrity files 
- Handles version number extraction from filenames (or defaults to 'latest')
- Redeploys plugin registry with updated plugins
- Upgrades Helm chart with new dynamic plugin configuration
- Supports plugins with or without version numbers in filenames

This allows you to update plugins without full redeployment by simply adding new plugin files and running the upgrade_plugins tag.

---

## 🔄 Plugin Upgrade Workflow

### When to Use
Use the upgrade plugins functionality when you have an existing AAP Self Service deployment and want to:
- Add new plugins
- Update existing plugins to newer versions
- Refresh plugin integrity hashes
- Update plugin configurations without full redeployment

### How to Upgrade Plugins

1. **Add New Plugin Files**: Place new/updated `.tgz` files and their `.integrity` files in `role/self-service/files/plugins/`

2. **Run Upgrade**: Execute the upgrade workflow:
   ```bash
   ansible-playbook test-role.yml --tags upgrade_plugins
   ```

3. **What Happens**:
   - Automatically discovers all plugin files in the plugins directory
   - Extracts version numbers from filenames (supports semantic versioning)
   - Reads integrity hashes from `.integrity` files
   - Redeploys the plugin registry with all plugins
   - Updates the Helm chart with new dynamic plugin configuration
   - Maintains existing configurations for known plugin types

### Plugin File Requirements
- Plugin files must follow the naming convention: `plugin-name-version.tgz`
- Each `.tgz` file must have a corresponding `.integrity` file
- Version numbers are optional but recommended for tracking
- Integrity files should contain SHA512 hashes

---

## 📦 Helm Chart

The Helm chart deployed is:

```yaml
chart: https://charts.openshift.io
name: redhat-rhaap-self-service-preview
```

---

## ✅ Prerequisites

* You must have access to a running OpenShift cluster
* You must have `oc` and `kubectl` access with cluster-admin permissions
* Your local machine must have:

  * `ansible`
  * `redhat.openshift` and `ansible.platform` collections installed

```bash
ansible-galaxy collection install redhat.openshift
ansible-galaxy collection install ansible.platform
```

---

## ✅ Optional: requirements.yml

To manage collections in a consistent way, create `requirements.yml`:

```yaml
collections:
  - name: redhat.openshift
  - name: ansible.platform
```

Then run:

```bash
ansible-galaxy install -r requirements.yml
```

---

## 🔧 Recent Updates & New Features

### Dynamic Plugin Management
- **Plugin configurations moved**: Dynamic plugins are no longer static in `values.yml` but are dynamically generated and applied via Helm `set_values`
- **Integrity file support**: Each plugin now requires a corresponding `.integrity` file containing SHA512 hashes
- **Automatic discovery**: The system automatically discovers all plugin files in the plugins directory

### New Upgrade Workflow
- **Upgrade plugins tag**: New `upgrade_plugins` tag allows updating plugins without full redeployment
- **Version handling**: Automatic version extraction from filenames with fallback support
- **Selective updates**: Update only plugins without affecting other components

### Plugin Configuration
- Plugin configurations are now dynamically generated based on plugin types:
  - **Scaffolder plugins**: Backend configuration with null values
  - **Self-service plugins**: Frontend configuration with routes, mount points, and extensions
  - **Auth plugins**: Backend configuration with empty plugin config
  - **Catalog plugins**: Basic configuration without additional settings

### Backward Compatibility
- Existing deployments can use the new upgrade functionality
- Static plugins (GitHub/GitLab scaffolder modules) remain unchanged
- All existing tags and functionality preserved

