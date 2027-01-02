---
api_specs:
- filename: re-general-api-openapi.yml
  format: yaml
  label: Re General API
  slug: re-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/re/openapi/re-general-api-openapi.yml
- filename: re-points-api-openapi.yml
  format: yaml
  label: Re Points API
  slug: re-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/re/openapi/re-points-api-openapi.yml
- filename: re-supply-api-openapi.yml
  format: yaml
  label: Re Supply API
  slug: re-supply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/re/openapi/re-supply-api-openapi.yml
- filename: re-tvl-api-openapi.yml
  format: yaml
  label: Re TVL API
  slug: re-tvl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/re/openapi/re-tvl-api-openapi.yml
- filename: re-wallet-api-openapi.yml
  format: yaml
  label: Re Wallet API
  slug: re-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/re/openapi/re-wallet-api-openapi.yml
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
  domain: re.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb 26 04:45:42 2027 GMT
  host: re.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 03:58:09 2027 GMT
  host: docs.re.xyz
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
- cert_expires: Mar  2 06:27:03 2027 GMT
  host: api.re.xyz
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Re Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Re, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Re
provider_slug: re
slug: re-domain-security
source_filename: re-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: re.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:45:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.re.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 03:58:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.re.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 06:27:03 2027 GMT\n  hsts: null\ndomains:\n- domain: re.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/re/security/re-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Reinsurance
- Insurance
- DeFi
- Blockchain
- Real World Assets
- Stablecoins
- Yield
- Onchain
---
