---
api_specs:
- filename: hkust-buildings-api-openapi.yml
  format: yaml
  label: Hong Kong University of Science and Technology Buildings API
  slug: hkust-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hkust/openapi/hkust-buildings-api-openapi.yml
- filename: hkust-floors-api-openapi.yml
  format: yaml
  label: Hong Kong University of Science and Technology Floors API
  slug: hkust-floors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hkust/openapi/hkust-floors-api-openapi.yml
- filename: hkust-nodes-api-openapi.yml
  format: yaml
  label: Hong Kong University of Science and Technology Nodes API
  slug: hkust-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hkust/openapi/hkust-nodes-api-openapi.yml
- filename: hkust-tags-api-openapi.yml
  format: yaml
  label: Hong Kong University of Science and Technology Tags API
  slug: hkust-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hkust/openapi/hkust-tags-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: ust.hk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: azure-api.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 07:03:13 2027 GMT
  host: www.ust.hk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 17:02:07 2027 GMT
  host: hkust.developer.azure-api.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 17:02:07 2027 GMT
  host: hkust.azure-api.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hong Kong University of Science and Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hong Kong University of Science and Technology, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Hong Kong University of Science and Technology
provider_slug: hkust
slug: hkust-domain-security
source_filename: hkust-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ust.hk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 07:03:13 2027 GMT\n  hsts: false\n- host: hkust.developer.azure-api.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 17:02:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: hkust.azure-api.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 17:02:07 2027 GMT\n  hsts: null\ndomains:\n- domain: ust.hk\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: azure-api.net\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hkust/security/hkust-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Research
- Hong Kong
- China
- Research Data
- Open Data
- Identity Federation
- Course Catalog
- Library
- Smart Campus
- API Gateway
- Wayfinding
---
