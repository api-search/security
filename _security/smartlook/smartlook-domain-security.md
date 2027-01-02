---
api_specs:
- filename: smartlook-events-api-openapi.yml
  format: yaml
  label: Smartlook Events API
  slug: smartlook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartlook/openapi/smartlook-events-api-openapi.yml
- filename: smartlook-funnels-api-openapi.yml
  format: yaml
  label: Smartlook Funnels API
  slug: smartlook-funnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartlook/openapi/smartlook-funnels-api-openapi.yml
- filename: smartlook-mappingfiles-api-openapi.yml
  format: yaml
  label: Smartlook Mapping Files API
  slug: smartlook-mappingfiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartlook/openapi/smartlook-mappingfiles-api-openapi.yml
- filename: smartlook-sessions-api-openapi.yml
  format: yaml
  label: Smartlook Sessions API
  slug: smartlook-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartlook/openapi/smartlook-sessions-api-openapi.yml
- filename: smartlook-system-api-openapi.yml
  format: yaml
  label: Smartlook System API
  slug: smartlook-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartlook/openapi/smartlook-system-api-openapi.yml
- filename: smartlook-visitors-api-openapi.yml
  format: yaml
  label: Smartlook Visitors API
  slug: smartlook-visitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartlook/openapi/smartlook-visitors-api-openapi.yml
- filename: smartlook-webhooks-api-openapi.yml
  format: yaml
  label: Smartlook Webhooks API
  slug: smartlook-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartlook/openapi/smartlook-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smartlook.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smartlook.cloud
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: www.smartlook.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 21:36:03 2027 GMT
  host: integrations.smartlook.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: api.eu.smartlook.cloud
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Smartlook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smartlook, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Smartlook
provider_slug: smartlook
slug: smartlook-domain-security
source_filename: smartlook-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smartlook.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: integrations.smartlook.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 21:36:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.eu.smartlook.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: smartlook.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"\
  digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: smartlook.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartlook/security/smartlook-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Product Analytics
- Session Recording
- Heatmaps
- Funnels
- User Behavior
- Event Tracking
- Visitor Analytics
- Digital Experience
---
