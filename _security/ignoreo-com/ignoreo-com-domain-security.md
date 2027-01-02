---
api_specs:
- filename: ignoreo-com-backgammon-api-openapi.yml
  format: yaml
  label: IGNOREO Backgammon API
  slug: ignoreo-com-backgammon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-backgammon-api-openapi.yml
- filename: ignoreo-com-chess-api-openapi.yml
  format: yaml
  label: IGNOREO Chess API
  slug: ignoreo-com-chess-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-chess-api-openapi.yml
- filename: ignoreo-com-email-check-api-openapi.yml
  format: yaml
  label: IGNOREO Email Check API
  slug: ignoreo-com-email-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-email-check-api-openapi.yml
- filename: ignoreo-com-free-api-openapi.yml
  format: yaml
  label: IGNOREO Free API
  slug: ignoreo-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-free-api-openapi.yml
- filename: ignoreo-com-id-check-api-openapi.yml
  format: yaml
  label: IGNOREO Id Check API
  slug: ignoreo-com-id-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-id-check-api-openapi.yml
- filename: ignoreo-com-lockbox-api-openapi.yml
  format: yaml
  label: IGNOREO Lockbox API
  slug: ignoreo-com-lockbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-lockbox-api-openapi.yml
- filename: ignoreo-com-page-proof-api-openapi.yml
  format: yaml
  label: IGNOREO Page Proof API
  slug: ignoreo-com-page-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-page-proof-api-openapi.yml
- filename: ignoreo-com-privacy-guard-api-openapi.yml
  format: yaml
  label: IGNOREO Privacy Guard API
  slug: ignoreo-com-privacy-guard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-privacy-guard-api-openapi.yml
- filename: ignoreo-com-site-check-api-openapi.yml
  format: yaml
  label: IGNOREO Site Check API
  slug: ignoreo-com-site-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-site-check-api-openapi.yml
- filename: ignoreo-com-vin-check-api-openapi.yml
  format: yaml
  label: IGNOREO Vin Check API
  slug: ignoreo-com-vin-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignoreo-com/openapi/ignoreo-com-vin-check-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ignoreo.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
hosts:
- cert_expires: Mar 10 06:15:52 2027 GMT
  host: ignoreo.com
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IGNOREO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IGNOREO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: IGNOREO
provider_slug: ignoreo-com
slug: ignoreo-com-domain-security
source_filename: ignoreo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ignoreo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 06:15:52 2027 GMT\n  hsts: false\ndomains:\n- domain: ignoreo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ignoreo-com/security/ignoreo-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Tools
- Pay-per-use
- Privacy
- Security
---
