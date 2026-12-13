---
api_specs:
- filename: kau-studentsdata-api-openapi.yml
  format: yaml
  label: King Abdulaziz University Students Data API
  slug: kau-studentsdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kau/openapi/kau-studentsdata-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "Digicert.com"
  - 0 issue "sectigo.com"
  - 0 issue "godaddy.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: kau.edu.sa
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: researchcommons.org
  spf: false
hosts:
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: www.kau.edu.sa
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- host: iam.kau.edu.sa
  https: false
- cert_expires: Jan 21 17:41:25 2027 GMT
  host: kauj.researchcommons.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: King Abdulaziz University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for King Abdulaziz University, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: King Abdulaziz University
provider_slug: kau
slug: kau-domain-security
source_filename: kau-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kau.edu.sa\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: iam.kau.edu.sa\n  https: false\n- host: kauj.researchcommons.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 17:41:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kau.edu.sa\n  dnssec: true\n  caa:\n  - 0 issue \"Digicert.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: researchcommons.org\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kau/security/kau-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Research
- Open Data
- Research Repository
- Identity Federation
- LMS
- Saudi Arabia
- Middle East
---
