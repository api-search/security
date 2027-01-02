---
api_specs:
- filename: smol-machines-apps-api-openapi.yml
  format: yaml
  label: Smol Machines Apps API
  slug: smol-machines-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-apps-api-openapi.yml
- filename: smol-machines-billing-api-openapi.yml
  format: yaml
  label: Smol Machines Billing API
  slug: smol-machines-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-billing-api-openapi.yml
- filename: smol-machines-containers-api-openapi.yml
  format: yaml
  label: Smol Machines Containers API
  slug: smol-machines-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-containers-api-openapi.yml
- filename: smol-machines-execution-api-openapi.yml
  format: yaml
  label: Smol Machines Execution API
  slug: smol-machines-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-execution-api-openapi.yml
- filename: smol-machines-health-api-openapi.yml
  format: yaml
  label: Smol Machines Health API
  slug: smol-machines-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-health-api-openapi.yml
- filename: smol-machines-images-api-openapi.yml
  format: yaml
  label: Smol Machines Images API
  slug: smol-machines-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-images-api-openapi.yml
- filename: smol-machines-logs-api-openapi.yml
  format: yaml
  label: Smol Machines Logs API
  slug: smol-machines-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-logs-api-openapi.yml
- filename: smol-machines-machines-api-openapi.yml
  format: yaml
  label: Smol Machines API
  slug: smol-machines-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-machines-api-openapi.yml
- filename: smol-machines-microvms-api-openapi.yml
  format: yaml
  label: Smol Machines MicroVMs API
  slug: smol-machines-microvms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-microvms-api-openapi.yml
- filename: smol-machines-nodes-api-openapi.yml
  format: yaml
  label: Smol Machines Nodes API
  slug: smol-machines-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-nodes-api-openapi.yml
- filename: smol-machines-operations-api-openapi.yml
  format: yaml
  label: Smol Machines Operations API
  slug: smol-machines-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-operations-api-openapi.yml
- filename: smol-machines-plans-api-openapi.yml
  format: yaml
  label: Smol Machines Plans API
  slug: smol-machines-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-plans-api-openapi.yml
- filename: smol-machines-pools-api-openapi.yml
  format: yaml
  label: Smol Machines Pools API
  slug: smol-machines-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-pools-api-openapi.yml
- filename: smol-machines-sandboxes-api-openapi.yml
  format: yaml
  label: Smol Machines Sandboxes API
  slug: smol-machines-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-sandboxes-api-openapi.yml
- filename: smol-machines-tenants-api-openapi.yml
  format: yaml
  label: Smol Machines Tenants API
  slug: smol-machines-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-tenants-api-openapi.yml
- filename: smol-machines-tokens-api-openapi.yml
  format: yaml
  label: Smol Machines Tokens API
  slug: smol-machines-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-tokens-api-openapi.yml
- filename: smol-machines-usage-api-openapi.yml
  format: yaml
  label: Smol Machines Usage API
  slug: smol-machines-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-usage-api-openapi.yml
- filename: smol-machines-volumes-api-openapi.yml
  format: yaml
  label: Smol Machines Volumes API
  slug: smol-machines-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-volumes-api-openapi.yml
- filename: smol-machines-api-keys-api-openapi.yml
  format: yaml
  label: Smol Machines API Keys API
  slug: smol-machines-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smol-machines/openapi/smol-machines-api-keys-api-openapi.yml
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
  domain: smolmachines.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 16:31:25 2027 GMT
  host: www.smolmachines.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  7 16:31:25 2027 GMT
  host: smolmachines.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  7 23:57:38 2027 GMT
  host: api.smolmachines.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Smol Machines Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smol Machines, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Smol Machines
provider_slug: smol-machines
slug: smol-machines-domain-security
source_filename: smol-machines-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smolmachines.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 16:31:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: smolmachines.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 16:31:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.smolmachines.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:57:38 2027 GMT\n  hsts: null\ndomains:\n- domain: smolmachines.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smol-machines/security/smol-machines-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- MicroVM
- Sandbox
- Virtualization
- Developer Tools
- Infrastructure
- AI Agents
- Code Execution
- Containers
- Cloud
---
