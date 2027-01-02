---
api_specs:
- filename: university-of-melbourne-core-api-openapi.yml
  format: yaml
  label: University of Melbourne Core API
  slug: university-of-melbourne-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-melbourne/openapi/university-of-melbourne-core-api-openapi.yml
- filename: university-of-melbourne-datasets-api-openapi.yml
  format: yaml
  label: University of Melbourne Datasets API
  slug: university-of-melbourne-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-melbourne/openapi/university-of-melbourne-datasets-api-openapi.yml
- filename: university-of-melbourne-discovery-api-openapi.yml
  format: yaml
  label: University of Melbourne Discovery API
  slug: university-of-melbourne-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-melbourne/openapi/university-of-melbourne-discovery-api-openapi.yml
- filename: university-of-melbourne-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Melbourne OAI PMH API
  slug: university-of-melbourne-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-melbourne/openapi/university-of-melbourne-oai-pmh-api-openapi.yml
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
  domain: unimelb.edu.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aaf.edu.au
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb  1 21:37:56 2027 GMT
  host: www.unimelb.edu.au
  hsts: false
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
- cert_expires: Jan 17 23:36:07 2027 GMT
  host: aaf.edu.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 04:00:44 2027 GMT
  host: idp.unimelb.edu.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Melbourne Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Melbourne, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: University of Melbourne
provider_slug: university-of-melbourne
slug: university-of-melbourne-domain-security
source_filename: university-of-melbourne-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unimelb.edu.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 21:37:56 2027 GMT\n  hsts: false\n- host: aaf.edu.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:36:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: idp.unimelb.edu.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 04:00:44 2027 GMT\n  hsts: null\ndomains:\n- domain: unimelb.edu.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: aaf.edu.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-melbourne/security/university-of-melbourne-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Australia
- Group of Eight
- Research
- Research Data
- Research Repository
- Open Data
- Geospatial
- Identity Federation
- Library
---
