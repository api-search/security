---
api_specs:
- filename: sleuth-deployments-api-openapi.yml
  format: yaml
  label: Sleuth Deployments API
  slug: sleuth-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleuth/openapi/sleuth-deployments-api-openapi.yml
- filename: sleuth-impact-api-openapi.yml
  format: yaml
  label: Sleuth Impact API
  slug: sleuth-impact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleuth/openapi/sleuth-impact-api-openapi.yml
- filename: sleuth-manual-changes-api-openapi.yml
  format: yaml
  label: Sleuth Manual Changes API
  slug: sleuth-manual-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleuth/openapi/sleuth-manual-changes-api-openapi.yml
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
  domain: sleuth.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 19 16:03:44 2027 GMT
  host: www.sleuth.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 26 15:45:45 2027 GMT
  host: help.sleuth.io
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
- cert_expires: Mar 29 23:59:59 2027 GMT
  host: app.sleuth.io
  hsts: true
  hsts_max_age: 3600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sleuth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sleuth, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sleuth
provider_slug: sleuth
slug: sleuth-domain-security
source_filename: sleuth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sleuth.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 16:03:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.sleuth.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 15:45:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.sleuth.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 3600\ndomains:\n- domain: sleuth.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sleuth/security/sleuth-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DORA
- DevOps
- Deployment Tracking
- Engineering Metrics
- Continuous Delivery
---
