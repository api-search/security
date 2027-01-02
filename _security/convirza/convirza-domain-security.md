---
api_specs:
- filename: convirza-ad-source-api-openapi.yml
  format: yaml
  label: Convirza Ad Source API
  slug: convirza-ad-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convirza/openapi/convirza-ad-source-api-openapi.yml
- filename: convirza-ai-voice-agents-api-openapi.yml
  format: yaml
  label: Convirza Ai Voice Agents API
  slug: convirza-ai-voice-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convirza/openapi/convirza-ai-voice-agents-api-openapi.yml
- filename: convirza-broadcast-api-openapi.yml
  format: yaml
  label: Convirza Broadcast API
  slug: convirza-broadcast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convirza/openapi/convirza-broadcast-api-openapi.yml
- filename: convirza-conversations-api-openapi.yml
  format: yaml
  label: Convirza Conversations API
  slug: convirza-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convirza/openapi/convirza-conversations-api-openapi.yml
- filename: convirza-convirza-api-api-openapi.yml
  format: yaml
  label: Convirza Convirza API
  slug: convirza-convirza-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convirza/openapi/convirza-convirza-api-api-openapi.yml
- filename: convirza-groups-api-openapi.yml
  format: yaml
  label: Convirza Groups API
  slug: convirza-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convirza/openapi/convirza-groups-api-openapi.yml
- filename: convirza-industry-api-openapi.yml
  format: yaml
  label: Convirza Industry API
  slug: convirza-industry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convirza/openapi/convirza-industry-api-openapi.yml
- filename: convirza-media-prompts-api-openapi.yml
  format: yaml
  label: Convirza Media Prompts API
  slug: convirza-media-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convirza/openapi/convirza-media-prompts-api-openapi.yml
- filename: convirza-oauth-api-openapi.yml
  format: yaml
  label: Convirza OAuth API
  slug: convirza-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convirza/openapi/convirza-oauth-api-openapi.yml
- filename: convirza-phone-numbers-api-openapi.yml
  format: yaml
  label: Convirza Phone Numbers API
  slug: convirza-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convirza/openapi/convirza-phone-numbers-api-openapi.yml
- filename: convirza-provisioned-routes-api-openapi.yml
  format: yaml
  label: Convirza Provisioned Routes API
  slug: convirza-provisioned-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convirza/openapi/convirza-provisioned-routes-api-openapi.yml
- filename: convirza-tag-api-openapi.yml
  format: yaml
  label: Convirza Tag API
  slug: convirza-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convirza/openapi/convirza-tag-api-openapi.yml
- filename: convirza-user-api-openapi.yml
  format: yaml
  label: Convirza User API
  slug: convirza-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convirza/openapi/convirza-user-api-openapi.yml
- filename: convirza-users-api-openapi.yml
  format: yaml
  label: Convirza Users API
  slug: convirza-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convirza/openapi/convirza-users-api-openapi.yml
- filename: convirza-webhooks-api-openapi.yml
  format: yaml
  label: Convirza Webhooks API
  slug: convirza-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convirza/openapi/convirza-webhooks-api-openapi.yml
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
  domain: convirza.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Feb  4 16:02:38 2027 GMT
  host: www.convirza.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 10 09:12:46 2027 GMT
  host: docs.convirza.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 10 09:12:46 2027 GMT
  host: platform-oauth.convirza.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Convirza Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Convirza, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Convirza
provider_slug: convirza
slug: convirza-domain-security
source_filename: convirza-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.convirza.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 16:02:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.convirza.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 09:12:46 2027 GMT\n  hsts: false\n- host: platform-oauth.convirza.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 09:12:46 2027 GMT\n  hsts: null\ndomains:\n- domain: convirza.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/convirza/security/convirza-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Conversation Analytics
- Call Tracking
- Artificial Intelligence
- Marketing
- Sales Enablement
---
