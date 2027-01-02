---
api_specs:
- filename: vetaid-ai-articles-api-openapi.yml
  format: yaml
  label: VetAid Articles API
  slug: vetaid-ai-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-articles-api-openapi.yml
- filename: vetaid-ai-bva-api-openapi.yml
  format: yaml
  label: VetAid Bva API
  slug: vetaid-ai-bva-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-bva-api-openapi.yml
- filename: vetaid-ai-denials-api-openapi.yml
  format: yaml
  label: VetAid Denials API
  slug: vetaid-ai-denials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-denials-api-openapi.yml
- filename: vetaid-ai-health-api-openapi.yml
  format: yaml
  label: VetAid Health API
  slug: vetaid-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-health-api-openapi.yml
- filename: vetaid-ai-knowledge-api-openapi.yml
  format: yaml
  label: VetAid Knowledge API
  slug: vetaid-ai-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-knowledge-api-openapi.yml
- filename: vetaid-ai-knowledge-graph-api-openapi.yml
  format: yaml
  label: VetAid Knowledge Graph API
  slug: vetaid-ai-knowledge-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-knowledge-graph-api-openapi.yml
- filename: vetaid-ai-m21-api-openapi.yml
  format: yaml
  label: VetAid M21 API
  slug: vetaid-ai-m21-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-m21-api-openapi.yml
- filename: vetaid-ai-qa-api-openapi.yml
  format: yaml
  label: VetAid Qa API
  slug: vetaid-ai-qa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vetaid-ai/openapi/vetaid-ai-qa-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vetaid.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 09:46:18 2027 GMT
  host: vetaid.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VetAid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VetAid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VetAid
provider_slug: vetaid-ai
slug: vetaid-ai-domain-security
source_filename: vetaid-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vetaid.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 09:46:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vetaid.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vetaid-ai/security/vetaid-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Veterans
- VA Claims
- Artificial Intelligence
---
