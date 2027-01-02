---
api_specs:
- filename: superpower-health-openapi.yml
  format: yaml
  label: Superpower Biomarker Testing
  slug: superpower-health-biomarker-testing
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superpower-health/openapi/_original/superpower-health-openapi.yml
- filename: superpower-health-openapi.yml
  format: yaml
  label: Superpower Results & Health Scores
  slug: superpower-health-results-scores
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superpower-health/openapi/_original/superpower-health-openapi.yml
- filename: superpower-health-openapi.yml
  format: yaml
  label: Superpower AI Health Chat
  slug: superpower-health-ai-chat
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superpower-health/openapi/_original/superpower-health-openapi.yml
- filename: superpower-health-openapi.yml
  format: yaml
  label: Superpower Action Plans
  slug: superpower-health-action-plans
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superpower-health/openapi/_original/superpower-health-openapi.yml
- filename: superpower-health-openapi.yml
  format: yaml
  label: Superpower Wearable & Records Sync
  slug: superpower-health-wearable-sync
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superpower-health/openapi/_original/superpower-health-openapi.yml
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
  domain: superpower.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: superpower.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Superpower Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Superpower, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Superpower
provider_slug: superpower-health
slug: superpower-health-domain-security
source_filename: superpower-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: superpower.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: superpower.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superpower-health/security/superpower-health-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Health
- Longevity
- Lab Testing
- Biomarkers
- Preventive Health
- Consumer Health
---
