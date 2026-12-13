---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: vmware-clusters-api-openapi.yml
  format: yaml
  label: VMware Clusters API
  slug: vmware-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware/openapi/vmware-clusters-api-openapi.yml
- filename: vmware-content-library-api-openapi.yml
  format: yaml
  label: VMware Content Library API
  slug: vmware-content-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware/openapi/vmware-content-library-api-openapi.yml
- filename: vmware-datastores-api-openapi.yml
  format: yaml
  label: VMware Datastores API
  slug: vmware-datastores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware/openapi/vmware-datastores-api-openapi.yml
- filename: vmware-folders-api-openapi.yml
  format: yaml
  label: VMware Folders API
  slug: vmware-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware/openapi/vmware-folders-api-openapi.yml
- filename: vmware-hosts-api-openapi.yml
  format: yaml
  label: VMware Hosts API
  slug: vmware-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware/openapi/vmware-hosts-api-openapi.yml
- filename: vmware-networks-api-openapi.yml
  format: yaml
  label: VMware Networks API
  slug: vmware-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware/openapi/vmware-networks-api-openapi.yml
- filename: vmware-resource-pools-api-openapi.yml
  format: yaml
  label: VMware Resource Pools API
  slug: vmware-resource-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware/openapi/vmware-resource-pools-api-openapi.yml
- filename: vmware-session-api-openapi.yml
  format: yaml
  label: VMware Session API
  slug: vmware-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware/openapi/vmware-session-api-openapi.yml
- filename: vmware-storage-policies-api-openapi.yml
  format: yaml
  label: VMware Storage Policies API
  slug: vmware-storage-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware/openapi/vmware-storage-policies-api-openapi.yml
- filename: vmware-tagging-api-openapi.yml
  format: yaml
  label: VMware Tagging API
  slug: vmware-tagging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware/openapi/vmware-tagging-api-openapi.yml
- filename: vmware-vm-guest-api-openapi.yml
  format: yaml
  label: VMware VM Guest API
  slug: vmware-vm-guest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware/openapi/vmware-vm-guest-api-openapi.yml
- filename: vmware-vm-hardware-api-openapi.yml
  format: yaml
  label: VMware VM Hardware API
  slug: vmware-vm-hardware-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware/openapi/vmware-vm-hardware-api-openapi.yml
- filename: vmware-vm-power-api-openapi.yml
  format: yaml
  label: VMware VM Power API
  slug: vmware-vm-power-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware/openapi/vmware-vm-power-api-openapi.yml
- filename: vmware-vms-api-openapi.yml
  format: yaml
  label: VMware V Ms API
  slug: vmware-vms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware/openapi/vmware-vms-api-openapi.yml
- filename: vmware-data-centers-api-openapi.yml
  format: yaml
  label: VMware Data Centers API
  slug: vmware-data-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware/openapi/vmware-data-centers-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: VMware Authentication
name_suffix: Authentication
oauth_flows: []
overview: VMware secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: VMware
provider_slug: vmware
scheme_count: 2
schemes:
- description: Session token obtained from POST /session. Include this header in all subsequent API requests.
  in: header
  name: sessionAuth
  parameter: vmware-api-session-id
  sources:
  - openapi/vmware-clusters-api-openapi.yml
  - openapi/vmware-content-library-api-openapi.yml
  - openapi/vmware-data-centers-api-openapi.yml
  - openapi/vmware-datastores-api-openapi.yml
  - openapi/vmware-folders-api-openapi.yml
  - openapi/vmware-hosts-api-openapi.yml
  - openapi/vmware-networks-api-openapi.yml
  - openapi/vmware-resource-pools-api-openapi.yml
  - openapi/vmware-session-api-openapi.yml
  - openapi/vmware-storage-policies-api-openapi.yml
  - openapi/vmware-tagging-api-openapi.yml
  - openapi/vmware-vm-guest-api-openapi.yml
  - openapi/vmware-vm-hardware-api-openapi.yml
  - openapi/vmware-vm-power-api-openapi.yml
  - openapi/vmware-vms-api-openapi.yml
  type: apiKey
- description: HTTP Basic authentication using vCenter Server credentials. Used primarily for creating sessions.
  name: basicAuth
  scheme: basic
  sources:
  - openapi/vmware-clusters-api-openapi.yml
  - openapi/vmware-content-library-api-openapi.yml
  - openapi/vmware-data-centers-api-openapi.yml
  - openapi/vmware-datastores-api-openapi.yml
  - openapi/vmware-folders-api-openapi.yml
  - openapi/vmware-hosts-api-openapi.yml
  - openapi/vmware-networks-api-openapi.yml
  - openapi/vmware-resource-pools-api-openapi.yml
  - openapi/vmware-session-api-openapi.yml
  - openapi/vmware-storage-policies-api-openapi.yml
  - openapi/vmware-tagging-api-openapi.yml
  - openapi/vmware-vm-guest-api-openapi.yml
  - openapi/vmware-vm-hardware-api-openapi.yml
  - openapi/vmware-vm-power-api-openapi.yml
  - openapi/vmware-vms-api-openapi.yml
  type: http
slug: vmware-authentication
source_filename: vmware-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/vmware-clusters-api-openapi.yml, openapi/vmware-content-library-api-openapi.yml,\n  openapi/vmware-data-centers-api-openapi.yml, openapi/vmware-datastores-api-openapi.yml, openapi/vmware-folders-api-openapi.yml,\n  openapi/vmware-hosts-api-openapi.yml, openapi/vmware-networks-api-openapi.yml, openapi/vmware-resource-pools-api-openapi.yml,\n  openapi/vmware-session-api-openapi.yml, openapi/vmware-storage-policies-api-openapi.yml, openapi/vmware-tagging-api-openapi.yml,\n  openapi/vmware-vm-guest-api-openapi.yml ...\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: sessionAuth\n  type: apiKey\n  in: header\n  parameter: vmware-api-session-id\n  description: Session token obtained from POST /session. Include this header in all subsequent\n    API requests.\n  sources:\n  - openapi/vmware-clusters-api-openapi.yml\n  - openapi/vmware-content-library-api-openapi.yml\n  - openapi/vmware-data-centers-api-openapi.yml\n\
  \  - openapi/vmware-datastores-api-openapi.yml\n  - openapi/vmware-folders-api-openapi.yml\n  - openapi/vmware-hosts-api-openapi.yml\n  - openapi/vmware-networks-api-openapi.yml\n  - openapi/vmware-resource-pools-api-openapi.yml\n  - openapi/vmware-session-api-openapi.yml\n  - openapi/vmware-storage-policies-api-openapi.yml\n  - openapi/vmware-tagging-api-openapi.yml\n  - openapi/vmware-vm-guest-api-openapi.yml\n  - openapi/vmware-vm-hardware-api-openapi.yml\n  - openapi/vmware-vm-power-api-openapi.yml\n  - openapi/vmware-vms-api-openapi.yml\n- name: basicAuth\n  type: http\n  scheme: basic\n  description: HTTP Basic authentication using vCenter Server credentials. Used primarily for\n    creating sessions.\n  sources:\n  - openapi/vmware-clusters-api-openapi.yml\n  - openapi/vmware-content-library-api-openapi.yml\n  - openapi/vmware-data-centers-api-openapi.yml\n  - openapi/vmware-datastores-api-openapi.yml\n  - openapi/vmware-folders-api-openapi.yml\n  - openapi/vmware-hosts-api-openapi.yml\n\
  \  - openapi/vmware-networks-api-openapi.yml\n  - openapi/vmware-resource-pools-api-openapi.yml\n  - openapi/vmware-session-api-openapi.yml\n  - openapi/vmware-storage-policies-api-openapi.yml\n  - openapi/vmware-tagging-api-openapi.yml\n  - openapi/vmware-vm-guest-api-openapi.yml\n  - openapi/vmware-vm-hardware-api-openapi.yml\n  - openapi/vmware-vm-power-api-openapi.yml\n  - openapi/vmware-vms-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/vmware/authentication/vmware-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Cloud Computing
- Container Management
- Hybrid Cloud
- Infrastructure
- Virtualization
- VMware
- Data Center
---
