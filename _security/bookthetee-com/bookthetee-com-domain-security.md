---
api_specs:
- filename: bookthetee-com-courses-api-openapi.yml
  format: yaml
  label: BookTheTee Courses API
  slug: bookthetee-com-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookthetee-com/openapi/bookthetee-com-courses-api-openapi.yml
- filename: bookthetee-com-courses-json-api-openapi.yml
  format: yaml
  label: BookTheTee Courses.json API
  slug: bookthetee-com-courses-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookthetee-com/openapi/bookthetee-com-courses-json-api-openapi.yml
- filename: bookthetee-com-regions-api-openapi.yml
  format: yaml
  label: BookTheTee Regions API
  slug: bookthetee-com-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookthetee-com/openapi/bookthetee-com-regions-api-openapi.yml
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
  domain: bookthetee.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 09:58:06 2027 GMT
  host: bookthetee.com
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
name: BookTheTee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BookTheTee, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: BookTheTee
provider_slug: bookthetee-com
slug: bookthetee-com-domain-security
source_filename: bookthetee-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bookthetee.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 09:58:06 2027 GMT\n  hsts: false\ndomains:\n- domain: bookthetee.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bookthetee-com/security/bookthetee-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Golf
- Public Data
- NYC
- Booking
---
