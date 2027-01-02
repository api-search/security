---
api_specs:
- filename: tlders-com-account-api-openapi.yml
  format: yaml
  label: TLDers Account API
  slug: tlders-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-account-api-openapi.yml
- filename: tlders-com-availability-api-openapi.yml
  format: yaml
  label: TLDers Availability API
  slug: tlders-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-availability-api-openapi.yml
- filename: tlders-com-bulk-api-openapi.yml
  format: yaml
  label: TLDers Bulk API
  slug: tlders-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-bulk-api-openapi.yml
- filename: tlders-com-domains-api-openapi.yml
  format: yaml
  label: TLDers Domains API
  slug: tlders-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-domains-api-openapi.yml
- filename: tlders-com-promos-api-openapi.yml
  format: yaml
  label: TLDers Promos API
  slug: tlders-com-promos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-promos-api-openapi.yml
- filename: tlders-com-registrars-api-openapi.yml
  format: yaml
  label: TLDers Registrars API
  slug: tlders-com-registrars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-registrars-api-openapi.yml
- filename: tlders-com-tlds-api-openapi.yml
  format: yaml
  label: TLDers TLDs API
  slug: tlders-com-tlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-tlds-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tlders.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 11:11:28 2027 GMT
  host: www.tlders.com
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
name: TLDers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TLDers, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: TLDers
provider_slug: tlders-com
slug: tlders-com-domain-security
source_filename: tlders-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tlders.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 11:11:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tlders.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tlders-com/security/tlders-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Domain
- Pricing
- Comparison
- TLD
---
