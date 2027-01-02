---
api_specs:
- filename: loopholetape-com-discovery-api-openapi.yml
  format: yaml
  label: loopholetape-com Discovery API
  slug: loopholetape-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopholetape-com/openapi/loopholetape-com-discovery-api-openapi.yml
- filename: loopholetape-com-free-api-openapi.yml
  format: yaml
  label: loopholetape-com Free API
  slug: loopholetape-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopholetape-com/openapi/loopholetape-com-free-api-openapi.yml
- filename: loopholetape-com-paid-api-openapi.yml
  format: yaml
  label: loopholetape-com Paid API
  slug: loopholetape-com-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopholetape-com/openapi/loopholetape-com-paid-api-openapi.yml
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
  domain: loopholetape.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 01:49:46 2027 GMT
  host: loopholetape.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 01:49:46 2027 GMT
  host: api.loopholetape.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: loopholetape-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for loopholetape-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: loopholetape-com
provider_slug: loopholetape-com
slug: loopholetape-com-domain-security
source_filename: loopholetape-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loopholetape.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 01:49:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.loopholetape.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 01:49:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: loopholetape.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loopholetape-com/security/loopholetape-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Cryptocurrency
- Solana
- Risk Management
---
