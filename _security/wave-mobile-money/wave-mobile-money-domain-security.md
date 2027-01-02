---
api_specs:
- filename: wave-mobile-money-openapi-generated.yml
  format: yaml
  label: Wave Mobile Money API
  slug: wave-mobile-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wave-mobile-money/openapi/_ae-authored/wave-mobile-money-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@wave.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wave.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - dropbox
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar  2 05:04:15 2027 GMT
  host: www.wave.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 18:29:13 2027 GMT
  host: business.wave.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 06:27:15 2027 GMT
  host: docs.wave.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wave Mobile Money Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wave Mobile Money, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Wave Mobile Money
provider_slug: wave-mobile-money
slug: wave-mobile-money-domain-security
source_filename: wave-mobile-money-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wave.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 05:04:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: business.wave.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 18:29:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.wave.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 06:27:15 2027 GMT\n  hsts: null\ndomains:\n- domain: wave.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@wave.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wave-mobile-money/security/wave-mobile-money-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Mobile Money
- Payments
- Fintech
- Financial Inclusion
- Africa
- West Africa
- Senegal
- Cote d'Ivoire
- Uganda
- Mali
- Burkina Faso
- Wallets
- Disbursements
- Checkout
- Payouts
- Money Transfer
---
