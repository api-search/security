---
api_specs:
- filename: life-sciences-stats-api-openapi.yml
  format: yaml
  label: Life Sciences Stats API
  slug: life-sciences-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/life-sciences/openapi/life-sciences-stats-api-openapi.yml
- filename: life-sciences-studies-api-openapi.yml
  format: yaml
  label: Life Sciences Studies API
  slug: life-sciences-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/life-sciences/openapi/life-sciences-studies-api-openapi.yml
- filename: life-sciences-version-api-openapi.yml
  format: yaml
  label: Life Sciences Version API
  slug: life-sciences-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/life-sciences/openapi/life-sciences-version-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: euclinicaltrials.eu
  spf: false
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: fda.gov
  spf: true
hosts:
- cert_expires: Jan 23 23:59:59 2027 GMT
  host: euclinicaltrials.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun  4 21:21:06 2027 GMT
  host: open.fda.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 18 11:21:29 2027 GMT
  host: api.fda.gov
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Life Sciences Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Life Sciences, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Life Sciences
provider_slug: life-sciences
slug: life-sciences-domain-security
source_filename: life-sciences-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: euclinicaltrials.eu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: open.fda.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 21:21:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fda.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 11:21:29 2027 GMT\n  hsts: null\ndomains:\n- domain: euclinicaltrials.eu\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: fda.gov\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/life-sciences/security/life-sciences-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Life Sciences
- Biotechnology
- Pharma
- Healthcare
- Clinical Trials
- Drug Information
- Genomics
- Bioinformatics
- Electronic Health Records
- FHIR
- Lab Informatics
---
