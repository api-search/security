---
api_specs:
- filename: dott-discovery-api-openapi.yml
  format: yaml
  label: Dott Discovery API
  slug: dott-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dott/openapi/dott-discovery-api-openapi.yml
- filename: dott-stations-api-openapi.yml
  format: yaml
  label: Dott Stations API
  slug: dott-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dott/openapi/dott-stations-api-openapi.yml
- filename: dott-system-api-openapi.yml
  format: yaml
  label: Dott System API
  slug: dott-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dott/openapi/dott-system-api-openapi.yml
- filename: dott-vehicles-api-openapi.yml
  format: yaml
  label: Dott Vehicles API
  slug: dott-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dott/openapi/dott-vehicles-api-openapi.yml
- filename: dott-zones-api-openapi.yml
  format: yaml
  label: Dott Zones API
  slug: dott-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dott/openapi/dott-zones-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ridedott.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - docusign
  - google
  - miro
  - twilio
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ridedott.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 03:25:15 2027 GMT
  host: ridedott.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 03:36:29 2027 GMT
  host: ridedott.dev
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 03:36:29 2027 GMT
  host: gbfs.api.ridedott.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dott Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dott, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Dott
provider_slug: dott
slug: dott-domain-security
source_filename: dott-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ridedott.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:25:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: ridedott.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 03:36:29 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: gbfs.api.ridedott.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 03:36:29 2027 GMT\n  hsts: null\ndomains:\n- domain: ridedott.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - miro\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt:\
  \ true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ridedott.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dott/security/dott-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Transportation
- Micromobility
- Mobility
- E-Scooter
- E-Bikes
- GBFS
- Shared Mobility
- Smart City
- Sustainability
---
