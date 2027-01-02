---
api_specs:
- filename: kognitrix-com-credits-api-openapi.yml
  format: yaml
  label: Kognitrix AI Credits API
  slug: kognitrix-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kognitrix-com/openapi/kognitrix-com-credits-api-openapi.yml
- filename: kognitrix-com-generate-api-openapi.yml
  format: yaml
  label: Kognitrix AI Generate API
  slug: kognitrix-com-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kognitrix-com/openapi/kognitrix-com-generate-api-openapi.yml
- filename: kognitrix-com-services-api-openapi.yml
  format: yaml
  label: Kognitrix AI Services API
  slug: kognitrix-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kognitrix-com/openapi/kognitrix-com-services-api-openapi.yml
- filename: kognitrix-com-usage-api-openapi.yml
  format: yaml
  label: Kognitrix AI Usage API
  slug: kognitrix-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kognitrix-com/openapi/kognitrix-com-usage-api-openapi.yml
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
  domain: kognitrix.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 17 00:19:38 2027 GMT
  host: kognitrix.com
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
name: Kognitrix AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kognitrix AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Kognitrix AI
provider_slug: kognitrix-com
slug: kognitrix-com-domain-security
source_filename: kognitrix-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kognitrix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 00:19:38 2027 GMT\n  hsts: false\ndomains:\n- domain: kognitrix.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kognitrix-com/security/kognitrix-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Artificial Intelligence
- Intelligence-as-a-Service
- Machine Learning
- Platform
- Software-as-a-Service
---
