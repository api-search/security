---
api_specs:
- filename: imagefactory-co-kr-external-api-openapi.yml
  format: yaml
  label: Imagefactory External API
  slug: imagefactory-co-kr-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagefactory-co-kr/openapi/imagefactory-co-kr-external-api-openapi.yml
- filename: imagefactory-co-kr-generate-api-openapi.yml
  format: yaml
  label: Imagefactory Generate API
  slug: imagefactory-co-kr-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagefactory-co-kr/openapi/imagefactory-co-kr-generate-api-openapi.yml
- filename: imagefactory-co-kr-reports-api-openapi.yml
  format: yaml
  label: Imagefactory Reports API
  slug: imagefactory-co-kr-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagefactory-co-kr/openapi/imagefactory-co-kr-reports-api-openapi.yml
- filename: imagefactory-co-kr-resize-api-openapi.yml
  format: yaml
  label: Imagefactory Resize API
  slug: imagefactory-co-kr-resize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagefactory-co-kr/openapi/imagefactory-co-kr-resize-api-openapi.yml
- filename: imagefactory-co-kr-tasks-api-openapi.yml
  format: yaml
  label: Imagefactory Tasks API
  slug: imagefactory-co-kr-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagefactory-co-kr/openapi/imagefactory-co-kr-tasks-api-openapi.yml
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
  domain: imagefactory.co.kr
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 21:58:43 2027 GMT
  host: imagefactory.co.kr
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 22:08:09 2027 GMT
  host: www.imagefactory.co.kr
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Imagefactory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Imagefactory, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Imagefactory
provider_slug: imagefactory-co-kr
slug: imagefactory-co-kr-domain-security
source_filename: imagefactory-co-kr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: imagefactory.co.kr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 21:58:43 2027 GMT\n  hsts: false\n- host: www.imagefactory.co.kr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 22:08:09 2027 GMT\n  hsts: false\ndomains:\n- domain: imagefactory.co.kr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imagefactory-co-kr/security/imagefactory-co-kr-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
