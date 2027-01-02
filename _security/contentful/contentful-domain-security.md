---
api_specs:
- filename: contentful-webhooks-asyncapi.yml
  format: yaml
  label: Contentful Webhooks
  slug: contentful-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/contentful/openapi/contentful-webhooks-asyncapi.yml
- filename: contentful-spaces-api-openapi.yml
  format: yaml
  label: Contentful Spaces API
  slug: contentful-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contentful/openapi/contentful-spaces-api-openapi.yml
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
  domain: contentful.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - globalsign
  - google
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Jan 25 08:50:37 2027 GMT
  host: www.contentful.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 12 22:05:33 2027 GMT
  host: cdn.contentful.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Contentful Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Contentful, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Contentful
provider_slug: contentful
slug: contentful-domain-security
source_filename: contentful-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.contentful.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 08:50:37 2027 GMT\n  hsts: null\n- host: cdn.contentful.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 22:05:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: contentful.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - miro\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/contentful/security/contentful-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CMS
- Content
- Content Management
- Headless CMS
---
