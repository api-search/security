---
api_specs:
- filename: uk-power-networks-catalog-api-openapi.yml
  format: yaml
  label: UK Power Networks Catalog API
  slug: uk-power-networks-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uk-power-networks/openapi/uk-power-networks-catalog-api-openapi.yml
- filename: uk-power-networks-dataset-api-openapi.yml
  format: yaml
  label: UK Power Networks Dataset API
  slug: uk-power-networks-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uk-power-networks/openapi/uk-power-networks-dataset-api-openapi.yml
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
  domain: ukpowernetworks.co.uk
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - miro
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opendatasoft.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Jun 17 23:59:59 2027 GMT
  host: www.ukpowernetworks.co.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 07:55:39 2027 GMT
  host: ukpowernetworks.opendatasoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: UK Power Networks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UK Power Networks, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: UK Power Networks
provider_slug: uk-power-networks
slug: uk-power-networks-domain-security
source_filename: uk-power-networks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ukpowernetworks.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 23:59:59 2027 GMT\n  hsts: null\n- host: ukpowernetworks.opendatasoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 07:55:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ukpowernetworks.co.uk\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - miro\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: opendatasoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uk-power-networks/security/uk-power-networks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Energy
- United Kingdom
- Utilities
- Electricity
- Grid
- Distribution Network
- Open Data
- Smart Metering
- DER
- EV Charging
- Carbon
- Energy Markets
---
