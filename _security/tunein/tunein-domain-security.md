---
api_specs:
- filename: tunein-browse-ashx-api-openapi.yml
  format: yaml
  label: TuneIn Browse.ashx API
  slug: tunein-browse-ashx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunein/openapi/tunein-browse-ashx-api-openapi.yml
- filename: tunein-describe-ashx-api-openapi.yml
  format: yaml
  label: TuneIn Describe.ashx API
  slug: tunein-describe-ashx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunein/openapi/tunein-describe-ashx-api-openapi.yml
- filename: tunein-playing-ashx-api-openapi.yml
  format: yaml
  label: TuneIn Playing.ashx API
  slug: tunein-playing-ashx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunein/openapi/tunein-playing-ashx-api-openapi.yml
- filename: tunein-search-ashx-api-openapi.yml
  format: yaml
  label: TuneIn Search.ashx API
  slug: tunein-search-ashx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunein/openapi/tunein-search-ashx-api-openapi.yml
- filename: tunein-tune-ashx-api-openapi.yml
  format: yaml
  label: TuneIn Tune.ashx API
  slug: tunein-tune-ashx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunein/openapi/tunein-tune-ashx-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 iodef "mailto:security@tunein.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tunein.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: corehacked.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 16 04:27:44 2027 GMT
  host: tunein.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 05:21:35 2027 GMT
  host: developer.tunein.com
  hsts: null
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
- cert_expires: Feb 10 11:19:45 2027 GMT
  host: tunein-api.corehacked.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TuneIn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TuneIn, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TuneIn
provider_slug: tunein
slug: tunein-domain-security
source_filename: tunein-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tunein.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 04:27:44 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: developer.tunein.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 05:21:35 2027 GMT\n  hsts: null\n- host: tunein-api.corehacked.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 11:19:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tunein.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\
  \n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 iodef \"mailto:security@tunein.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: corehacked.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tunein/security/tunein-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Radio
- Internet Radio
- Podcasts
- Streaming Audio
- Sports Audio
- News Audio
- Music
---
