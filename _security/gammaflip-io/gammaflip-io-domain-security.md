---
api_specs:
- filename: gammaflip-io-data-api-openapi.yml
  format: yaml
  label: GammaFlip.io Data API
  slug: gammaflip-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gammaflip-io/openapi/gammaflip-io-data-api-openapi.yml
- filename: gammaflip-io-discovery-api-openapi.yml
  format: yaml
  label: GammaFlip.io Discovery API
  slug: gammaflip-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gammaflip-io/openapi/gammaflip-io-discovery-api-openapi.yml
- filename: gammaflip-io-history-api-openapi.yml
  format: yaml
  label: GammaFlip.io History API
  slug: gammaflip-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gammaflip-io/openapi/gammaflip-io-history-api-openapi.yml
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
  domain: gammaflip.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 17 07:26:40 2027 GMT
  host: gammaflip.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 20:06:20 2027 GMT
  host: docs.gammaflip.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 14:56:39 2027 GMT
  host: api.gammaflip.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GammaFlip.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GammaFlip.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GammaFlip.io
provider_slug: gammaflip-io
slug: gammaflip-io-domain-security
source_filename: gammaflip-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gammaflip.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 07:26:40 2027 GMT\n  hsts: false\n- host: docs.gammaflip.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 20:06:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.gammaflip.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 14:56:39 2027 GMT\n  hsts: false\ndomains:\n- domain: gammaflip.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gammaflip-io/security/gammaflip-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- Cryptocurrency
- Market Data
- Trading
---
