---
api_specs:
- filename: foglift-io-ai-visibility-api-openapi.yml
  format: yaml
  label: Foglift AI Visibility API
  slug: foglift-io-ai-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foglift-io/openapi/foglift-io-ai-visibility-api-openapi.yml
- filename: foglift-io-prompts-api-openapi.yml
  format: yaml
  label: Foglift Prompts API
  slug: foglift-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foglift-io/openapi/foglift-io-prompts-api-openapi.yml
- filename: foglift-io-sensor-api-openapi.yml
  format: yaml
  label: Foglift Sensor API
  slug: foglift-io-sensor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foglift-io/openapi/foglift-io-sensor-api-openapi.yml
- filename: foglift-io-technical-audit-api-openapi.yml
  format: yaml
  label: Foglift Technical Audit API
  slug: foglift-io-technical-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foglift-io/openapi/foglift-io-technical-audit-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: foglift.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 18:58:40 2027 GMT
  host: foglift.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Foglift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Foglift, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Foglift
provider_slug: foglift-io
slug: foglift-io-domain-security
source_filename: foglift-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: foglift.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 18:58:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: foglift.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/foglift-io/security/foglift-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Search Visibility
- Generative Engine Optimization
- Answer Engine Optimization
- SEO
- Brand Monitoring
- Google Search Console
- MCP
---
