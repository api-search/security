---
anonymous_access: false
api_key_in: []
api_specs:
- filename: guidecx-custom-fields-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Custom Fields API
  slug: guidecx-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-custom-fields-api-openapi.yml
- filename: guidecx-custom-merge-tags-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Custom Merge Tags API
  slug: guidecx-custom-merge-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-custom-merge-tags-api-openapi.yml
- filename: guidecx-milestones-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Milestones API
  slug: guidecx-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-milestones-api-openapi.yml
- filename: guidecx-notes-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Notes API
  slug: guidecx-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-notes-api-openapi.yml
- filename: guidecx-project-tags-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Project Tags API
  slug: guidecx-project-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-project-tags-api-openapi.yml
- filename: guidecx-projects-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Projects API
  slug: guidecx-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-projects-api-openapi.yml
- filename: guidecx-task-groups-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Task Groups API
  slug: guidecx-task-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-task-groups-api-openapi.yml
- filename: guidecx-task-tags-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Task Tags API
  slug: guidecx-task-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-task-tags-api-openapi.yml
- filename: guidecx-tasks-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Tasks API
  slug: guidecx-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-tasks-api-openapi.yml
- filename: guidecx-templates-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Templates API
  slug: guidecx-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-templates-api-openapi.yml
- filename: guidecx-time-management-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Time Management API
  slug: guidecx-time-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-time-management-api-openapi.yml
- filename: guidecx-users-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Users API
  slug: guidecx-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-users-api-openapi.yml
- filename: guidecx-webhooks-api-openapi.yml
  format: yaml
  label: GUIDEcx, Inc. Webhooks API
  slug: guidecx-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guidecx/openapi/guidecx-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods for GUIDEcx as documented
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: GUIDEcx, Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: GUIDEcx, Inc. declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: GUIDEcx, Inc.
provider_slug: guidecx
scheme_count: 2
schemes:
- evidence: 'Authorization: Bearer YOUR_API_TOKEN'
  header: Authorization
  location: header
  name: Guidecx API Bearer Token
  type: http-bearer
- evidence: To use Single Sign On (SSO), you must have a cloud identity provider (IdP) or federation service in place that supports authentication via SAML 2.0.
  name: SAML 2.0 SSO
  type: other
slug: guidecx-authentication
source_filename: guidecx-authentication.yml
source_heading: Authentication Profile
source_url: https://help.guidecx.com/en/articles/5643518-single-sign-on-sso-setup.md
source_yaml: "generated: '2026-12-03'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.guidecx.com/en/articles/5643518-single-sign-on-sso-setup.md\nsources:\n- https://help.guidecx.com/en/articles/5643518-single-sign-on-sso-setup.md\n- https://help.guidecx.com/en/articles/16529766-embedded-onboarding-portal-2-0.md\n- https://help.guidecx.com/en/articles/8388824-netsuite-integration-setup.md\n- https://help.guidecx.com/en/articles/5611145-getting-started-with-guidecx.md\ndescription: Authentication methods for GUIDEcx as documented\nschemes:\n- type: http-bearer\n  name: Guidecx API Bearer Token\n  evidence: 'Authorization: Bearer YOUR_API_TOKEN'\n  location: header\n  header: Authorization\n- type: other\n  name: SAML 2.0 SSO\n  evidence: To use Single Sign On (SSO), you must have a cloud identity provider (IdP) or federation service in place that supports authentication\n    via SAML 2.0.\ndocs: https://help.guidecx.com/en/articles/5643518-single-sign-on-sso-setup.md\n"
source_yaml_url: https://artifacts.apis.io/guidecx/authentication/guidecx-authentication.yml
summary_line: 2 schemes
tags:
- Customer Onboarding
- Software-as-a-Service
- CRM Integration
- Artificial Intelligence
- Project Management
---
