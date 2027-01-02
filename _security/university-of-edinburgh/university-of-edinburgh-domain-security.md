---
api_specs:
- filename: university-of-edinburgh-elm-api-openapi.yml
  format: yaml
  label: ELM — Edinburgh Language Models API
  slug: elm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-edinburgh/openapi/university-of-edinburgh-elm-api-openapi.yml
- filename: university-of-edinburgh-catalogue-api-openapi.yml
  format: yaml
  label: University of Edinburgh Catalogue API
  slug: university-of-edinburgh-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-edinburgh/openapi/university-of-edinburgh-catalogue-api-openapi.yml
- filename: university-of-edinburgh-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Edinburgh OAI PMH API
  slug: university-of-edinburgh-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-edinburgh/openapi/university-of-edinburgh-oai-pmh-api-openapi.yml
- filename: university-of-edinburgh-repository-api-openapi.yml
  format: yaml
  label: University of Edinburgh Repository API
  slug: university-of-edinburgh-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-edinburgh/openapi/university-of-edinburgh-repository-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ed.ac.uk
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: edina.ac.uk
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - microsoft
  - miro
hosts:
- cert_expires: Feb 22 00:31:45 2027 GMT
  host: www.ed.ac.uk
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 05:21:11 2027 GMT
  host: information-services.ed.ac.uk
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:03:46 2027 GMT
  host: elm.edina.ac.uk
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Edinburgh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Edinburgh, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of Edinburgh
provider_slug: university-of-edinburgh
slug: university-of-edinburgh-domain-security
source_filename: university-of-edinburgh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ed.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 00:31:45 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: information-services.ed.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 05:21:11 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: elm.edina.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:03:46 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: ed.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: edina.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - microsoft\n  - miro\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-edinburgh/security/university-of-edinburgh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- United Kingdom
- Scotland
- Russell Group
- Research Repository
- Open Data
- Identity Federation
- Research Computing
- OAI-PMH
- Artificial Intelligence
---
