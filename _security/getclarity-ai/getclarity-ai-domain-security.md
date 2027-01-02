---
api_specs:
- filename: getclarity-ai-media-statement-api-openapi.yml
  format: yaml
  label: Clarity Media Statement API
  slug: getclarity-ai-media-statement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getclarity-ai/openapi/getclarity-ai-media-statement-api-openapi.yml
- filename: getclarity-ai-users-api-openapi.yml
  format: yaml
  label: Clarity Users API
  slug: getclarity-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getclarity-ai/openapi/getclarity-ai-users-api-openapi.yml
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
  dnssec_validated: false
  domain: getclarity.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 07:10:30 2027 GMT
  host: www.getclarity.ai
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Clarity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clarity, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Clarity
provider_slug: getclarity-ai
slug: getclarity-ai-domain-security
source_filename: getclarity-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getclarity.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:10:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getclarity.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getclarity-ai/security/getclarity-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Hiring fraud
- Identity Verification
- Deepfake Detection
- Talent acquisition security
- AI hiring security
---
