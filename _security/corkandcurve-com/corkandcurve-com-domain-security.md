---
api_specs:
- filename: corkandcurve-com-bookable-api-openapi.yml
  format: yaml
  label: Cork & Curve Bookable API
  slug: corkandcurve-com-bookable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corkandcurve-com/openapi/corkandcurve-com-bookable-api-openapi.yml
- filename: corkandcurve-com-festivals-api-openapi.yml
  format: yaml
  label: Cork & Curve Festivals API
  slug: corkandcurve-com-festivals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corkandcurve-com/openapi/corkandcurve-com-festivals-api-openapi.yml
- filename: corkandcurve-com-meta-api-openapi.yml
  format: yaml
  label: Cork & Curve Meta API
  slug: corkandcurve-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corkandcurve-com/openapi/corkandcurve-com-meta-api-openapi.yml
- filename: corkandcurve-com-places-api-openapi.yml
  format: yaml
  label: Cork & Curve Places API
  slug: corkandcurve-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corkandcurve-com/openapi/corkandcurve-com-places-api-openapi.yml
- filename: corkandcurve-com-site-api-openapi.yml
  format: yaml
  label: Cork & Curve Site API
  slug: corkandcurve-com-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corkandcurve-com/openapi/corkandcurve-com-site-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: corkandcurve.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 17:24:24 2027 GMT
  host: corkandcurve.com
  hsts: true
  hsts_max_age: 63072000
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
name: Cork & Curve Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cork & Curve, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Cork & Curve
provider_slug: corkandcurve-com
slug: corkandcurve-com-domain-security
source_filename: corkandcurve-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: corkandcurve.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:24:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: corkandcurve.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/corkandcurve-com/security/corkandcurve-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Wine
- Travel
- Travel Guides
- Publishing
- Food and Beverage
- MCP
---
