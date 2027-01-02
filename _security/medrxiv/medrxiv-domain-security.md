---
api_specs:
- filename: medrxiv-details-api-openapi.yml
  format: yaml
  label: medRxiv Details API
  slug: medrxiv-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medrxiv/openapi/medrxiv-details-api-openapi.yml
- filename: medrxiv-publications-api-openapi.yml
  format: yaml
  label: medRxiv Publications API
  slug: medrxiv-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medrxiv/openapi/medrxiv-publications-api-openapi.yml
- filename: medrxiv-usage-api-openapi.yml
  format: yaml
  label: medRxiv Usage API
  slug: medrxiv-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medrxiv/openapi/medrxiv-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: medrxiv.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: biorxiv.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Mar 16 05:32:36 2027 GMT
  host: www.medrxiv.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 21:55:59 2027 GMT
  host: api.medrxiv.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 12:21:15 2027 GMT
  host: api.biorxiv.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: medRxiv Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for medRxiv, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: medRxiv
provider_slug: medrxiv
slug: medrxiv-domain-security
source_filename: medrxiv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.medrxiv.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 05:32:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.medrxiv.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 21:55:59 2027 GMT\n  hsts: false\n- host: api.biorxiv.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 12:21:15 2027 GMT\n  hsts: false\ndomains:\n- domain: medrxiv.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: biorxiv.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/medrxiv/security/medrxiv-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Health Sciences
- Preprints
- Research
- Open Access
- Medical Research
- Clinical Research
- Scientific Publications
- Research Repository
---
