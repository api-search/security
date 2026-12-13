---
api_specs:
- filename: govseer-com-labels-api-openapi.yml
  format: yaml
  label: Govseer Labels API
  slug: govseer-com-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-labels-api-openapi.yml
- filename: govseer-com-marketplaces-api-openapi.yml
  format: yaml
  label: Govseer Marketplaces API
  slug: govseer-com-marketplaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-marketplaces-api-openapi.yml
- filename: govseer-com-shipping-api-openapi.yml
  format: yaml
  label: Govseer Shipping API
  slug: govseer-com-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-shipping-api-openapi.yml
- filename: govseer-com-sds-api-openapi.yml
  format: yaml
  label: Govseer Safety Data Sheets API
  slug: govseer-com-sds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-sds-api-openapi.yml
- filename: govseer-com-cpsc-certificates-api-openapi.yml
  format: yaml
  label: Govseer CPSC Certificates API
  slug: govseer-com-cpsc-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-cpsc-certificates-api-openapi.yml
- filename: govseer-com-upcoming-rules-api-openapi.yml
  format: yaml
  label: Govseer Upcoming Rules API
  slug: govseer-com-upcoming-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-upcoming-rules-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: govseer.com
  spf: true
- caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: run.app
  spf: true
hosts:
- cert_expires: Feb  8 19:07:39 2027 GMT
  host: govseer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 26 08:26:33 2027 GMT
  host: govseer-api-823928849037.europe-west1.run.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Govseer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Govseer, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Govseer
provider_slug: govseer-com
slug: govseer-com-domain-security
source_filename: govseer-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: govseer.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:07:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: govseer-api-823928849037.europe-west1.run.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 08:26:33 2027 GMT\n  hsts: false\ndomains:\n- domain: govseer.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n- domain: run.app\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/govseer-com/security/govseer-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Compliance
- Packaging
- Hazard Labels
- Safety Data Sheets
- Shipping
- Product Safety
---
