---
api_specs:
- filename: pi-hole-auth-api-openapi.yml
  format: yaml
  label: Pi-hole Auth API
  slug: pi-hole-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pi-hole/openapi/pi-hole-auth-api-openapi.yml
- filename: pi-hole-dns-api-openapi.yml
  format: yaml
  label: Pi-hole DNS API
  slug: pi-hole-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pi-hole/openapi/pi-hole-dns-api-openapi.yml
- filename: pi-hole-groups-api-openapi.yml
  format: yaml
  label: Pi-hole Groups API
  slug: pi-hole-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pi-hole/openapi/pi-hole-groups-api-openapi.yml
- filename: pi-hole-info-api-openapi.yml
  format: yaml
  label: Pi-hole Info API
  slug: pi-hole-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pi-hole/openapi/pi-hole-info-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:servers@pi-hole.net"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pi-hole.net
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: pi.hole
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 16 12:53:22 2027 GMT
  host: pi-hole.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 15:13:43 2027 GMT
  host: docs.pi-hole.net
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
- host: pi.hole
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pi-hole Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pi-hole, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pi-hole
provider_slug: pi-hole
slug: pi-hole-domain-security
source_filename: pi-hole-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pi-hole.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 12:53:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.pi-hole.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:13:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pi.hole\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: pi-hole.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:servers@pi-hole.net\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: pi.hole\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pi-hole/security/pi-hole-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DNS
- Ad Blocking
- Network Security
- Privacy
- Open Source
- Self-Hosted
---
