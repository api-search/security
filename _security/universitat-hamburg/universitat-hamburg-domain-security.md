---
api_specs:
- filename: universitat-hamburg-communities-api-openapi.yml
  format: yaml
  label: Universität Hamburg Communities API
  slug: universitat-hamburg-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/universitat-hamburg/openapi/universitat-hamburg-communities-api-openapi.yml
- filename: universitat-hamburg-files-api-openapi.yml
  format: yaml
  label: Universität Hamburg Files API
  slug: universitat-hamburg-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/universitat-hamburg/openapi/universitat-hamburg-files-api-openapi.yml
- filename: universitat-hamburg-licenses-api-openapi.yml
  format: yaml
  label: Universität Hamburg Licenses API
  slug: universitat-hamburg-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/universitat-hamburg/openapi/universitat-hamburg-licenses-api-openapi.yml
- filename: universitat-hamburg-records-api-openapi.yml
  format: yaml
  label: Universität Hamburg Records API
  slug: universitat-hamburg-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/universitat-hamburg/openapi/universitat-hamburg-records-api-openapi.yml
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
  domain: uni-hamburg.de
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar  4 03:55:53 2027 GMT
  host: www.uni-hamburg.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 02:38:05 2027 GMT
  host: www.fdr.uni-hamburg.de
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 12:24:04 2027 GMT
  host: www.sub.uni-hamburg.de
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Universität Hamburg Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Universität Hamburg, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Universität Hamburg
provider_slug: universitat-hamburg
slug: universitat-hamburg-domain-security
source_filename: universitat-hamburg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uni-hamburg.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 03:55:53 2027 GMT\n  hsts: false\n- host: www.fdr.uni-hamburg.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 02:38:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: www.sub.uni-hamburg.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 12:24:04 2027 GMT\n  hsts: null\ndomains:\n- domain: uni-hamburg.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/universitat-hamburg/security/universitat-hamburg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Germany
- Research Data
- Research Repository
- Library
- Open Access
- Metadata
- OAI-PMH
- Identity Federation
- DataCite
---
