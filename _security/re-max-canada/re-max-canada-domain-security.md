---
api_specs:
- filename: re-max-canada-blog-wp-json-index.json
  format: json
  label: RE/MAX Canada Website (WordPress REST)
  slug: blog-remax-ca-website-wordpress-rest
  spec_type: OpenAPI
  url: https://artifacts.apis.io/re-max-canada/openapi/re-max-canada-blog-wp-json-index.json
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
  domain: remax.ca
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - dropbox
  - google
  - microsoft
hosts:
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: www.remax.ca
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  6 20:00:32 2027 GMT
  host: franchise.remax.ca
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 21:58:12 2027 GMT
  host: join.remax.ca
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RE/MAX Canada Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RE/MAX Canada, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RE/MAX Canada
provider_slug: re-max-canada
slug: re-max-canada-domain-security
source_filename: re-max-canada-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.remax.ca\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: null\n- host: franchise.remax.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 20:00:32 2027 GMT\n  hsts: false\n- host: join.remax.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 21:58:12 2027 GMT\n  hsts: false\ndomains:\n- domain: remax.ca\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - dropbox\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/re-max-canada/security/re-max-canada-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Real Estate
- Canada
- Brokerage
- Property Listings
- MLS
- RESO
- IDX
- PropTech
- Land Registry
- Valuation
- Rentals
- Franchising
---
