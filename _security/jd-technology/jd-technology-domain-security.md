---
api_specs:
- filename: jd-technology-openapi-generated.yml
  format: yaml
  label: JD Technology API
  slug: jd-technology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jd-technology/openapi/_ae-authored/jd-technology-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jdt.com.cn
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - globalsign
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jdcloud.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - globalsign
hosts:
- cert_expires: Jun  7 06:52:03 2027 GMT
  host: www.jdt.com.cn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 27 02:54:36 2027 GMT
  host: docs.jdcloud.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 27 02:54:36 2027 GMT
  host: vm.jdcloud-api.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: JD Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JD Technology, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: JD Technology
provider_slug: jd-technology
slug: jd-technology-domain-security
source_filename: jd-technology-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jdt.com.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 06:52:03 2027 GMT\n  hsts: false\n- host: docs.jdcloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 02:54:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: vm.jdcloud-api.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 02:54:36 2027 GMT\n  hsts: null\ndomains:\n- domain: jdt.com.cn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - globalsign\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: jdcloud.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf:\
  \ false\n  txt_verifications:\n  - globalsign\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jd-technology/security/jd-technology-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Technology
- Cloud
- Cloud Computing
- Infrastructure
- Fintech
- Artificial Intelligence
- Developer Platform
- OpenAPI
- China
---
