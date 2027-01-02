---
api_specs:
- filename: lancaster-oai2-api-openapi.yml
  format: yaml
  label: Lancaster EPrints OAI-PMH 2.0 Interface
  slug: lancaster-oai2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lancaster/openapi/lancaster-oai2-api-openapi.yml
- filename: lancaster-idp-api-openapi.yml
  format: yaml
  label: Lancaster University Idp API
  slug: lancaster-idp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lancaster/openapi/lancaster-idp-api-openapi.yml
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
  domain: lancaster.ac.uk
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: lancs.ac.uk
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 16 03:35:30 2027 GMT
  host: www.lancaster.ac.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: eprints.lancs.ac.uk
  https: false
  https_record:
    present: false
- cert_expires: Feb 21 22:30:23 2027 GMT
  host: research.lancaster-university.uk
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lancaster University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lancaster University, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Lancaster University
provider_slug: lancaster
slug: lancaster-domain-security
source_filename: lancaster-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lancaster.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 03:35:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: eprints.lancs.ac.uk\n  https_record:\n    present: false\n  https: false\n- host: research.lancaster-university.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 22:30:23 2027 GMT\n  hsts: null\ndomains:\n- domain: lancaster.ac.uk\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: lancs.ac.uk\n  dnssec: true\n\
  \  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lancaster/security/lancaster-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- United Kingdom
- N8 Research Partnership
- Research Data
- Institutional Repository
- Identity Federation
- Library
- Open Source
---
