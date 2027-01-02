---
api_specs:
- filename: rockwell-collins-airports-api-openapi.yml
  format: yaml
  label: Rockwell Collins Airports API
  slug: rockwell-collins-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockwell-collins/openapi/rockwell-collins-airports-api-openapi.yml
- filename: rockwell-collins-alerts-api-openapi.yml
  format: yaml
  label: Rockwell Collins Alerts API
  slug: rockwell-collins-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockwell-collins/openapi/rockwell-collins-alerts-api-openapi.yml
- filename: rockwell-collins-flights-api-openapi.yml
  format: yaml
  label: Rockwell Collins Flights API
  slug: rockwell-collins-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockwell-collins/openapi/rockwell-collins-flights-api-openapi.yml
- filename: rockwell-collins-foresight-api-openapi.yml
  format: yaml
  label: Rockwell Collins Foresight API
  slug: rockwell-collins-foresight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockwell-collins/openapi/rockwell-collins-foresight-api-openapi.yml
- filename: rockwell-collins-history-api-openapi.yml
  format: yaml
  label: Rockwell Collins History API
  slug: rockwell-collins-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockwell-collins/openapi/rockwell-collins-history-api-openapi.yml
- filename: rockwell-collins-miscellaneous-api-openapi.yml
  format: yaml
  label: Rockwell Collins Miscellaneous API
  slug: rockwell-collins-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockwell-collins/openapi/rockwell-collins-miscellaneous-api-openapi.yml
- filename: rockwell-collins-operators-api-openapi.yml
  format: yaml
  label: Rockwell Collins Operators API
  slug: rockwell-collins-operators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockwell-collins/openapi/rockwell-collins-operators-api-openapi.yml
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
  domain: rockwellcollins.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "sectigo.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rtx.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: www.rockwellcollins.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 11:24:34 2027 GMT
  host: www.rtx.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 12 23:59:59 2027 GMT
  host: developer.collins.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rockwell Collins Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rockwell Collins, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rockwell Collins
provider_slug: rockwell-collins
slug: rockwell-collins-domain-security
source_filename: rockwell-collins-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rockwellcollins.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.rtx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 11:24:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.collins.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: rockwellcollins.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: rtx.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"sectigo.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rockwell-collins/security/rockwell-collins-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Avionics
- Aerospace
- Defense
- Aviation
- Flight Deck
- Fortune 500
---
