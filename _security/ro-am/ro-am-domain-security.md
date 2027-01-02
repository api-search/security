---
api_specs:
- filename: ro-am-app-api-openapi.yml
  format: yaml
  label: Roam App API
  slug: ro-am-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-app-api-openapi.yml
- filename: ro-am-attendance-api-openapi.yml
  format: yaml
  label: Roam Attendance API
  slug: ro-am-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-attendance-api-openapi.yml
- filename: ro-am-chat-api-openapi.yml
  format: yaml
  label: Roam Chat API
  slug: ro-am-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-chat-api-openapi.yml
- filename: ro-am-folders-api-openapi.yml
  format: yaml
  label: Roam Folders API
  slug: ro-am-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-folders-api-openapi.yml
- filename: ro-am-guest-badges-api-openapi.yml
  format: yaml
  label: Roam Guest Badges API
  slug: ro-am-guest-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-guest-badges-api-openapi.yml
- filename: ro-am-guests-api-openapi.yml
  format: yaml
  label: Roam Guests API
  slug: ro-am-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-guests-api-openapi.yml
- filename: ro-am-magicasts-api-openapi.yml
  format: yaml
  label: Roam Magicasts API
  slug: ro-am-magicasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-magicasts-api-openapi.yml
- filename: ro-am-meetings-api-openapi.yml
  format: yaml
  label: Roam Meetings API
  slug: ro-am-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-meetings-api-openapi.yml
- filename: ro-am-metadata-api-openapi.yml
  format: yaml
  label: Roam Metadata API
  slug: ro-am-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-metadata-api-openapi.yml
- filename: ro-am-ticker-api-openapi.yml
  format: yaml
  label: Roam Ticker API
  slug: ro-am-ticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-ticker-api-openapi.yml
- filename: ro-am-w-n-points-api-openapi.yml
  format: yaml
  label: Roam W!N Points API
  slug: ro-am-w-n-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-w-n-points-api-openapi.yml
- filename: ro-am-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Roam Webhook.deliveries API
  slug: ro-am-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-deliveries-api-openapi.yml
- filename: ro-am-webhook-list-api-openapi.yml
  format: yaml
  label: Roam Webhook.list API
  slug: ro-am-webhook-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-list-api-openapi.yml
- filename: ro-am-webhook-subscribe-api-openapi.yml
  format: yaml
  label: Roam Webhook.subscribe API
  slug: ro-am-webhook-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-subscribe-api-openapi.yml
- filename: ro-am-webhook-unsubscribe-api-openapi.yml
  format: yaml
  label: Roam Webhook.unsubscribe API
  slug: ro-am-webhook-unsubscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-unsubscribe-api-openapi.yml
- filename: ro-am-events-api-openapi.yml
  format: yaml
  label: Roam Events API
  slug: ro-am-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-events-api-openapi.yml
- filename: ro-am-groups-api-openapi.yml
  format: yaml
  label: Roam Groups API
  slug: ro-am-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-groups-api-openapi.yml
- filename: ro-am-users-api-openapi.yml
  format: yaml
  label: Roam Users API
  slug: ro-am-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org; validationmethods=dns-01"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ro.am
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
  - stripe
hosts:
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: ro.am
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Roam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Roam, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Roam
provider_slug: ro-am
slug: ro-am-domain-security
source_filename: ro-am-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ro.am\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ro.am\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org; validationmethods=dns-01\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ro-am/security/ro-am-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Virtual Office
- Remote Work
- Video Conferencing
- Messaging
- Meetings
- Collaboration
- Artificial Intelligence
- MCP
- SCIM
- Webhook
---
