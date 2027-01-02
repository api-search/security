---
api_specs:
- filename: ibouniverse-com-brief-api-openapi.yml
  format: yaml
  label: IBO AI Brief API
  slug: ibouniverse-com-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibouniverse-com/openapi/ibouniverse-com-brief-api-openapi.yml
- filename: ibouniverse-com-checkout-api-openapi.yml
  format: yaml
  label: IBO AI Checkout API
  slug: ibouniverse-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibouniverse-com/openapi/ibouniverse-com-checkout-api-openapi.yml
- filename: ibouniverse-com-inquiry-api-openapi.yml
  format: yaml
  label: IBO AI Inquiry API
  slug: ibouniverse-com-inquiry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibouniverse-com/openapi/ibouniverse-com-inquiry-api-openapi.yml
- filename: ibouniverse-com-oauth-api-openapi.yml
  format: yaml
  label: IBO AI OAuth API
  slug: ibouniverse-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibouniverse-com/openapi/ibouniverse-com-oauth-api-openapi.yml
- filename: ibouniverse-com-offers-api-openapi.yml
  format: yaml
  label: IBO AI Offers API
  slug: ibouniverse-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibouniverse-com/openapi/ibouniverse-com-offers-api-openapi.yml
- filename: ibouniverse-com-order-api-openapi.yml
  format: yaml
  label: IBO AI Order API
  slug: ibouniverse-com-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibouniverse-com/openapi/ibouniverse-com-order-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ibouniverse.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 12:03:14 2027 GMT
  host: ibouniverse.com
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
name: IBO AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IBO AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: IBO AI
provider_slug: ibouniverse-com
slug: ibouniverse-com-domain-security
source_filename: ibouniverse-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ibouniverse.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 12:03:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ibouniverse.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ibouniverse-com/security/ibouniverse-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Artificial Intelligence
- Film
- Production
- Creative
- Marketing
---
