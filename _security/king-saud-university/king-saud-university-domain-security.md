---
api_specs:
- filename: king-saud-university-datasets-api-openapi.yml
  format: yaml
  label: King Saud University Datasets API
  slug: king-saud-university-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/king-saud-university/openapi/king-saud-university-datasets-api-openapi.yml
- filename: king-saud-university-identity-api-openapi.yml
  format: yaml
  label: King Saud University Identity API
  slug: king-saud-university-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/king-saud-university/openapi/king-saud-university-identity-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: ksu.edu.sa
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: edugain.org
  spf: true
hosts:
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: ksu.edu.sa
  hsts: false
  https: true
  tls_version: TLSv1.2
- cert_expires: Feb  8 10:02:33 2027 GMT
  host: technical.edugain.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 18 13:17:12 2027 GMT
  host: api.crossref.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: King Saud University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for King Saud University, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: King Saud University
provider_slug: king-saud-university
slug: king-saud-university-domain-security
source_filename: king-saud-university-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ksu.edu.sa\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: false\n- host: technical.edugain.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:02:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.crossref.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 13:17:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ksu.edu.sa\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n- domain: edugain.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/king-saud-university/security/king-saud-university-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Public Research University
- Saudi Arabia
- Middle East
- Riyadh
- Open Data
- Research Data
- Identity Federation
- SSO
- Research
- Linked Data
---
