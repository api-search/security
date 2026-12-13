---
api_specs:
- filename: send0-dev-api-keys-api-openapi.yml
  format: yaml
  label: send0 API keys API
  slug: send0-dev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-api-keys-api-openapi.yml
- filename: send0-dev-drafts-api-openapi.yml
  format: yaml
  label: send0 Drafts API
  slug: send0-dev-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-drafts-api-openapi.yml
- filename: send0-dev-events-api-openapi.yml
  format: yaml
  label: send0 Events API
  slug: send0-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-events-api-openapi.yml
- filename: send0-dev-inboxes-api-openapi.yml
  format: yaml
  label: send0 Inboxes API
  slug: send0-dev-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-inboxes-api-openapi.yml
- filename: send0-dev-messages-api-openapi.yml
  format: yaml
  label: send0 Messages API
  slug: send0-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-messages-api-openapi.yml
- filename: send0-dev-threads-api-openapi.yml
  format: yaml
  label: send0 Threads API
  slug: send0-dev-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-threads-api-openapi.yml
- filename: send0-dev-usage-api-openapi.yml
  format: yaml
  label: send0 Usage API
  slug: send0-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-usage-api-openapi.yml
- filename: send0-dev-webhooks-api-openapi.yml
  format: yaml
  label: send0 Webhooks API
  slug: send0-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: send0.dev
  spf: true
hosts:
- cert_expires: Jan  4 12:12:02 2027 GMT
  host: send0.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: send0 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for send0, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: send0
provider_slug: send0-dev
slug: send0-dev-domain-security
source_filename: send0-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: send0.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 12:12:02 2027 GMT\n  hsts: false\ndomains:\n- domain: send0.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/send0-dev/security/send0-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email
- Artificial Intelligence
- Open Source
- Communications
---
