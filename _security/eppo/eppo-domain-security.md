---
api_specs:
- filename: eppo-allocations-api-openapi.yml
  format: yaml
  label: Eppo Allocations API
  slug: eppo-allocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eppo/openapi/eppo-allocations-api-openapi.yml
- filename: eppo-assignments-api-openapi.yml
  format: yaml
  label: Eppo Assignments API
  slug: eppo-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eppo/openapi/eppo-assignments-api-openapi.yml
- filename: eppo-experiments-api-openapi.yml
  format: yaml
  label: Eppo Experiments API
  slug: eppo-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eppo/openapi/eppo-experiments-api-openapi.yml
- filename: eppo-flags-api-openapi.yml
  format: yaml
  label: Eppo Flags API
  slug: eppo-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eppo/openapi/eppo-flags-api-openapi.yml
- filename: eppo-metrics-api-openapi.yml
  format: yaml
  label: Eppo Metrics API
  slug: eppo-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eppo/openapi/eppo-metrics-api-openapi.yml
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
  domain: geteppo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: eppo.cloud
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - notion
hosts:
- cert_expires: Feb 10 23:51:24 2027 GMT
  host: www.geteppo.com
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
- cert_expires: Jan 18 14:33:24 2027 GMT
  host: eppo.cloud
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Eppo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eppo, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Eppo
provider_slug: eppo
slug: eppo-domain-security
source_filename: eppo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.geteppo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:51:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: eppo.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 14:33:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: geteppo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: eppo.cloud\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n\
  \  - notion\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eppo/security/eppo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Experimentation
- Feature Flags
- A/B Testing
- Analytics
- Statistics
---
