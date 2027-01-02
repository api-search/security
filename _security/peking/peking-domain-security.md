---
api_specs:
- filename: peking-collections-api-openapi.yml
  format: yaml
  label: Peking University Collections API
  slug: peking-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peking/openapi/peking-collections-api-openapi.yml
- filename: peking-communities-api-openapi.yml
  format: yaml
  label: Peking University Communities API
  slug: peking-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peking/openapi/peking-communities-api-openapi.yml
- filename: peking-harvesting-api-openapi.yml
  format: yaml
  label: Peking University Harvesting API
  slug: peking-harvesting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peking/openapi/peking-harvesting-api-openapi.yml
- filename: peking-items-api-openapi.yml
  format: yaml
  label: Peking University Items API
  slug: peking-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peking/openapi/peking-items-api-openapi.yml
- filename: peking-status-api-openapi.yml
  format: yaml
  label: Peking University Status API
  slug: peking-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peking/openapi/peking-status-api-openapi.yml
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
  domain: pku.edu.cn
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 25 05:59:59 2027 GMT
  host: www.pku.edu.cn
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: ir.pku.edu.cn
  https: false
  https_record:
    present: false
- cert_expires: Jun 10 04:59:59 2027 GMT
  host: idp.pku.edu.cn
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Peking University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Peking University, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Peking University
provider_slug: peking
slug: peking-domain-security
source_filename: peking-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pku.edu.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 25 05:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ir.pku.edu.cn\n  https_record:\n    present: false\n  https: false\n- host: idp.pku.edu.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 10 04:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: pku.edu.cn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peking/security/peking-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- China
- Public Research University
- C9 League
- Research Repository
- Identity Federation
- Research Data
- Open Data
- Research Computing
- OAI-PMH
---
