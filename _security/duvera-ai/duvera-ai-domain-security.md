---
api_specs:
- filename: duvera-ai-openapi-generated.yml
  format: yaml
  label: Duvera API
  slug: duvera-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duvera-ai/openapi/_ae-authored/duvera-ai-openapi-generated.yml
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
  domain: duvera.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 15:00:44 2027 GMT
  host: duvera.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 11:46:59 2027 GMT
  host: app.duvera.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Duvera Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Duvera, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Duvera
provider_slug: duvera-ai
slug: duvera-ai-domain-security
source_filename: duvera-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: duvera.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 15:00:44 2027 GMT\n  hsts: false\n- host: app.duvera.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 11:46:59 2027 GMT\n  hsts: false\ndomains:\n- domain: duvera.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/duvera-ai/security/duvera-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI Governance
- Audit
- Compliance
- Enterprise
- Personal
---
