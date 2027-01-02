---
anonymous_access: false
api_key_in: []
api_specs:
- filename: triliodata-openapi-generated.yml
  format: yaml
  label: Trilio for OpenStack API
  slug: trilio-for-openstack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triliodata/openapi/_ae-authored/triliodata-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Trilio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trilio declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Trilio
provider_slug: triliodata
scheme_count: 1
schemes:
- description: Every API Guide operation lists headers X-Auth-Project-Id (Project to run the authentication against) and X-Auth-Token (Authentication Token to use); tokens are issued by the OpenStack Keystone of the cloud hosting the self-hosted WLM API.
  header: X-Auth-Token
  in: header
  name: OpenStack Keystone token
  type: apiKey
slug: triliodata-authentication
source_filename: triliodata-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.trilio.io/openstack/api-guide/workloads.md\ndocs: https://docs.trilio.io/openstack/api-guide\nschemes:\n- name: OpenStack Keystone token\n  type: apiKey\n  in: header\n  header: X-Auth-Token\n  description: Every API Guide operation lists headers X-Auth-Project-Id (Project to run the authentication against) and X-Auth-Token (Authentication Token to use); tokens are issued by the OpenStack Keystone\n    of the cloud hosting the self-hosted WLM API.\nnote: The saved OpenAPI declares no securitySchemes; this profile is read from the docs. Trilio for Kubernetes is operated via the Kubernetes API (kubeconfig/RBAC); its management console supports kubeconfig\n  and OIDC/LDAP/OpenShift via Dex.\n"
source_yaml_url: https://artifacts.apis.io/triliodata/authentication/triliodata-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Backup
- Disaster Recovery
- Kubernetes
- OpenStack
- OpenShift
- Data Protection
- Cloud-Native
---
