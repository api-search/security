---
api_specs:
- filename: pixie-clusters-api-openapi.yml
  format: yaml
  label: Pixie Clusters API
  slug: pixie-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixie/openapi/pixie-clusters-api-openapi.yml
- filename: pixie-health-api-openapi.yml
  format: yaml
  label: Pixie Health API
  slug: pixie-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixie/openapi/pixie-health-api-openapi.yml
- filename: pixie-scripts-api-openapi.yml
  format: yaml
  label: Pixie Scripts API
  slug: pixie-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixie/openapi/pixie-scripts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: px.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: withpixie.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 10 03:25:55 2027 GMT
  host: px.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 03:25:55 2027 GMT
  host: docs.px.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 19:42:01 2027 GMT
  host: work.withpixie.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pixie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pixie, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Pixie
provider_slug: pixie
slug: pixie-domain-security
source_filename: pixie-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: px.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 03:25:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.px.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 03:25:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: work.withpixie.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 19:42:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: px.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: withpixie.ai\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pixie/security/pixie-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- eBPF
- Kubernetes
- Monitoring
- Observability
---
