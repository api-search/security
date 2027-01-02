---
api_specs:
- filename: nextbid-us-account-api-openapi.yml
  format: yaml
  label: NextBid Account API
  slug: nextbid-us-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextbid-us/openapi/nextbid-us-account-api-openapi.yml
- filename: nextbid-us-health-api-openapi.yml
  format: yaml
  label: NextBid Health API
  slug: nextbid-us-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextbid-us/openapi/nextbid-us-health-api-openapi.yml
- filename: nextbid-us-opportunities-api-openapi.yml
  format: yaml
  label: NextBid Opportunities API
  slug: nextbid-us-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextbid-us/openapi/nextbid-us-opportunities-api-openapi.yml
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
  domain: nextbid.us
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 13 13:45:26 2027 GMT
  host: nextbid.us
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 03:00:30 2027 GMT
  host: api.nextbid.us
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NextBid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NextBid, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: NextBid
provider_slug: nextbid-us
slug: nextbid-us-domain-security
source_filename: nextbid-us-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nextbid.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 13:45:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nextbid.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 03:00:30 2027 GMT\n  hsts: null\ndomains:\n- domain: nextbid.us\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nextbid-us/security/nextbid-us-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Government Bids
- Small Business
- Procurement
- Artificial Intelligence
- Set‑asides
---
