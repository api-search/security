---
api_specs:
- filename: caltech-dataselect-api-openapi.yml
  format: yaml
  label: California Institute of Technology Data Select API
  slug: caltech-dataselect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caltech/openapi/caltech-dataselect-api-openapi.yml
- filename: caltech-event-api-openapi.yml
  format: yaml
  label: California Institute of Technology Event API
  slug: caltech-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caltech/openapi/caltech-event-api-openapi.yml
- filename: caltech-records-api-openapi.yml
  format: yaml
  label: California Institute of Technology Records API
  slug: caltech-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caltech/openapi/caltech-records-api-openapi.yml
- filename: caltech-station-api-openapi.yml
  format: yaml
  label: California Institute of Technology Station API
  slug: caltech-station-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caltech/openapi/caltech-station-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: caltech.edu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - microsoft
  - openai
hosts:
- cert_expires: Feb 15 05:45:00 2027 GMT
  host: www.caltech.edu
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
- cert_expires: Feb 14 03:45:54 2027 GMT
  host: data.caltech.edu
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 18 23:02:21 2027 GMT
  host: authors.library.caltech.edu
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: California Institute of Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for California Institute of Technology, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: California Institute of Technology
provider_slug: caltech
slug: caltech-domain-security
source_filename: caltech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.caltech.edu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 05:45:00 2027 GMT\n  hsts: false\n- host: data.caltech.edu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:45:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: authors.library.caltech.edu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:02:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: caltech.edu\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n\
  \  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/caltech/security/caltech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Private Research University
- Institute of Technology
- United States
- California
- Research Data
- Open Data
- Research Repository
- Identity Federation
- Astronomy
- Seismology
- Research Computing
- OAI-PMH
---
