---
api_specs:
- filename: modulos-ai-booking-api-openapi.yml
  format: yaml
  label: Modulos Booking API
  slug: modulos-ai-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modulos-ai/openapi/modulos-ai-booking-api-openapi.yml
- filename: modulos-ai-evaluation-api-openapi.yml
  format: yaml
  label: Modulos Evaluation API
  slug: modulos-ai-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modulos-ai/openapi/modulos-ai-evaluation-api-openapi.yml
- filename: modulos-ai-leads-api-openapi.yml
  format: yaml
  label: Modulos Leads API
  slug: modulos-ai-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modulos-ai/openapi/modulos-ai-leads-api-openapi.yml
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
  domain: modulos.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 19 10:12:15 2027 GMT
  host: modulos.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 05:10:08 2027 GMT
  host: www.modulos.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Modulos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Modulos, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Modulos
provider_slug: modulos-ai
slug: modulos-ai-domain-security
source_filename: modulos-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: modulos.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 10:12:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.modulos.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 05:10:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: modulos.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/modulos-ai/security/modulos-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Governance
- Enterprise
- ISO 42001
- Risk Management
---
