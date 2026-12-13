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
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: usebondery.com
  spf: true
hosts:
- cert_expires: Feb  9 08:39:08 2027 GMT
  host: usebondery.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bondery Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bondery, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bondery
provider_slug: usebondery-com
slug: usebondery-com-domain-security
source_filename: usebondery-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usebondery.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:39:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: usebondery.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usebondery-com/security/usebondery-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Open Source
- Personal CRM
- Relationship Management
- Productivity
---
