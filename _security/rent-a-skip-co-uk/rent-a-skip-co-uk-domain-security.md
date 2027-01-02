---
api_specs:
- filename: rent-a-skip-co-uk-permits-api-openapi.yml
  format: yaml
  label: Rent A Skip Permits API
  slug: rent-a-skip-co-uk-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rent-a-skip-co-uk/openapi/rent-a-skip-co-uk-permits-api-openapi.yml
- filename: rent-a-skip-co-uk-prices-api-openapi.yml
  format: yaml
  label: Rent A Skip Prices API
  slug: rent-a-skip-co-uk-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rent-a-skip-co-uk/openapi/rent-a-skip-co-uk-prices-api-openapi.yml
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
  domain: rent-a-skip.co.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 04:25:49 2027 GMT
  host: www.rent-a-skip.co.uk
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
name: Rent A Skip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rent A Skip, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rent A Skip
provider_slug: rent-a-skip-co-uk
slug: rent-a-skip-co-uk-domain-security
source_filename: rent-a-skip-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rent-a-skip.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 04:25:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rent-a-skip.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rent-a-skip-co-uk/security/rent-a-skip-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Skip
- Waste Management
- United Kingdom
- Construction
- Rentals
---
