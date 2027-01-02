---
api_specs:
- filename: sulvo-com-openapi-generated.yml
  format: yaml
  label: Sulvo API
  slug: sulvo-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sulvo-com/openapi/_ae-authored/sulvo-com-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: sulvo.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: sulvo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 19 23:25:03 2027 GMT
  host: sulvo.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:25:03 2027 GMT
  host: surge.sulvo.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sulvo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sulvo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Sulvo
provider_slug: sulvo-com
slug: sulvo-com-domain-security
source_filename: sulvo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sulvo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:25:03 2027 GMT\n  hsts: false\n- host: surge.sulvo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:25:03 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: sulvo.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: sulvo.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/sulvo-com/security/sulvo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Advertising
- Revenue
- Analytics
- Publishers
---
