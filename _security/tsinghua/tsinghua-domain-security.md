---
api_specs:
- filename: tsinghua-mirror-status-api-openapi.yml
  format: yaml
  label: Tsinghua University TUNA Open Source Mirror
  slug: tsinghua-mirror-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsinghua/openapi/tsinghua-mirror-status-api-openapi.yml
- filename: tsinghua-identity-federation-api-openapi.yml
  format: yaml
  label: Tsinghua University Identity Provider — SAML 2.0 Federation Metadata
  slug: identity-federation
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsinghua/openapi/tsinghua-identity-federation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tsinghua.edu.cn
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - microsoft
hosts:
- cert_expires: Jan 12 15:03:16 2027 GMT
  host: www.tsinghua.edu.cn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  8 09:35:45 2027 GMT
  host: mirrors.tuna.tsinghua.edu.cn
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 12 15:03:16 2027 GMT
  host: idp.tsinghua.edu.cn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tsinghua University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tsinghua University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tsinghua University
provider_slug: tsinghua
slug: tsinghua-domain-security
source_filename: tsinghua-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tsinghua.edu.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 15:03:16 2027 GMT\n  hsts: false\n- host: mirrors.tuna.tsinghua.edu.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 09:35:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: idp.tsinghua.edu.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 15:03:16 2027 GMT\n  hsts: false\ndomains:\n- domain: tsinghua.edu.cn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tsinghua/security/tsinghua-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- China
- Beijing
- C9 League
- Research
- Open Source
- Mirror
- Identity Federation
- Shibboleth
- SAML
- Research Data
- DOI
- Library
---
