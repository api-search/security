---
api_specs:
- filename: zhejiang-catalog-api-openapi.yml
  format: yaml
  label: Zhejiang University Catalog API
  slug: zhejiang-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zhejiang/openapi/zhejiang-catalog-api-openapi.yml
- filename: zhejiang-repositories-api-openapi.yml
  format: yaml
  label: Zhejiang University Repositories API
  slug: zhejiang-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zhejiang/openapi/zhejiang-repositories-api-openapi.yml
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
  domain: zju.edu.cn
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
hosts:
- cert_expires: Mar 27 06:59:59 2027 GMT
  host: www.zju.edu.cn
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 27 06:59:59 2027 GMT
  host: idp.zju.edu.cn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 27 06:59:59 2027 GMT
  host: zjuam.zju.edu.cn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zhejiang University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zhejiang University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Zhejiang University
provider_slug: zhejiang
slug: zhejiang-domain-security
source_filename: zhejiang-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zju.edu.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 06:59:59 2027 GMT\n  hsts: null\n- host: idp.zju.edu.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 27 06:59:59 2027 GMT\n  hsts: false\n- host: zjuam.zju.edu.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 27 06:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: zju.edu.cn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zhejiang/security/zhejiang-domain-security.yml
summary_line: TLSv1.3
tags:
- University
- Higher Education
- Education
- Research
- China
- C9 League
- Double First-Class
- Identity Federation
- SSO
- Open Source Mirror
- Library
---
