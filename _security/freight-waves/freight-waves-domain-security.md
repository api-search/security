---
api_specs:
- filename: freight-waves-authentication-api-openapi.yml
  format: yaml
  label: Freight Waves Authentication API
  slug: freight-waves-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freight-waves/openapi/freight-waves-authentication-api-openapi.yml
- filename: freight-waves-data-api-openapi.yml
  format: yaml
  label: Freight Waves Data API
  slug: freight-waves-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freight-waves/openapi/freight-waves-data-api-openapi.yml
- filename: freight-waves-lookup-api-openapi.yml
  format: yaml
  label: Freight Waves Lookup API
  slug: freight-waves-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freight-waves/openapi/freight-waves-lookup-api-openapi.yml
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
  domain: freightwaves.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - facebook
  - google
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sonar.surf
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  6 00:51:59 2027 GMT
  host: freightwaves.com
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
- cert_expires: Feb  2 08:06:31 2027 GMT
  host: api.sonar.surf
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 21:29:34 2027 GMT
  host: api.freightwaves.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Freight Waves Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freight Waves, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Freight Waves
provider_slug: freight-waves
slug: freight-waves-domain-security
source_filename: freight-waves-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: freightwaves.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 00:51:59 2027 GMT\n  hsts: false\n- host: api.sonar.surf\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 08:06:31 2027 GMT\n  hsts: false\n- host: api.freightwaves.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 21:29:34 2027 GMT\n  hsts: false\ndomains:\n- domain: freightwaves.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: sonar.surf\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freight-waves/security/freight-waves-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Freight
- Logistics
- Supply Chain
- Transportation
- Trucking
- Market Data
- Analytics
- Freight Rates
- Sonar
---
