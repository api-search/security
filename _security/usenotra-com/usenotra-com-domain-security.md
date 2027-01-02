---
api_specs:
- filename: usenotra-com-agent-api-openapi.yml
  format: yaml
  label: Notra Agent API
  slug: usenotra-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-agent-api-openapi.yml
- filename: usenotra-com-autopilot-api-openapi.yml
  format: yaml
  label: Notra Autopilot API
  slug: usenotra-com-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-autopilot-api-openapi.yml
- filename: usenotra-com-autopilot-outreach-api-openapi.yml
  format: yaml
  label: Notra Autopilot outreach API
  slug: usenotra-com-autopilot-outreach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-autopilot-outreach-api-openapi.yml
- filename: usenotra-com-chats-api-openapi.yml
  format: yaml
  label: Notra Chats API
  slug: usenotra-com-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-chats-api-openapi.yml
- filename: usenotra-com-content-api-openapi.yml
  format: yaml
  label: Notra Content API
  slug: usenotra-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-content-api-openapi.yml
- filename: usenotra-com-discovery-api-openapi.yml
  format: yaml
  label: Notra Discovery API
  slug: usenotra-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-discovery-api-openapi.yml
- filename: usenotra-com-event-triggers-api-openapi.yml
  format: yaml
  label: Notra Event Triggers API
  slug: usenotra-com-event-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-event-triggers-api-openapi.yml
- filename: usenotra-com-feedback-api-openapi.yml
  format: yaml
  label: Notra Feedback API
  slug: usenotra-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-feedback-api-openapi.yml
- filename: usenotra-com-geo-api-openapi.yml
  format: yaml
  label: Notra GEO API
  slug: usenotra-com-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-geo-api-openapi.yml
- filename: usenotra-com-schedules-api-openapi.yml
  format: yaml
  label: Notra Schedules API
  slug: usenotra-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-schedules-api-openapi.yml
- filename: usenotra-com-sites-api-openapi.yml
  format: yaml
  label: Notra Sites API
  slug: usenotra-com-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-sites-api-openapi.yml
- filename: usenotra-com-skills-api-openapi.yml
  format: yaml
  label: Notra Skills API
  slug: usenotra-com-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-skills-api-openapi.yml
- filename: usenotra-com-webhooks-api-openapi.yml
  format: yaml
  label: Notra Webhooks API
  slug: usenotra-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-webhooks-api-openapi.yml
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
  domain: usenotra.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 19:10:11 2027 GMT
  host: usenotra.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 03:37:59 2027 GMT
  host: www.usenotra.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 02:01:43 2027 GMT
  host: api.usenotra.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Notra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Notra, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Notra
provider_slug: usenotra-com
slug: usenotra-com-domain-security
source_filename: usenotra-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usenotra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 19:10:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.usenotra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 03:37:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.usenotra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 02:01:43 2027 GMT\n  hsts: false\ndomains:\n- domain: usenotra.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usenotra-com/security/usenotra-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Visibility
- Marketing
- Analytics
- Software-as-a-Service
---
