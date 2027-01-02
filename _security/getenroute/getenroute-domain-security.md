---
api_specs:
- filename: getenroute-core-openapi-generated.yml
  format: yaml
  label: Saaras core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getenroute/openapi/_ae-authored/getenroute-core-openapi-generated.yml
- filename: getenroute-prologue-openapi-generated.yml
  format: yaml
  label: Saaras prologue API
  slug: prologue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getenroute/openapi/_ae-authored/getenroute-prologue-openapi-generated.yml
- filename: getenroute-technical-reference-openapi-generated.yml
  format: yaml
  label: Saaras Techincal Reference API
  slug: technical-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getenroute/openapi/_ae-authored/getenroute-technical-reference-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: saaras.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: getenroute.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 26 07:17:00 2027 GMT
  host: www.saaras.io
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
- host: docs.getenroute.io
  https: false
  https_record:
    present: false
- host: api.getenroute.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Saaras Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Saaras, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Saaras
provider_slug: getenroute
slug: getenroute-domain-security
source_filename: getenroute-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.saaras.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 07:17:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.getenroute.io\n  https_record:\n    present: false\n  https: false\n- host: api.getenroute.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: saaras.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: getenroute.io\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n \
  \ tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getenroute/security/getenroute-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- API Gateway
- Kubernetes
- Service Mesh
- Cloud-Native
---
