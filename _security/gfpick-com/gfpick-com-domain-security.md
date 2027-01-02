---
api_specs:
- filename: gfpick-com-gcc-api-openapi.yml
  format: yaml
  label: GF Pick Gcc API
  slug: gfpick-com-gcc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gfpick-com/openapi/gfpick-com-gcc-api-openapi.yml
- filename: gfpick-com-saudi-api-openapi.yml
  format: yaml
  label: GF Pick Saudi API
  slug: gfpick-com-saudi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gfpick-com/openapi/gfpick-com-saudi-api-openapi.yml
- filename: gfpick-com-x402-api-openapi.yml
  format: yaml
  label: GF Pick X402 API
  slug: gfpick-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gfpick-com/openapi/gfpick-com-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: gfpick.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vercel.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 15:59:33 2027 GMT
  host: gfpick.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 18:47:30 2027 GMT
  host: api.gfpick.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:46:09 2027 GMT
  host: gf-agent-toll.vercel.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GF Pick Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GF Pick, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: GF Pick
provider_slug: gfpick-com
slug: gfpick-com-domain-security
source_filename: gfpick-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gfpick.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 15:59:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.gfpick.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:47:30 2027 GMT\n  hsts: null\n- host: gf-agent-toll.vercel.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:46:09 2027 GMT\n  hsts: null\ndomains:\n- domain: gfpick.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vercel.app\n  dnssec: false\n  dnssec_validated: false\n\
  \  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gfpick-com/security/gfpick-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Shopping
- Global Sourcing
---
