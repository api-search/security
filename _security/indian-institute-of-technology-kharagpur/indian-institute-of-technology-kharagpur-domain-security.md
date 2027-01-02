---
api_specs:
- filename: indian-institute-of-technology-kharagpur-continuing-education-api-openapi.yml
  format: yaml
  label: Indian Institute of Technology Kharagpur Continuing Education API
  slug: indian-institute-of-technology-kharagpur-continuing-education-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indian-institute-of-technology-kharagpur/openapi/indian-institute-of-technology-kharagpur-continuing-education-api-openapi.yml
- filename: indian-institute-of-technology-kharagpur-open-search-api-openapi.yml
  format: yaml
  label: Indian Institute of Technology Kharagpur Open Search API
  slug: indian-institute-of-technology-kharagpur-open-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indian-institute-of-technology-kharagpur/openapi/indian-institute-of-technology-kharagpur-open-search-api-openapi.yml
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
  domain: iitkgp.ac.in
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issuewild "starfieldtech.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: irins.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: www.iitkgp.ac.in
  https: false
  https_record:
    present: false
- cert_expires: Feb 16 21:09:50 2027 GMT
  host: iitkgp.irins.org
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 05:38:23 2027 GMT
  host: alumni.iitkgp.ac.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Indian Institute of Technology Kharagpur Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Indian Institute of Technology Kharagpur, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Indian Institute of Technology Kharagpur
provider_slug: indian-institute-of-technology-kharagpur
slug: indian-institute-of-technology-kharagpur-domain-security
source_filename: indian-institute-of-technology-kharagpur-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iitkgp.ac.in\n  https_record:\n    present: false\n  https: false\n- host: iitkgp.irins.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 21:09:50 2027 GMT\n  hsts: null\n- host: alumni.iitkgp.ac.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 05:38:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: iitkgp.ac.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: irins.org\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issuewild \"starfieldtech.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/indian-institute-of-technology-kharagpur/security/indian-institute-of-technology-kharagpur-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Institute of Technology
- India
- Research
- Research Repository
- Institutional Repository
- DSpace
- OpenSearch
- Course Catalog
- Research Computing
- Library
---
