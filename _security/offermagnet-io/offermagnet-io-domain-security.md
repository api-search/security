---
api_specs:
- filename: offermagnet-io-jobs-api-openapi.yml
  format: yaml
  label: OfferMagnet Jobs API
  slug: offermagnet-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offermagnet-io/openapi/offermagnet-io-jobs-api-openapi.yml
- filename: offermagnet-io-stats-api-openapi.yml
  format: yaml
  label: OfferMagnet Stats API
  slug: offermagnet-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offermagnet-io/openapi/offermagnet-io-stats-api-openapi.yml
- filename: offermagnet-io-visa-check-api-openapi.yml
  format: yaml
  label: OfferMagnet Visa Check API
  slug: offermagnet-io-visa-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offermagnet-io/openapi/offermagnet-io-visa-check-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: offermagnet.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 06:17:03 2027 GMT
  host: offermagnet.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OfferMagnet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OfferMagnet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OfferMagnet
provider_slug: offermagnet-io
slug: offermagnet-io-domain-security
source_filename: offermagnet-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: offermagnet.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:17:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: offermagnet.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/offermagnet-io/security/offermagnet-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Job
- Job Search
- Recruiting
- Visa Sponsorship
- MCP
- Careers
- Artificial Intelligence
---
