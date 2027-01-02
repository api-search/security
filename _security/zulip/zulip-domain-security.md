---
api_specs:
- filename: zulip-events-asyncapi.yml
  format: yaml
  label: Zulip REST API
  slug: rest-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/zulip/asyncapi/zulip-events-asyncapi.yml
- filename: zulip-events-asyncapi.yml
  format: yaml
  label: Zulip Events API
  slug: events-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/zulip/asyncapi/zulip-events-asyncapi.yml
- filename: zulip-authentication-api-openapi.yml
  format: yaml
  label: Zulip Authentication API
  slug: zulip-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zulip/openapi/zulip-authentication-api-openapi.yml
- filename: zulip-bots-api-openapi.yml
  format: yaml
  label: Zulip Bots API
  slug: zulip-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zulip/openapi/zulip-bots-api-openapi.yml
- filename: zulip-channels-api-openapi.yml
  format: yaml
  label: Zulip Channels API
  slug: zulip-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zulip/openapi/zulip-channels-api-openapi.yml
- filename: zulip-drafts-api-openapi.yml
  format: yaml
  label: Zulip Drafts API
  slug: zulip-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zulip/openapi/zulip-drafts-api-openapi.yml
- filename: zulip-invites-api-openapi.yml
  format: yaml
  label: Zulip Invites API
  slug: zulip-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zulip/openapi/zulip-invites-api-openapi.yml
- filename: zulip-messages-api-openapi.yml
  format: yaml
  label: Zulip Messages API
  slug: zulip-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zulip/openapi/zulip-messages-api-openapi.yml
- filename: zulip-mobile-api-openapi.yml
  format: yaml
  label: Zulip Mobile API
  slug: zulip-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zulip/openapi/zulip-mobile-api-openapi.yml
- filename: zulip-navigation-views-api-openapi.yml
  format: yaml
  label: Zulip Navigation Views API
  slug: zulip-navigation-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zulip/openapi/zulip-navigation-views-api-openapi.yml
- filename: zulip-real-time-events-api-openapi.yml
  format: yaml
  label: Zulip Real Time Events API
  slug: zulip-real-time-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zulip/openapi/zulip-real-time-events-api-openapi.yml
- filename: zulip-reminders-api-openapi.yml
  format: yaml
  label: Zulip Reminders API
  slug: zulip-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zulip/openapi/zulip-reminders-api-openapi.yml
- filename: zulip-scheduled-messages-api-openapi.yml
  format: yaml
  label: Zulip Scheduled Messages API
  slug: zulip-scheduled-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zulip/openapi/zulip-scheduled-messages-api-openapi.yml
- filename: zulip-server-and-organizations-api-openapi.yml
  format: yaml
  label: Zulip Server And Organizations API
  slug: zulip-server-and-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zulip/openapi/zulip-server-and-organizations-api-openapi.yml
- filename: zulip-users-api-openapi.yml
  format: yaml
  label: Zulip Users API
  slug: zulip-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zulip/openapi/zulip-users-api-openapi.yml
- filename: zulip-webhooks-api-openapi.yml
  format: yaml
  label: Zulip Webhooks API
  slug: zulip-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zulip/openapi/zulip-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zulip.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zulip.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: zulip.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 09:52:45 2027 GMT
  host: chat.zulip.org
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zulip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zulip, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zulip
provider_slug: zulip
slug: zulip-domain-security
source_filename: zulip-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zulip.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: chat.zulip.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 09:52:45 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: zulip.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: zulip.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue\
  \ \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zulip/security/zulip-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Collaboration
- Messaging
- Team Chat
- Webhook
---
