---
api_specs:
- filename: warner-bros-discovery-assets-api-openapi.yml
  format: yaml
  label: Warner Bros. Discovery Assets API
  slug: warner-bros-discovery-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warner-bros-discovery/openapi/warner-bros-discovery-assets-api-openapi.yml
- filename: warner-bros-discovery-deliveries-api-openapi.yml
  format: yaml
  label: Warner Bros. Discovery Deliveries API
  slug: warner-bros-discovery-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warner-bros-discovery/openapi/warner-bros-discovery-deliveries-api-openapi.yml
- filename: warner-bros-discovery-metadata-api-openapi.yml
  format: yaml
  label: Warner Bros. Discovery Metadata API
  slug: warner-bros-discovery-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warner-bros-discovery/openapi/warner-bros-discovery-metadata-api-openapi.yml
- filename: warner-bros-discovery-status-api-openapi.yml
  format: yaml
  label: Warner Bros. Discovery Status API
  slug: warner-bros-discovery-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warner-bros-discovery/openapi/warner-bros-discovery-status-api-openapi.yml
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
  domain: wbd.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - globalsign
  - google
  - microsoft
  - miro
  - openai
  - postman
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: warnermedia.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - globalsign
  - google
  - postman
  - webex
hosts:
- cert_expires: Feb 12 10:16:24 2027 GMT
  host: www.wbd.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 02:14:57 2027 GMT
  host: partnerhub.warnermedia.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  7 18:39:55 2027 GMT
  host: www.max.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Warner Bros. Discovery Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Warner Bros. Discovery, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Warner Bros. Discovery
provider_slug: warner-bros-discovery
slug: warner-bros-discovery-domain-security
source_filename: warner-bros-discovery-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wbd.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 10:16:24 2027 GMT\n  hsts: null\n- host: partnerhub.warnermedia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 02:14:57 2027 GMT\n  hsts: false\n- host: www.max.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 18:39:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wbd.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: warnermedia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - postman\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/warner-bros-discovery/security/warner-bros-discovery-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Entertainment
- Media
- Streaming
- Content
- Television
- Film
---
