---
api_specs:
- filename: extralingo-com-bookings-api-openapi.yml
  format: yaml
  label: Extralingo Bookings API
  slug: extralingo-com-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extralingo-com/openapi/extralingo-com-bookings-api-openapi.yml
- filename: extralingo-com-destinations-api-openapi.yml
  format: yaml
  label: Extralingo Destinations API
  slug: extralingo-com-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extralingo-com/openapi/extralingo-com-destinations-api-openapi.yml
- filename: extralingo-com-meta-api-openapi.yml
  format: yaml
  label: Extralingo Meta API
  slug: extralingo-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extralingo-com/openapi/extralingo-com-meta-api-openapi.yml
- filename: extralingo-com-schools-api-openapi.yml
  format: yaml
  label: Extralingo Schools API
  slug: extralingo-com-schools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extralingo-com/openapi/extralingo-com-schools-api-openapi.yml
- filename: extralingo-com-trips-api-openapi.yml
  format: yaml
  label: Extralingo Trips API
  slug: extralingo-com-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extralingo-com/openapi/extralingo-com-trips-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: extralingo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 15 02:39:11 2027 GMT
  host: www.extralingo.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Extralingo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Extralingo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Extralingo
provider_slug: extralingo-com
slug: extralingo-com-domain-security
source_filename: extralingo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.extralingo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 02:39:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: extralingo.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/extralingo-com/security/extralingo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Language Learning
- Travel
- Comparison
- Reviews
---
