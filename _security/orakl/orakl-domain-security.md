---
api_specs:
- filename: orakl-commoncontent-api-openapi.yml
  format: yaml
  label: Orakl CommonContent API
  slug: orakl-commoncontent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orakl/openapi/orakl-commoncontent-api-openapi.yml
- filename: orakl-customform-api-openapi.yml
  format: yaml
  label: Orakl CustomForm API
  slug: orakl-customform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orakl/openapi/orakl-customform-api-openapi.yml
- filename: orakl-folder-api-openapi.yml
  format: yaml
  label: Orakl Folder API
  slug: orakl-folder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orakl/openapi/orakl-folder-api-openapi.yml
- filename: orakl-login-check-api-openapi.yml
  format: yaml
  label: Orakl Login Check API
  slug: orakl-login-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orakl/openapi/orakl-login-check-api-openapi.yml
- filename: orakl-nodessources-api-openapi.yml
  format: yaml
  label: Orakl NodesSources API
  slug: orakl-nodessources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orakl/openapi/orakl-nodessources-api-openapi.yml
- filename: orakl-page-api-openapi.yml
  format: yaml
  label: Orakl Page API
  slug: orakl-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orakl/openapi/orakl-page-api-openapi.yml
- filename: orakl-tag-api-openapi.yml
  format: yaml
  label: Orakl Tag API
  slug: orakl-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orakl/openapi/orakl-tag-api-openapi.yml
- filename: orakl-translation-api-openapi.yml
  format: yaml
  label: Orakl Translation API
  slug: orakl-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orakl/openapi/orakl-translation-api-openapi.yml
- filename: orakl-webresponse-api-openapi.yml
  format: yaml
  label: Orakl WebResponse API
  slug: orakl-webresponse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orakl/openapi/orakl-webresponse-api-openapi.yml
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
  domain: orakl-oncology.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 04:45:38 2027 GMT
  host: www.orakl-oncology.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Orakl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orakl, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Orakl
provider_slug: orakl
slug: orakl-domain-security
source_filename: orakl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.orakl-oncology.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 04:45:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: orakl-oncology.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orakl/security/orakl-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- TechBio
- Oncology
- Drug Development
- Artificial Intelligence
- Machine Learning
- Healthcare
- Biotechnology
- Precision Medicine
- Cancer Research
- Content Management
- JSON-LD
---
