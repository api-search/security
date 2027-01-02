---
api_specs:
- filename: sunrise-atelier-ip-api-openapi.yml
  format: yaml
  label: Sunrise Atelier Ip API
  slug: sunrise-atelier-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunrise-atelier/openapi/sunrise-atelier-ip-api-openapi.yml
- filename: sunrise-atelier-timezone-api-openapi.yml
  format: yaml
  label: Sunrise Atelier Timezone API
  slug: sunrise-atelier-timezone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunrise-atelier/openapi/sunrise-atelier-timezone-api-openapi.yml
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
  domain: sunrise.am
  mta_sts: false
  mx: 3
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
  dnssec: false
  dnssec_validated: false
  domain: time.now
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 17 07:08:33 2027 GMT
  host: sunrise.am
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 18:39:32 2027 GMT
  host: time.now
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sunrise Atelier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sunrise Atelier, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Sunrise Atelier
provider_slug: sunrise-atelier
slug: sunrise-atelier-domain-security
source_filename: sunrise-atelier-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sunrise.am\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 07:08:33 2027 GMT\n  hsts: false\n- host: time.now\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 18:39:32 2027 GMT\n  hsts: false\ndomains:\n- domain: sunrise.am\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: time.now\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n\
  \  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sunrise-atelier/security/sunrise-atelier-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Time
- Timezone
- Astronomy
- Geolocation
- Sunrise
- Sunset
- Developer API
---
