---
api_specs:
- filename: forsaleorlease-com-openapi-generated.yml
  format: yaml
  label: ForSaleOrLease.com API
  slug: forsaleorlease-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forsaleorlease-com/openapi/_ae-authored/forsaleorlease-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: forsaleorlease.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 02:40:21 2027 GMT
  host: forsaleorlease.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ForSaleOrLease.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ForSaleOrLease.com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ForSaleOrLease.com
provider_slug: forsaleorlease-com
slug: forsaleorlease-com-domain-security
source_filename: forsaleorlease-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: forsaleorlease.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 02:40:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: forsaleorlease.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forsaleorlease-com/security/forsaleorlease-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Commercial Real Estate
- Marketplace
- Listings
- Property Sale
- Property Lease
- Brokerage
- Buyers
- Tenants
---
