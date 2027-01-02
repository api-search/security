---
api_specs:
- filename: storyblok-webhooks-asyncapi.yml
  format: yaml
  label: Storyblok Webhooks
  slug: storyblok-webhooks
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/storyblok/refs/heads/main/asyncapi/storyblok-webhooks-asyncapi.yml
- filename: storyblok-assets-api-openapi.yml
  format: yaml
  label: Storyblok Assets API
  slug: storyblok-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storyblok/openapi/storyblok-assets-api-openapi.yml
- filename: storyblok-collaborators-api-openapi.yml
  format: yaml
  label: Storyblok Collaborators API
  slug: storyblok-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storyblok/openapi/storyblok-collaborators-api-openapi.yml
- filename: storyblok-components-api-openapi.yml
  format: yaml
  label: Storyblok Components API
  slug: storyblok-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storyblok/openapi/storyblok-components-api-openapi.yml
- filename: storyblok-image-transformation-api-openapi.yml
  format: yaml
  label: Storyblok Image Transformation API
  slug: storyblok-image-transformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storyblok/openapi/storyblok-image-transformation-api-openapi.yml
- filename: storyblok-links-api-openapi.yml
  format: yaml
  label: Storyblok Links API
  slug: storyblok-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storyblok/openapi/storyblok-links-api-openapi.yml
- filename: storyblok-spaces-api-openapi.yml
  format: yaml
  label: Storyblok Spaces API
  slug: storyblok-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storyblok/openapi/storyblok-spaces-api-openapi.yml
- filename: storyblok-stories-api-openapi.yml
  format: yaml
  label: Storyblok Stories API
  slug: storyblok-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storyblok/openapi/storyblok-stories-api-openapi.yml
- filename: storyblok-tags-api-openapi.yml
  format: yaml
  label: Storyblok Tags API
  slug: storyblok-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storyblok/openapi/storyblok-tags-api-openapi.yml
- filename: storyblok-webhooks-api-openapi.yml
  format: yaml
  label: Storyblok Webhooks API
  slug: storyblok-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storyblok/openapi/storyblok-webhooks-api-openapi.yml
- filename: storyblok-data-sources-api-openapi.yml
  format: yaml
  label: Storyblok Data Sources API
  slug: storyblok-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storyblok/openapi/storyblok-data-sources-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: storyblok.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - miro
  - notion
  - stripe
hosts:
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: www.storyblok.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: mapi.storyblok.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: img2.storyblok.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Storyblok Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Storyblok, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Storyblok
provider_slug: storyblok
slug: storyblok-domain-security
source_filename: storyblok-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.storyblok.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mapi.storyblok.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: img2.storyblok.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: storyblok.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  - notion\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/storyblok/security/storyblok-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CMS
- Content Delivery
- Content Management
- Headless CMS
- Image Optimization
- REST API
- Visual Editor
- Webhook
---
