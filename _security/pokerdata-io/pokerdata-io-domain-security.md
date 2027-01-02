---
api_specs:
- filename: pokerdata-io-grading-api-openapi.yml
  format: yaml
  label: PokerData Grading API
  slug: pokerdata-io-grading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-grading-api-openapi.yml
- filename: pokerdata-io-nlhe-api-openapi.yml
  format: yaml
  label: PokerData NLHE API
  slug: pokerdata-io-nlhe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-nlhe-api-openapi.yml
- filename: pokerdata-io-nlhe-mtt-8-max-api-openapi.yml
  format: yaml
  label: PokerData NLHE MTT 8-max API
  slug: pokerdata-io-nlhe-mtt-8-max-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-nlhe-mtt-8-max-api-openapi.yml
- filename: pokerdata-io-plo-6-max-api-openapi.yml
  format: yaml
  label: PokerData PLO 6-max API
  slug: pokerdata-io-plo-6-max-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-plo-6-max-api-openapi.yml
- filename: pokerdata-io-plo-9-max-api-openapi.yml
  format: yaml
  label: PokerData PLO 9-max API
  slug: pokerdata-io-plo-9-max-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-plo-9-max-api-openapi.yml
- filename: pokerdata-io-postflop-api-openapi.yml
  format: yaml
  label: PokerData Postflop API
  slug: pokerdata-io-postflop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-postflop-api-openapi.yml
- filename: pokerdata-io-replays-api-openapi.yml
  format: yaml
  label: PokerData Replays API
  slug: pokerdata-io-replays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-replays-api-openapi.yml
- filename: pokerdata-io-requests-api-openapi.yml
  format: yaml
  label: PokerData Requests API
  slug: pokerdata-io-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-requests-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "google.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pokerdata.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pokerstudy.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 12:35:36 2027 GMT
  host: pokerdata.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 06:27:49 2027 GMT
  host: docs.pokerdata.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 23:38:15 2027 GMT
  host: www.pokerstudy.ai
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
name: PokerData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PokerData, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PokerData
provider_slug: pokerdata-io
slug: pokerdata-io-domain-security
source_filename: pokerdata-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pokerdata.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 12:35:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.pokerdata.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 06:27:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.pokerstudy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:38:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pokerdata.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"google.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: pokerstudy.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pokerdata-io/security/pokerdata-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Poker
- GTO
- solver
- NLHE
- PLO
---
