---
api_specs:
- filename: cephable-agent-api-openapi.yml
  format: yaml
  label: Cephable Agent API
  slug: cephable-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-agent-api-openapi.yml
- filename: cephable-authentication-api-openapi.yml
  format: yaml
  label: Cephable Authentication API
  slug: cephable-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-authentication-api-openapi.yml
- filename: cephable-clientapplication-api-openapi.yml
  format: yaml
  label: Cephable Client Application API
  slug: cephable-clientapplication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-clientapplication-api-openapi.yml
- filename: cephable-clientonboarding-api-openapi.yml
  format: yaml
  label: Cephable Client Onboarding API
  slug: cephable-clientonboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-clientonboarding-api-openapi.yml
- filename: cephable-config-api-openapi.yml
  format: yaml
  label: Cephable Config API
  slug: cephable-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-config-api-openapi.yml
- filename: cephable-device-api-openapi.yml
  format: yaml
  label: Cephable Device API
  slug: cephable-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-device-api-openapi.yml
- filename: cephable-devicecommand-api-openapi.yml
  format: yaml
  label: Cephable Device Command API
  slug: cephable-devicecommand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-devicecommand-api-openapi.yml
- filename: cephable-deviceprofile-api-openapi.yml
  format: yaml
  label: Cephable Device Profile API
  slug: cephable-deviceprofile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-deviceprofile-api-openapi.yml
- filename: cephable-license-api-openapi.yml
  format: yaml
  label: Cephable License API
  slug: cephable-license-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-license-api-openapi.yml
- filename: cephable-mcpserver-api-openapi.yml
  format: yaml
  label: Cephable MCP Server API
  slug: cephable-mcpserver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-mcpserver-api-openapi.yml
- filename: cephable-modelreference-api-openapi.yml
  format: yaml
  label: Cephable Model Reference API
  slug: cephable-modelreference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-modelreference-api-openapi.yml
- filename: cephable-organization-api-openapi.yml
  format: yaml
  label: Cephable Organization API
  slug: cephable-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-organization-api-openapi.yml
- filename: cephable-organizationscim-api-openapi.yml
  format: yaml
  label: Cephable Organization SCIM API
  slug: cephable-organizationscim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-organizationscim-api-openapi.yml
- filename: cephable-scim-api-openapi.yml
  format: yaml
  label: Cephable SCIM API
  slug: cephable-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-scim-api-openapi.yml
- filename: cephable-scope-api-openapi.yml
  format: yaml
  label: Cephable Scope API
  slug: cephable-scope-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-scope-api-openapi.yml
- filename: cephable-skill-api-openapi.yml
  format: yaml
  label: Cephable Skill API
  slug: cephable-skill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-skill-api-openapi.yml
- filename: cephable-systemnotifications-api-openapi.yml
  format: yaml
  label: Cephable System Notifications API
  slug: cephable-systemnotifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-systemnotifications-api-openapi.yml
- filename: cephable-user-api-openapi.yml
  format: yaml
  label: Cephable User API
  slug: cephable-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-user-api-openapi.yml
- filename: cephable-health-check-api-openapi.yml
  format: yaml
  label: Cephable Health Check API
  slug: cephable-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-health-check-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cephable.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: developers.cephable.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  5 23:59:59 2027 GMT
  host: services.cephable.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cephable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cephable, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cephable
provider_slug: cephable
slug: cephable-domain-security
source_filename: cephable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developers.cephable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: false\n- host: services.cephable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: cephable.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cephable/security/cephable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Productivity
- On-Device
- Automation
---
