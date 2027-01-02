---
api_specs:
- filename: cryptodecentral-co-za-discovery-api-openapi.yml
  format: yaml
  label: CryptoDecentral Discovery API
  slug: cryptodecentral-co-za-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptodecentral-co-za/openapi/cryptodecentral-co-za-discovery-api-openapi.yml
- filename: cryptodecentral-co-za-meta-api-openapi.yml
  format: yaml
  label: CryptoDecentral Meta API
  slug: cryptodecentral-co-za-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptodecentral-co-za/openapi/cryptodecentral-co-za-meta-api-openapi.yml
- filename: cryptodecentral-co-za-content-api-openapi.yml
  format: yaml
  label: CryptoDecentral Content API
  slug: cryptodecentral-co-za-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptodecentral-co-za/openapi/cryptodecentral-co-za-content-api-openapi.yml
- filename: cryptodecentral-co-za-directory-api-openapi.yml
  format: yaml
  label: CryptoDecentral Directory API
  slug: cryptodecentral-co-za-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptodecentral-co-za/openapi/cryptodecentral-co-za-directory-api-openapi.yml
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
  domain: cryptodecentral.co.za
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 19:31:41 2027 GMT
  host: cryptodecentral.co.za
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CryptoDecentral Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CryptoDecentral, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CryptoDecentral
provider_slug: cryptodecentral-co-za
slug: cryptodecentral-co-za-domain-security
source_filename: cryptodecentral-co-za-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cryptodecentral.co.za\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 19:31:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cryptodecentral.co.za\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cryptodecentral-co-za/security/cryptodecentral-co-za-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- Decentralization
- Privacy
- Education
- Sovereign Internet
---
