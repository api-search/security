---
api_specs:
- filename: federal-laboratory-consortium-for-technology-transfer-sections-api-openapi.yml
  format: yaml
  label: Federal Laboratory Consortium for Technology Transfer Sections API
  slug: federal-laboratory-consortium-for-technology-transfer-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-laboratory-consortium-for-technology-transfer/openapi/federal-laboratory-consortium-for-technology-transfer-sections-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: federallabs.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 11:55:26 2027 GMT
  host: www.federallabs.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  6 11:55:26 2027 GMT
  host: federallabs.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 08:38:40 2027 GMT
  host: api.federallabs.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Federal Laboratory Consortium for Technology Transfer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Federal Laboratory Consortium for Technology Transfer, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Federal Laboratory Consortium for Technology Transfer
provider_slug: federal-laboratory-consortium-for-technology-transfer
slug: federal-laboratory-consortium-for-technology-transfer-domain-security
source_filename: federal-laboratory-consortium-for-technology-transfer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.federallabs.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 11:55:26 2027 GMT\n  hsts: false\n- host: federallabs.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 11:55:26 2027 GMT\n  hsts: false\n- host: api.federallabs.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:38:40 2027 GMT\n  hsts: null\ndomains:\n- domain: federallabs.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/federal-laboratory-consortium-for-technology-transfer/security/federal-laboratory-consortium-for-technology-transfer-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Federal Government
- Technology-Transfer
- Research
- Laboratories
- Government
- Innovation
- Search
---
