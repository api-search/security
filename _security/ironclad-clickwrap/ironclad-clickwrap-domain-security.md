---
api_specs:
- filename: ironclad-clickwrap-activity-api-openapi.yml
  format: yaml
  label: Ironclad Clickwrap Activity API
  slug: ironclad-clickwrap-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad-clickwrap/openapi/ironclad-clickwrap-activity-api-openapi.yml
- filename: ironclad-clickwrap-contracts-api-openapi.yml
  format: yaml
  label: Ironclad Clickwrap Contracts API
  slug: ironclad-clickwrap-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad-clickwrap/openapi/ironclad-clickwrap-contracts-api-openapi.yml
- filename: ironclad-clickwrap-groups-api-openapi.yml
  format: yaml
  label: Ironclad Clickwrap Groups API
  slug: ironclad-clickwrap-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad-clickwrap/openapi/ironclad-clickwrap-groups-api-openapi.yml
- filename: ironclad-clickwrap-signers-api-openapi.yml
  format: yaml
  label: Ironclad Clickwrap Signers API
  slug: ironclad-clickwrap-signers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad-clickwrap/openapi/ironclad-clickwrap-signers-api-openapi.yml
- filename: ironclad-clickwrap-sites-api-openapi.yml
  format: yaml
  label: Ironclad Clickwrap Sites API
  slug: ironclad-clickwrap-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironclad-clickwrap/openapi/ironclad-clickwrap-sites-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:security@ironcladhq.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ironcladapp.com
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
  - dropbox
  - google
  - microsoft
  - slack
- bimi: false
  caa:
  - 0 iodef "mailto:security@ironcladhq.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pactsafe.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 19:48:14 2027 GMT
  host: clickwrap-developer.ironcladapp.com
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
- cert_expires: Jan 30 19:45:54 2027 GMT
  host: ironcladapp.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: pactsafe.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ironclad Clickwrap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ironclad Clickwrap, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ironclad Clickwrap
provider_slug: ironclad-clickwrap
slug: ironclad-clickwrap-domain-security
source_filename: ironclad-clickwrap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clickwrap-developer.ironcladapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 19:48:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ironcladapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 19:45:54 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: pactsafe.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ironcladapp.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef\
  \ \"mailto:security@ironcladhq.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - dropbox\n  - google\n  - microsoft\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: pactsafe.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@ironcladhq.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ironclad-clickwrap/security/ironclad-clickwrap-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Agreements
- Compliance
- Contracts
- Legal
---
