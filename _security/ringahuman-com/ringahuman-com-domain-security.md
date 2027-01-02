---
api_specs:
- filename: ringahuman-com-openapi-generated.yml
  format: yaml
  label: ringahuman-com API
  slug: ringahuman-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringahuman-com/openapi/_ae-authored/ringahuman-com-openapi-generated.yml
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
  domain: ringahuman.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 03:17:11 2027 GMT
  host: ringahuman.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.ringahuman.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ringahuman-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ringahuman-com, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ringahuman-com
provider_slug: ringahuman-com
slug: ringahuman-com-domain-security
source_filename: ringahuman-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ringahuman.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 03:17:11 2027 GMT\n  hsts: false\n- host: api.ringahuman.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ringahuman.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ringahuman-com/security/ringahuman-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- Telephony
- Lead Generation
- Compliance
---
