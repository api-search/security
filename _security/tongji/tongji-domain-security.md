---
api_specs:
- filename: tongji-ai-services-api-openapi.yml
  format: yaml
  label: Tongji University AI Services API
  slug: tongji-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-ai-services-api-openapi.yml
- filename: tongji-assets-and-procurement-api-openapi.yml
  format: yaml
  label: Tongji University Assets and Procurement API
  slug: tongji-assets-and-procurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-assets-and-procurement-api-openapi.yml
- filename: tongji-education-data-verification-api-openapi.yml
  format: yaml
  label: Tongji University Education Data Verification API
  slug: tongji-education-data-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-education-data-verification-api-openapi.yml
- filename: tongji-library-api-openapi.yml
  format: yaml
  label: Tongji University Library API
  slug: tongji-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-library-api-openapi.yml
- filename: tongji-reference-metadata-api-openapi.yml
  format: yaml
  label: Tongji University Reference Metadata API
  slug: tongji-reference-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-reference-metadata-api-openapi.yml
- filename: tongji-research-api-openapi.yml
  format: yaml
  label: Tongji University Research API
  slug: tongji-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-research-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  domain: tongji.edu.cn
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: carsi.edu.cn
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 25 01:59:59 2027 GMT
  host: www.tongji.edu.cn
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 25 01:59:59 2027 GMT
  host: en.tongji.edu.cn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 23 01:59:59 2027 GMT
  host: www.carsi.edu.cn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tongji University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tongji University, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tongji University
provider_slug: tongji
slug: tongji-domain-security
source_filename: tongji-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tongji.edu.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 01:59:59 2027 GMT\n  hsts: null\n- host: en.tongji.edu.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 01:59:59 2027 GMT\n  hsts: false\n- host: www.carsi.edu.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 23 01:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: tongji.edu.cn\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n- domain: carsi.edu.cn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n\
  \  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tongji/security/tongji-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- University
- Higher Education
- Education
- China
- Shanghai
- Double First-Class
- Open Platform
- Campus Data
- Identity Federation
- Research Data
- Library
- Course Catalog
- Reference Data
---
