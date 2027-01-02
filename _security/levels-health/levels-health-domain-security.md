---
api_specs:
- filename: levels-health-openapi.yml
  format: yaml
  label: Levels Data Export
  slug: levels-data-export
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levels-health/openapi/_original/levels-health-openapi.yml
- filename: levels-health-openapi.yml
  format: yaml
  label: Levels Health Data Integrations
  slug: levels-health-data-integrations
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levels-health/openapi/_original/levels-health-openapi.yml
- filename: levels-health-openapi.yml
  format: yaml
  label: Levels Partner Program
  slug: levels-partner-program
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levels-health/openapi/_original/levels-health-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: levelshealth.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: levels.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 20:38:23 2027 GMT
  host: www.levelshealth.com
  hsts: false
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
- cert_expires: Jan 25 20:26:25 2027 GMT
  host: support.levels.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Levels Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Levels, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Levels
provider_slug: levels-health
slug: levels-health-domain-security
source_filename: levels-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.levelshealth.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 20:38:23 2027 GMT\n  hsts: false\n- host: support.levels.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 20:26:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: levelshealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: levels.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/levels-health/security/levels-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Metabolic Health
- CGM
- Continuous Glucose Monitoring
- Health
- Wellness
---
