---
api_specs:
- filename: runonflux-com-apps-api-openapi.yml
  format: yaml
  label: Flux Apps API
  slug: runonflux-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-apps-api-openapi.yml
- filename: runonflux-com-arcaneos-api-openapi.yml
  format: yaml
  label: Flux Arcane OS API
  slug: runonflux-com-arcaneos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-arcaneos-api-openapi.yml
- filename: runonflux-com-authentication-api-openapi.yml
  format: yaml
  label: Flux Authentication API
  slug: runonflux-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-authentication-api-openapi.yml
- filename: runonflux-com-backup-restore-api-openapi.yml
  format: yaml
  label: Flux Backup/Restore API
  slug: runonflux-com-backup-restore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-backup-restore-api-openapi.yml
- filename: runonflux-com-benchmark-api-openapi.yml
  format: yaml
  label: Flux Benchmark API
  slug: runonflux-com-benchmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-benchmark-api-openapi.yml
- filename: runonflux-com-daemon-api-openapi.yml
  format: yaml
  label: Flux Daemon API
  slug: runonflux-com-daemon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-daemon-api-openapi.yml
- filename: runonflux-com-explorer-api-openapi.yml
  format: yaml
  label: Flux Explorer API
  slug: runonflux-com-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-explorer-api-openapi.yml
- filename: runonflux-com-flux-api-openapi.yml
  format: yaml
  label: Flux Flux API
  slug: runonflux-com-flux-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-flux-api-openapi.yml
- filename: runonflux-com-fluxshare-api-openapi.yml
  format: yaml
  label: Flux Fluxshare API
  slug: runonflux-com-fluxshare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-fluxshare-api-openapi.yml
- filename: runonflux-com-id-api-openapi.yml
  format: yaml
  label: Flux ID API
  slug: runonflux-com-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-id-api-openapi.yml
- filename: runonflux-com-ioutils-api-openapi.yml
  format: yaml
  label: Flux IO Utils API
  slug: runonflux-com-ioutils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-ioutils-api-openapi.yml
- filename: runonflux-com-payments-api-openapi.yml
  format: yaml
  label: Flux Payments API
  slug: runonflux-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-payments-api-openapi.yml
- filename: runonflux-com-syncthing-api-openapi.yml
  format: yaml
  label: Flux Syncthing API
  slug: runonflux-com-syncthing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-syncthing-api-openapi.yml
- filename: runonflux-com-volume-browser-api-openapi.yml
  format: yaml
  label: Flux Volume Browser API
  slug: runonflux-com-volume-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-volume-browser-api-openapi.yml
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
  domain: runonflux.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
- bimi: true
  caa:
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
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
  domain: runonflux.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb 17 11:31:00 2027 GMT
  host: runonflux.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 31 13:47:19 2027 GMT
  host: docs.runonflux.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 23:59:59 2027 GMT
  host: api.runonflux.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Flux Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flux, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Flux
provider_slug: runonflux-com
slug: runonflux-com-domain-security
source_filename: runonflux-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runonflux.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:31:00 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.runonflux.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:47:19 2027 GMT\n  hsts: false\n- host: api.runonflux.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: runonflux.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: runonflux.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runonflux-com/security/runonflux-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Decentralized
- Cloud Computing
- Web3
- Infrastructure
- Open Source
---
