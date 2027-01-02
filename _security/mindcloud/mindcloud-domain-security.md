---
api_specs:
- filename: mindcloud-api-keys-api-openapi.yml
  format: yaml
  label: MindCloud API Keys API
  slug: mindcloud-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindcloud/openapi/mindcloud-api-keys-api-openapi.yml
- filename: mindcloud-child-companies-api-openapi.yml
  format: yaml
  label: MindCloud Child Companies API
  slug: mindcloud-child-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindcloud/openapi/mindcloud-child-companies-api-openapi.yml
- filename: mindcloud-companies-api-openapi.yml
  format: yaml
  label: MindCloud Companies API
  slug: mindcloud-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindcloud/openapi/mindcloud-companies-api-openapi.yml
- filename: mindcloud-connections-api-openapi.yml
  format: yaml
  label: MindCloud Connections API
  slug: mindcloud-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindcloud/openapi/mindcloud-connections-api-openapi.yml
- filename: mindcloud-embedded-api-openapi.yml
  format: yaml
  label: MindCloud Embedded API
  slug: mindcloud-embedded-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindcloud/openapi/mindcloud-embedded-api-openapi.yml
- filename: mindcloud-environments-api-openapi.yml
  format: yaml
  label: MindCloud Environments API
  slug: mindcloud-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindcloud/openapi/mindcloud-environments-api-openapi.yml
- filename: mindcloud-me-api-openapi.yml
  format: yaml
  label: MindCloud Me API
  slug: mindcloud-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindcloud/openapi/mindcloud-me-api-openapi.yml
- filename: mindcloud-members-api-openapi.yml
  format: yaml
  label: MindCloud Members API
  slug: mindcloud-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindcloud/openapi/mindcloud-members-api-openapi.yml
- filename: mindcloud-meta-api-openapi.yml
  format: yaml
  label: MindCloud Meta API
  slug: mindcloud-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindcloud/openapi/mindcloud-meta-api-openapi.yml
- filename: mindcloud-roles-api-openapi.yml
  format: yaml
  label: MindCloud Roles API
  slug: mindcloud-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindcloud/openapi/mindcloud-roles-api-openapi.yml
- filename: mindcloud-runs-api-openapi.yml
  format: yaml
  label: MindCloud Runs API
  slug: mindcloud-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindcloud/openapi/mindcloud-runs-api-openapi.yml
- filename: mindcloud-universal-api-openapi.yml
  format: yaml
  label: MindCloud Universal API
  slug: mindcloud-universal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindcloud/openapi/mindcloud-universal-api-openapi.yml
- filename: mindcloud-usage-api-openapi.yml
  format: yaml
  label: MindCloud Usage API
  slug: mindcloud-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindcloud/openapi/mindcloud-usage-api-openapi.yml
- filename: mindcloud-workflows-api-openapi.yml
  format: yaml
  label: MindCloud Workflows API
  slug: mindcloud-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindcloud/openapi/mindcloud-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: mindcloud.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
  - openai
hosts:
- cert_expires: Mar  7 11:50:25 2027 GMT
  host: mindcloud.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: connect.mindcloud.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MindCloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MindCloud, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: MindCloud
provider_slug: mindcloud
slug: mindcloud-domain-security
source_filename: mindcloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mindcloud.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 11:50:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: connect.mindcloud.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: mindcloud.co\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mindcloud/security/mindcloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Integration Platform
- Low-Code
- Enterprise Integration
- Workflows
---
