---
api_specs:
- filename: shutterstock-audio-api-openapi.yml
  format: yaml
  label: Shutterstock Audio API
  slug: shutterstock-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shutterstock/openapi/shutterstock-audio-api-openapi.yml
- filename: shutterstock-computer-vision-api-openapi.yml
  format: yaml
  label: Shutterstock Computer Vision API
  slug: shutterstock-computer-vision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shutterstock/openapi/shutterstock-computer-vision-api-openapi.yml
- filename: shutterstock-contributors-api-openapi.yml
  format: yaml
  label: Shutterstock Contributors API
  slug: shutterstock-contributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shutterstock/openapi/shutterstock-contributors-api-openapi.yml
- filename: shutterstock-editorial-images-api-openapi.yml
  format: yaml
  label: Shutterstock Editorial Images API
  slug: shutterstock-editorial-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shutterstock/openapi/shutterstock-editorial-images-api-openapi.yml
- filename: shutterstock-editorial-video-api-openapi.yml
  format: yaml
  label: Shutterstock Editorial Video API
  slug: shutterstock-editorial-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shutterstock/openapi/shutterstock-editorial-video-api-openapi.yml
- filename: shutterstock-images-api-openapi.yml
  format: yaml
  label: Shutterstock Images API
  slug: shutterstock-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shutterstock/openapi/shutterstock-images-api-openapi.yml
- filename: shutterstock-test-api-openapi.yml
  format: yaml
  label: Shutterstock Test API
  slug: shutterstock-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shutterstock/openapi/shutterstock-test-api-openapi.yml
- filename: shutterstock-users-api-openapi.yml
  format: yaml
  label: Shutterstock Users API
  slug: shutterstock-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shutterstock/openapi/shutterstock-users-api-openapi.yml
- filename: shutterstock-videos-api-openapi.yml
  format: yaml
  label: Shutterstock Videos API
  slug: shutterstock-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shutterstock/openapi/shutterstock-videos-api-openapi.yml
- filename: shutterstock-oauth-api-openapi.yml
  format: yaml
  label: Shutterstock OAUTH API
  slug: shutterstock-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shutterstock/openapi/shutterstock-oauth-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shutterstock.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: May  9 23:59:59 2027 GMT
  host: shutterstock.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: www.shutterstock.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  2 23:59:59 2027 GMT
  host: api.shutterstock.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Shutterstock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shutterstock, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Shutterstock
provider_slug: shutterstock
slug: shutterstock-domain-security
source_filename: shutterstock-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shutterstock.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: null\n- host: www.shutterstock.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: null\n- host: api.shutterstock.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: shutterstock.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shutterstock/security/shutterstock-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Image
- Media
- Photos
- Stock Images
- Video
- Audio
- Licensing
- Creative Content
---
