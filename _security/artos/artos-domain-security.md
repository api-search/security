---
api_specs:
- filename: artos-document-details-api-openapi.yml
  format: yaml
  label: Artos Document Details API
  slug: artos-document-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-document-details-api-openapi.yml
- filename: artos-document-sets-api-openapi.yml
  format: yaml
  label: Artos Document Sets API
  slug: artos-document-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-document-sets-api-openapi.yml
- filename: artos-documents-api-openapi.yml
  format: yaml
  label: Artos Documents API
  slug: artos-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-documents-api-openapi.yml
- filename: artos-files-api-openapi.yml
  format: yaml
  label: Artos Files API
  slug: artos-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-files-api-openapi.yml
- filename: artos-outlines-api-openapi.yml
  format: yaml
  label: Artos Outlines API
  slug: artos-outlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-outlines-api-openapi.yml
- filename: artos-templates-api-openapi.yml
  format: yaml
  label: Artos Templates API
  slug: artos-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-templates-api-openapi.yml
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
  dnssec_validated: true
  domain: artosai.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 23 20:16:08 2027 GMT
  host: artosai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 10:03:02 2027 GMT
  host: docs.artosai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.artosai.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Artos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Artos, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Artos
provider_slug: artos
slug: artos-domain-security
source_filename: artos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: artosai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 20:16:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.artosai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 10:03:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.artosai.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: artosai.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/artos/security/artos-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Life Sciences
- Regulatory Writing
- Medical Writing
- Document Generation
- Artificial Intelligence
- Templates
---
