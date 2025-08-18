AAP Self-Service Role
====================

This Ansible role deploys the Red Hat AAP Self-Service Portal on OpenShift using Helm charts and dynamic plugin management.

## Description

The AAP Self-Service role automates the complete deployment of the Red Hat Ansible Automation Platform (AAP) Self-Service Portal, including:

- OAuth2 application configuration in AAP
- OpenShift namespace and secret management  
- Dynamic plugin registry build and deployment
- Helm chart deployment with dynamic plugin configuration
- Plugin upgrade capabilities without full redeployment

## Requirements

- OpenShift cluster with admin access
- Ansible Automation Platform instance
- Required Ansible collections:
  - `redhat.openshift`
  - `kubernetes.core`
  - `ansible.platform`

## Role Variables

See `defaults/main.yml` for all configurable variables. Key variables include:

- `controller_host`: AAP controller hostname
- `controller_username`: AAP admin username  
- `controller_password`: AAP admin password
- `openshift_namespace`: Target OpenShift namespace
- `helm_repo_url`: Helm repository URL
- `helm_chart_name`: Helm chart name
- `aap_ssl_verify`: SSL verification setting

## Plugin Management

### Plugin Files
Place plugin files in `files/plugins/`:
- Plugin packages: `*.tgz`
- Integrity files: `*.tgz.integrity`

### Supported Plugin Types
- Scaffolder backend modules
- Self-service frontend modules  
- Auth backend modules
- Catalog backend modules

### Version Handling
- Automatic version extraction from filenames
- Support for semantic versioning (x.y.z)
- Fallback to 'latest' for files without versions

## Tags

- `create_oauth`: Create AAP OAuth2 application
- `create_token`: Generate AAP token
- `create_namespace`: Create OpenShift namespace
- `create_secrets`: Create OpenShift secrets
- `build_plugin`: Build plugin registry
- `deploy_plugin`: Deploy plugin registry
- `helm`: Deploy/upgrade Helm chart
- `update_oauth`: Update OAuth with routes
- `upgrade_plugins`: Upgrade plugins only (new feature)

## Example Playbook

```yaml
- hosts: localhost
  gather_facts: false
  roles:
    - role: self-service
      vars:
        controller_host: "https://aap.example.com"
        controller_username: admin
        controller_password: "{{ vault_aap_password }}"
        openshift_namespace: self-service
```

## License

MIT

## Author Information

Red Hat AAP Self-Service Team
