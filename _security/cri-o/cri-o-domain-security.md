---
api_specs:
- filename: cri-o-containers-api-openapi.yml
  format: yaml
  label: CRI-O Containers API
  slug: cri-o-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cri-o/openapi/cri-o-containers-api-openapi.yml
- filename: cri-o-debug-api-openapi.yml
  format: yaml
  label: CRI-O Debug API
  slug: cri-o-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cri-o/openapi/cri-o-debug-api-openapi.yml
- filename: cri-o-information-api-openapi.yml
  format: yaml
  label: CRI-O Information API
  slug: cri-o-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cri-o/openapi/cri-o-information-api-openapi.yml
- filename: cri-o-lifecycle-api-openapi.yml
  format: yaml
  label: CRI-O Lifecycle API
  slug: cri-o-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cri-o/openapi/cri-o-lifecycle-api-openapi.yml
- filename: cri-o-metrics-api-openapi.yml
  format: yaml
  label: CRI-O Metrics API
  slug: cri-o-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cri-o/openapi/cri-o-metrics-api-openapi.yml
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
  domain: cri-o.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kubernetes.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 00:24:21 2027 GMT
  host: cri-o.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 13:33:50 2027 GMT
  host: kubernetes.io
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
name: CRI-O Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CRI-O, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: CRI-O
provider_slug: cri-o
slug: cri-o-domain-security
source_filename: cri-o-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cri-o.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 00:24:21 2027 GMT\n  hsts: false\n- host: kubernetes.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 13:33:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cri-o.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: kubernetes.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cri-o/security/cri-o-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Apache 2.0
- CNCF
- Cloud-Native
- conmon
- Container Runtime
- Containers
- CRI
- Go
- Graduated
- Kubernetes
- OCI
- Open Source
- Prometheus
- runc
---
