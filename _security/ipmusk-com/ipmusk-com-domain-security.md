---
api_specs:
- filename: ipmusk-com-locations-api-openapi.yml
  format: yaml
  label: IPMusk Locations API
  slug: ipmusk-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-locations-api-openapi.yml
- filename: ipmusk-com-me-api-openapi.yml
  format: yaml
  label: IPMusk Me API
  slug: ipmusk-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-me-api-openapi.yml
- filename: ipmusk-com-openapi-json-api-openapi.yml
  format: yaml
  label: IPMusk Openapi.json API
  slug: ipmusk-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-openapi-json-api-openapi.yml
- filename: ipmusk-com-orders-api-openapi.yml
  format: yaml
  label: IPMusk Orders API
  slug: ipmusk-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-orders-api-openapi.yml
- filename: ipmusk-com-plans-api-openapi.yml
  format: yaml
  label: IPMusk Plans API
  slug: ipmusk-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-plans-api-openapi.yml
- filename: ipmusk-com-products-api-openapi.yml
  format: yaml
  label: IPMusk Products API
  slug: ipmusk-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-products-api-openapi.yml
- filename: ipmusk-com-quotes-api-openapi.yml
  format: yaml
  label: IPMusk Quotes API
  slug: ipmusk-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-quotes-api-openapi.yml
- filename: ipmusk-com-residential-api-openapi.yml
  format: yaml
  label: IPMusk Residential API
  slug: ipmusk-com-residential-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-residential-api-openapi.yml
- filename: ipmusk-com-static-proxies-api-openapi.yml
  format: yaml
  label: IPMusk Static Proxies API
  slug: ipmusk-com-static-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-static-proxies-api-openapi.yml
- filename: ipmusk-com-tickets-api-openapi.yml
  format: yaml
  label: IPMusk Tickets API
  slug: ipmusk-com-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipmusk-com/openapi/ipmusk-com-tickets-api-openapi.yml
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
  dnssec_validated: true
  domain: ipmusk.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 09:04:30 2027 GMT
  host: ipmusk.com
  hsts: true
  hsts_max_age: 31536000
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
name: IPMusk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IPMusk, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: IPMusk
provider_slug: ipmusk-com
slug: ipmusk-com-domain-security
source_filename: ipmusk-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ipmusk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 09:04:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ipmusk.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ipmusk-com/security/ipmusk-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Proxy
- Web Scraping
- Data Collection
- Developer Tools
---
