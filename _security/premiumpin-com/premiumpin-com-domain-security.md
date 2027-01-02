---
api_specs:
- filename: premiumpin-com-keys-api-openapi.yml
  format: yaml
  label: PremiumPin Keys API
  slug: premiumpin-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premiumpin-com/openapi/premiumpin-com-keys-api-openapi.yml
- filename: premiumpin-com-meta-api-openapi.yml
  format: yaml
  label: PremiumPin Meta API
  slug: premiumpin-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premiumpin-com/openapi/premiumpin-com-meta-api-openapi.yml
- filename: premiumpin-com-query-api-openapi.yml
  format: yaml
  label: PremiumPin Query API
  slug: premiumpin-com-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premiumpin-com/openapi/premiumpin-com-query-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: premiumpin.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 21:27:19 2027 GMT
  host: premiumpin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 07:12:50 2027 GMT
  host: api.premiumpin.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PremiumPin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PremiumPin, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PremiumPin
provider_slug: premiumpin-com
slug: premiumpin-com-domain-security
source_filename: premiumpin-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: premiumpin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 21:27:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.premiumpin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 07:12:50 2027 GMT\n  hsts: null\ndomains:\n- domain: premiumpin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/premiumpin-com/security/premiumpin-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Property Data
- AI Integration
- Real Estate
- Software-as-a-Service
- Government Records
---
