---
api_specs:
- filename: spectacularatlas-com-events-api-openapi.yml
  format: yaml
  label: Spectacular Atlas Events API
  slug: spectacularatlas-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectacularatlas-com/openapi/spectacularatlas-com-events-api-openapi.yml
- filename: spectacularatlas-com-meta-api-openapi.yml
  format: yaml
  label: Spectacular Atlas Meta API
  slug: spectacularatlas-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectacularatlas-com/openapi/spectacularatlas-com-meta-api-openapi.yml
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
  domain: spectacularatlas.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 20:09:44 2027 GMT
  host: spectacularatlas.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spectacular Atlas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spectacular Atlas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Spectacular Atlas
provider_slug: spectacularatlas-com
slug: spectacularatlas-com-domain-security
source_filename: spectacularatlas-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spectacularatlas.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:09:44 2027 GMT\n  hsts: false\ndomains:\n- domain: spectacularatlas.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spectacularatlas-com/security/spectacularatlas-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Travel
- Event
- Light Festivals
- Cultural Guides
---
