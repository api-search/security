---
api_specs:
- filename: manchestertonight-co-uk-listings-json-api-openapi.yml
  format: yaml
  label: Manchester Tonight Listings.json API
  slug: manchestertonight-co-uk-listings-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manchestertonight-co-uk/openapi/manchestertonight-co-uk-listings-json-api-openapi.yml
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
  domain: manchestertonight.co.uk
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 02:30:36 2027 GMT
  host: manchestertonight.co.uk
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
name: Manchester Tonight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Manchester Tonight, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Manchester Tonight
provider_slug: manchestertonight-co-uk
slug: manchestertonight-co-uk-domain-security
source_filename: manchestertonight-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: manchestertonight.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:30:36 2027 GMT\n  hsts: false\ndomains:\n- domain: manchestertonight.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/manchestertonight-co-uk/security/manchestertonight-co-uk-domain-security.yml
summary_line: TLSv1.3
tags:
- Entertainment
- Event
- Manchester
- Nightlife
- Free Guide
---
