---
api_specs:
- filename: upwind-access-management-api-openapi.yml
  format: yaml
  label: Upwind Access Management API
  slug: upwind-access-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwind/openapi/upwind-access-management-api-openapi.yml
- filename: upwind-api-security-api-openapi.yml
  format: yaml
  label: Upwind API Security API
  slug: upwind-api-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwind/openapi/upwind-api-security-api-openapi.yml
- filename: upwind-cloud-accounts-api-openapi.yml
  format: yaml
  label: Upwind Cloud Accounts API
  slug: upwind-cloud-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwind/openapi/upwind-cloud-accounts-api-openapi.yml
- filename: upwind-configurations-api-openapi.yml
  format: yaml
  label: Upwind Configurations API
  slug: upwind-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwind/openapi/upwind-configurations-api-openapi.yml
- filename: upwind-events-api-openapi.yml
  format: yaml
  label: Upwind Events API
  slug: upwind-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwind/openapi/upwind-events-api-openapi.yml
- filename: upwind-integrations-api-openapi.yml
  format: yaml
  label: Upwind Integrations API
  slug: upwind-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwind/openapi/upwind-integrations-api-openapi.yml
- filename: upwind-inventory-api-openapi.yml
  format: yaml
  label: Upwind Inventory API
  slug: upwind-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwind/openapi/upwind-inventory-api-openapi.yml
- filename: upwind-packages-api-openapi.yml
  format: yaml
  label: Upwind Packages API
  slug: upwind-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwind/openapi/upwind-packages-api-openapi.yml
- filename: upwind-threats-api-openapi.yml
  format: yaml
  label: Upwind Threats API
  slug: upwind-threats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwind/openapi/upwind-threats-api-openapi.yml
- filename: upwind-vulnerabilities-api-openapi.yml
  format: yaml
  label: Upwind Vulnerabilities API
  slug: upwind-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwind/openapi/upwind-vulnerabilities-api-openapi.yml
- filename: upwind-workflows-api-openapi.yml
  format: yaml
  label: Upwind Workflows API
  slug: upwind-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwind/openapi/upwind-workflows-api-openapi.yml
- filename: upwind-shift-left-api-openapi.yml
  format: yaml
  label: Upwind Shift Left API
  slug: upwind-shift-left-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwind/openapi/upwind-shift-left-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: upwind.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Mar 14 13:14:27 2027 GMT
  host: upwind.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: console.upwind.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: docs.upwind.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Upwind Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Upwind, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Upwind
provider_slug: upwind
slug: upwind-domain-security
source_filename: upwind-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upwind.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 13:14:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: console.upwind.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.upwind.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: upwind.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upwind/security/upwind-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security
- Cloud Security
- CNAPP
- Vulnerability Management
- Container Security
- Kubernetes
- API Security
- Threat Detection
- Data Security
---
