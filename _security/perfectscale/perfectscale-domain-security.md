---
api_specs:
- filename: perfectscale-authentication-api-openapi.yml
  format: yaml
  label: PerfectScale Authentication API
  slug: perfectscale-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfectscale/openapi/perfectscale-authentication-api-openapi.yml
- filename: perfectscale-automation-api-openapi.yml
  format: yaml
  label: PerfectScale Automation API
  slug: perfectscale-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfectscale/openapi/perfectscale-automation-api-openapi.yml
- filename: perfectscale-clusters-api-openapi.yml
  format: yaml
  label: PerfectScale Clusters API
  slug: perfectscale-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfectscale/openapi/perfectscale-clusters-api-openapi.yml
- filename: perfectscale-workloads-api-openapi.yml
  format: yaml
  label: PerfectScale Workloads API
  slug: perfectscale-workloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfectscale/openapi/perfectscale-workloads-api-openapi.yml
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
  domain: perfectscale.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 20 09:04:28 2027 GMT
  host: www.perfectscale.io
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
- cert_expires: Feb  4 23:59:59 2027 GMT
  host: api.app.perfectscale.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PerfectScale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PerfectScale, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PerfectScale
provider_slug: perfectscale
slug: perfectscale-domain-security
source_filename: perfectscale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.perfectscale.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 09:04:28 2027 GMT\n  hsts: false\n- host: api.app.perfectscale.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: perfectscale.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/perfectscale/security/perfectscale-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- FinOps
- Kubernetes
- Cost Optimization
---
