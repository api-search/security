---
api_specs:
- filename: usebondery-com-auth-api-openapi.yml
  format: yaml
  label: Bondery Auth API
  slug: usebondery-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-auth-api-openapi.yml
- filename: usebondery-com-chat-api-openapi.yml
  format: yaml
  label: Bondery Chat API
  slug: usebondery-com-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-chat-api-openapi.yml
- filename: usebondery-com-contacts-api-openapi.yml
  format: yaml
  label: Bondery Contacts API
  slug: usebondery-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-contacts-api-openapi.yml
- filename: usebondery-com-extension-api-openapi.yml
  format: yaml
  label: Bondery Extension API
  slug: usebondery-com-extension-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-extension-api-openapi.yml
- filename: usebondery-com-geocode-api-openapi.yml
  format: yaml
  label: Bondery Geocode API
  slug: usebondery-com-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-geocode-api-openapi.yml
- filename: usebondery-com-groups-api-openapi.yml
  format: yaml
  label: Bondery Groups API
  slug: usebondery-com-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-groups-api-openapi.yml
- filename: usebondery-com-health-api-openapi.yml
  format: yaml
  label: Bondery Health API
  slug: usebondery-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-health-api-openapi.yml
- filename: usebondery-com-import-api-openapi.yml
  format: yaml
  label: Bondery Import API
  slug: usebondery-com-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-import-api-openapi.yml
- filename: usebondery-com-interactions-api-openapi.yml
  format: yaml
  label: Bondery Interactions API
  slug: usebondery-com-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-interactions-api-openapi.yml
- filename: usebondery-com-me-api-openapi.yml
  format: yaml
  label: Bondery Me API
  slug: usebondery-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-me-api-openapi.yml
- filename: usebondery-com-mobile-api-openapi.yml
  format: yaml
  label: Bondery Mobile API
  slug: usebondery-com-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-mobile-api-openapi.yml
- filename: usebondery-com-share-api-openapi.yml
  format: yaml
  label: Bondery Share API
  slug: usebondery-com-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-share-api-openapi.yml
- filename: usebondery-com-subscriptions-api-openapi.yml
  format: yaml
  label: Bondery Subscriptions API
  slug: usebondery-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-subscriptions-api-openapi.yml
- filename: usebondery-com-sync-api-openapi.yml
  format: yaml
  label: Bondery Sync API
  slug: usebondery-com-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-sync-api-openapi.yml
- filename: usebondery-com-tags-api-openapi.yml
  format: yaml
  label: Bondery Tags API
  slug: usebondery-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-tags-api-openapi.yml
- filename: usebondery-com-webhooks-api-openapi.yml
  format: yaml
  label: Bondery Webhooks API
  slug: usebondery-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usebondery.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: usebondery.test
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 08:39:08 2027 GMT
  host: usebondery.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.usebondery.test
  https: false
  https_record:
    present: false
- cert_expires: Feb  9 08:39:24 2027 GMT
  host: api.usebondery.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bondery Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bondery, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bondery
provider_slug: usebondery-com
slug: usebondery-com-domain-security
source_filename: usebondery-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usebondery.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:39:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.usebondery.test\n  https_record:\n    present: false\n  https: false\n- host: api.usebondery.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:39:24 2027 GMT\n  hsts: null\ndomains:\n- domain: usebondery.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: usebondery.test\n  dnssec:\
  \ false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usebondery-com/security/usebondery-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Open Source
- Personal CRM
- Relationship Management
- Productivity
---
