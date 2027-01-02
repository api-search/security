---
api_specs:
- filename: tachyus-production-data-api-openapi.yml
  format: yaml
  label: Tachyus Production Data API
  slug: tachyus-production-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tachyus/openapi/tachyus-production-data-api-openapi.yml
- filename: tachyus-projects-api-openapi.yml
  format: yaml
  label: Tachyus Projects API
  slug: tachyus-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tachyus/openapi/tachyus-projects-api-openapi.yml
- filename: tachyus-wells-api-openapi.yml
  format: yaml
  label: Tachyus Wells API
  slug: tachyus-wells-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tachyus/openapi/tachyus-wells-api-openapi.yml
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
  domain: tachyus.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - twilio
hosts:
- cert_expires: Feb 26 19:42:37 2027 GMT
  host: tachyus.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: docs.tachyus.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: your-organization.tachyus.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tachyus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tachyus, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tachyus
provider_slug: tachyus
slug: tachyus-domain-security
source_filename: tachyus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tachyus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 19:42:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: docs.tachyus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: your-organization.tachyus.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: tachyus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tachyus/security/tachyus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Energy
- Oil and Gas
- Reservoir Management
- Production Optimization
- Emissions Management
- Machine Learning
- Analytics
---
