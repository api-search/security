---
api_specs:
- filename: prdictionedge-ai-certification-attempts-api-openapi.yml
  format: yaml
  label: AUX by PrdictionEdge Certification Attempts API
  slug: prdictionedge-ai-certification-attempts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prdictionedge-ai/openapi/prdictionedge-ai-certification-attempts-api-openapi.yml
- filename: prdictionedge-ai-certification-handoffs-api-openapi.yml
  format: yaml
  label: AUX by PrdictionEdge Certification Handoffs API
  slug: prdictionedge-ai-certification-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prdictionedge-ai/openapi/prdictionedge-ai-certification-handoffs-api-openapi.yml
- filename: prdictionedge-ai-certification-profiles-api-openapi.yml
  format: yaml
  label: AUX by PrdictionEdge Certification Profiles API
  slug: prdictionedge-ai-certification-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prdictionedge-ai/openapi/prdictionedge-ai-certification-profiles-api-openapi.yml
- filename: prdictionedge-ai-certification-requirements-api-openapi.yml
  format: yaml
  label: AUX by PrdictionEdge Certification Requirements API
  slug: prdictionedge-ai-certification-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prdictionedge-ai/openapi/prdictionedge-ai-certification-requirements-api-openapi.yml
- filename: prdictionedge-ai-certifications-api-openapi.yml
  format: yaml
  label: AUX by PrdictionEdge Certifications API
  slug: prdictionedge-ai-certifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prdictionedge-ai/openapi/prdictionedge-ai-certifications-api-openapi.yml
- filename: prdictionedge-ai-evidence-api-openapi.yml
  format: yaml
  label: AUX by PrdictionEdge Evidence API
  slug: prdictionedge-ai-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prdictionedge-ai/openapi/prdictionedge-ai-evidence-api-openapi.yml
- filename: prdictionedge-ai-well-known-api-openapi.yml
  format: yaml
  label: AUX by PrdictionEdge .well Known API
  slug: prdictionedge-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prdictionedge-ai/openapi/prdictionedge-ai-well-known-api-openapi.yml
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
  domain: prdictionedge.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 14:51:14 2027 GMT
  host: prdictionedge.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 15:33:25 2027 GMT
  host: aux.prdictionedge.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 11 07:00:20 2027 GMT
  host: api.aux.prdictionedge.ai
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AUX by PrdictionEdge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AUX by PrdictionEdge, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AUX by PrdictionEdge
provider_slug: prdictionedge-ai
slug: prdictionedge-ai-domain-security
source_filename: prdictionedge-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prdictionedge.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 14:51:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: aux.prdictionedge.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:33:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.aux.prdictionedge.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 07:00:20 2027 GMT\n  hsts: null\ndomains:\n- domain: prdictionedge.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prdictionedge-ai/security/prdictionedge-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Counterparty Verification
- Sanctions Screening
- Legal Entity Identifier
- KYB
- Agent Infrastructure
- Trust and Safety
- Signed Receipts
- Agentic Payments
- A2A
- Agent-Native
---
