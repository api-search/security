---
api_specs:
- filename: iip-co-il-company-api-openapi.yml
  format: yaml
  label: Aqua Flow Company API
  slug: iip-co-il-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-company-api-openapi.yml
- filename: iip-co-il-contact-requests-api-openapi.yml
  format: yaml
  label: Aqua Flow Contact Requests API
  slug: iip-co-il-contact-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-contact-requests-api-openapi.yml
- filename: iip-co-il-search-api-openapi.yml
  format: yaml
  label: Aqua Flow Search API
  slug: iip-co-il-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-search-api-openapi.yml
- filename: iip-co-il-services-api-openapi.yml
  format: yaml
  label: Aqua Flow Services API
  slug: iip-co-il-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-services-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-30'
    index:
    - alpn:
      - h2
      - http/1.1
      target: iip.co.il
    published: true
  dnssec: true
  dnssec_validated: true
  domain: iip.co.il
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 02:08:25 2027 GMT
  host: iip.co.il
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
name: Aqua Flow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aqua Flow, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Aqua Flow
provider_slug: iip-co-il
slug: iip-co-il-domain-security
source_filename: iip-co-il-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: iip.co.il\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 02:08:25 2027 GMT\n  hsts: false\ndomains:\n- domain: iip.co.il\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-30'\n    published: true\n    index:\n    - target: iip.co.il\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/iip-co-il/security/iip-co-il-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Water
- Filtration
- UV
- Israeli
---
