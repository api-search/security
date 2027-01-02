---
api_specs:
- filename: opaque-asset-configs-api-openapi.yml
  format: yaml
  label: OPAQUE Asset Configs API
  slug: opaque-asset-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opaque/openapi/opaque-asset-configs-api-openapi.yml
- filename: opaque-auth-api-openapi.yml
  format: yaml
  label: OPAQUE Auth API
  slug: opaque-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opaque/openapi/opaque-auth-api-openapi.yml
- filename: opaque-datasets-api-openapi.yml
  format: yaml
  label: OPAQUE Datasets API
  slug: opaque-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opaque/openapi/opaque-datasets-api-openapi.yml
- filename: opaque-jobs-api-openapi.yml
  format: yaml
  label: OPAQUE Jobs API
  slug: opaque-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opaque/openapi/opaque-jobs-api-openapi.yml
- filename: opaque-organizations-api-openapi.yml
  format: yaml
  label: OPAQUE Organizations API
  slug: opaque-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opaque/openapi/opaque-organizations-api-openapi.yml
- filename: opaque-pinned-queries-api-openapi.yml
  format: yaml
  label: OPAQUE Pinned Queries API
  slug: opaque-pinned-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opaque/openapi/opaque-pinned-queries-api-openapi.yml
- filename: opaque-predefined-query-templates-api-openapi.yml
  format: yaml
  label: OPAQUE Predefined Query Templates API
  slug: opaque-predefined-query-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opaque/openapi/opaque-predefined-query-templates-api-openapi.yml
- filename: opaque-users-api-openapi.yml
  format: yaml
  label: OPAQUE Users API
  slug: opaque-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opaque/openapi/opaque-users-api-openapi.yml
- filename: opaque-versioning-api-openapi.yml
  format: yaml
  label: OPAQUE Versioning API
  slug: opaque-versioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opaque/openapi/opaque-versioning-api-openapi.yml
- filename: opaque-workflows-api-openapi.yml
  format: yaml
  label: OPAQUE Workflows API
  slug: opaque-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opaque/openapi/opaque-workflows-api-openapi.yml
- filename: opaque-workspaces-api-openapi.yml
  format: yaml
  label: OPAQUE Workspaces API
  slug: opaque-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opaque/openapi/opaque-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: opaque.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: api.<your-subdomain>
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 16:35:42 2027 GMT
  host: www.opaque.co
  hsts: false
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
- cert_expires: Feb 11 16:50:17 2027 GMT
  host: docs.opaque.co
  hsts: false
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
- host: api.<your-subdomain>
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OPAQUE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OPAQUE, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: OPAQUE
provider_slug: opaque
slug: opaque-domain-security
source_filename: opaque-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.opaque.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 16:35:42 2027 GMT\n  hsts: false\n- host: docs.opaque.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 16:50:17 2027 GMT\n  hsts: false\n- host: api.<your-subdomain>\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: opaque.co\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: api.<your-subdomain>\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opaque/security/opaque-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Confidential Computing
- Confidential AI
- AI Governance
- Privacy
- Trusted Execution Environment
- Attestation
- Agentic Workflows
- RAG
- Enterprise AI
- Secure Analytics
- Data Clean Room
- MCP
---
