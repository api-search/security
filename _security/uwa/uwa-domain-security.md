---
api_specs:
- filename: uwa-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Western Australia Oai Pmh API
  slug: uwa-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uwa/openapi/uwa-oai-pmh-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: uwa.edu.au
  spf: true
hosts:
- cert_expires: Dec 20 09:46:34 2026 GMT
  host: www.uwa.edu.au
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: May  3 23:59:59 2027 GMT
  host: idp.uwa.edu.au
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Dec 20 09:46:34 2026 GMT
  host: api-portal.uwa.edu.au
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Western Australia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Western Australia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: University of Western Australia
provider_slug: uwa
slug: uwa-domain-security
source_filename: uwa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uwa.edu.au\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 20 09:46:34 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: idp.uwa.edu.au\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  3 23:59:59 2027 GMT\n  hsts: null\n- host: api-portal.uwa.edu.au\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 20 09:46:34 2026 GMT\n  hsts: null\ndomains:\n- domain: uwa.edu.au\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uwa/security/uwa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Australia
- Group of Eight
- Perth
- Research
- Research Data
- Research Repository
- Identity Federation
- OAI-PMH
- Library
---
