---
api_specs:
- filename: oximy-init-api-openapi.yml
  format: yaml
  label: Oximy Init API
  slug: oximy-init-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oximy/openapi/oximy-init-api-openapi.yml
- filename: oximy-policy-api-openapi.yml
  format: yaml
  label: Oximy Policy API
  slug: oximy-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oximy/openapi/oximy-policy-api-openapi.yml
- filename: oximy-telemetry-api-openapi.yml
  format: yaml
  label: Oximy Telemetry API
  slug: oximy-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oximy/openapi/oximy-telemetry-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: oximy.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Jan 17 06:39:54 2027 GMT
  host: oximy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 23:32:12 2027 GMT
  host: docs.oximy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: api.oximy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Oximy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oximy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Oximy
provider_slug: oximy
slug: oximy-domain-security
source_filename: oximy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oximy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 06:39:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.oximy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:32:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.oximy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: oximy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oximy/security/oximy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Governance
- LLM Observability
- AI Adoption
- Telemetry
- Policy Enforcement
- Artificial Intelligence
- Developer Tools
---
