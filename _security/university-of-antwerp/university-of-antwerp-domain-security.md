---
api_specs:
- filename: university-of-antwerp-irua-oai-pmh-metadata-interface-api-openapi.yml
  format: yaml
  label: University of Antwerp IRUA OAI PMH Metadata Interface API
  slug: university-of-antwerp-irua-oai-pmh-metadata-interface-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-antwerp/openapi/university-of-antwerp-irua-oai-pmh-metadata-interface-api-openapi.yml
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
  domain: uantwerpen.be
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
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
  domain: ua.ac.be
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May  9 14:57:27 2027 GMT
  host: www.uantwerpen.be
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 07:07:53 2027 GMT
  host: idpx.ua.ac.be
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 07:07:53 2027 GMT
  host: idpx.uantwerpen.be
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Antwerp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Antwerp, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of Antwerp
provider_slug: university-of-antwerp
slug: university-of-antwerp-domain-security
source_filename: university-of-antwerp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uantwerpen.be\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 14:57:27 2027 GMT\n  hsts: false\n- host: idpx.ua.ac.be\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 07:07:53 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: idpx.uantwerpen.be\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 07:07:53 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\ndomains:\n- domain: uantwerpen.be\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: ua.ac.be\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-antwerp/security/university-of-antwerp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Belgium
- Europe
- Flanders
- Institutional Repository
- OAI-PMH
- Identity Federation
- Library
- Research Repository
- Research Computing
- LMS
---
