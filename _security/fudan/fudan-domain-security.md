---
api_specs:
- filename: fudan-authorization-api-openapi.yml
  format: yaml
  label: Fudan University Authorization API
  slug: fudan-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudan/openapi/fudan-authorization-api-openapi.yml
- filename: fudan-discovery-api-openapi.yml
  format: yaml
  label: Fudan University Discovery API
  slug: fudan-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudan/openapi/fudan-discovery-api-openapi.yml
- filename: fudan-identity-api-openapi.yml
  format: yaml
  label: Fudan University Identity API
  slug: fudan-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudan/openapi/fudan-identity-api-openapi.yml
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
  domain: fudan.edu.cn
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: www.fudan.edu.cn
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: idpfudan.fudan.edu.cn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: rdr.fudan.edu.cn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fudan University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fudan University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fudan University
provider_slug: fudan
slug: fudan-domain-security
source_filename: fudan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fudan.edu.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: null\n- host: idpfudan.fudan.edu.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: false\n- host: rdr.fudan.edu.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: fudan.edu.cn\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fudan/security/fudan-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- University
- Higher Education
- Education
- China
- Shanghai
- C9 League
- Identity Federation
- Research Data
- SSO
---
