---
api_specs:
- filename: bayou-energy-bills-api-openapi.yml
  format: yaml
  label: Bayou Energy Bills API
  slug: bayou-energy-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bayou-energy/openapi/bayou-energy-bills-api-openapi.yml
- filename: bayou-energy-customers-api-openapi.yml
  format: yaml
  label: Bayou Energy Customers API
  slug: bayou-energy-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bayou-energy/openapi/bayou-energy-customers-api-openapi.yml
- filename: bayou-energy-intervals-api-openapi.yml
  format: yaml
  label: Bayou Energy Intervals API
  slug: bayou-energy-intervals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bayou-energy/openapi/bayou-energy-intervals-api-openapi.yml
- filename: bayou-energy-utilities-api-openapi.yml
  format: yaml
  label: Bayou Energy Utilities API
  slug: bayou-energy-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bayou-energy/openapi/bayou-energy-utilities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bayou.energy
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Mar  7 05:27:06 2027 GMT
  host: www.bayou.energy
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 22:14:27 2027 GMT
  host: docs.bayou.energy
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: bayou.energy
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bayou Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bayou Energy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bayou Energy
provider_slug: bayou-energy
slug: bayou-energy-domain-security
source_filename: bayou-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bayou.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 05:27:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.bayou.energy\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 22:14:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: bayou.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: bayou.energy\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 1\n\
  \  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bayou-energy/security/bayou-energy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Utility Data
- Energy
- Utility Bills
- Interval Data
- Metering
- Utilities
---
