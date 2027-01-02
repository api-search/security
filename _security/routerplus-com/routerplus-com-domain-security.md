---
api_specs:
- filename: routerplus-com-openapi-generated.yml
  format: yaml
  label: RouterPlus API
  slug: routerplus-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routerplus-com/openapi/_ae-authored/routerplus-com-openapi-generated.yml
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
  domain: routerplus.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 04:57:52 2027 GMT
  host: routerplus.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 09:08:39 2027 GMT
  host: dev.routerplus.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 28 09:08:39 2027 GMT
  host: api.routerplus.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RouterPlus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RouterPlus, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: RouterPlus
provider_slug: routerplus-com
slug: routerplus-com-domain-security
source_filename: routerplus-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: routerplus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 04:57:52 2027 GMT\n  hsts: false\n- host: dev.routerplus.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 09:08:39 2027 GMT\n  hsts: null\n- host: api.routerplus.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 09:08:39 2027 GMT\n  hsts: null\ndomains:\n- domain: routerplus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n  \
  \  checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/routerplus-com/security/routerplus-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Inference
- LLM
- Routing
- Cloud
- Platform
---
