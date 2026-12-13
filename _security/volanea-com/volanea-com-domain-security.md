---
api_specs:
- filename: volanea-com-billing-api-openapi.yml
  format: yaml
  label: Volanea Billing API
  slug: volanea-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-billing-api-openapi.yml
- filename: volanea-com-campaigns-api-openapi.yml
  format: yaml
  label: Volanea Campaigns API
  slug: volanea-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-campaigns-api-openapi.yml
- filename: volanea-com-contacts-api-openapi.yml
  format: yaml
  label: Volanea Contacts API
  slug: volanea-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-contacts-api-openapi.yml
- filename: volanea-com-domains-api-openapi.yml
  format: yaml
  label: Volanea Domains API
  slug: volanea-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-domains-api-openapi.yml
- filename: volanea-com-emails-api-openapi.yml
  format: yaml
  label: Volanea Emails API
  slug: volanea-com-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-emails-api-openapi.yml
- filename: volanea-com-events-api-openapi.yml
  format: yaml
  label: Volanea Events API
  slug: volanea-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-events-api-openapi.yml
- filename: volanea-com-inbound-api-openapi.yml
  format: yaml
  label: Volanea Inbound API
  slug: volanea-com-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-inbound-api-openapi.yml
- filename: volanea-com-inboxes-api-openapi.yml
  format: yaml
  label: Volanea Inboxes API
  slug: volanea-com-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-inboxes-api-openapi.yml
- filename: volanea-com-internal-api-openapi.yml
  format: yaml
  label: Volanea Internal API
  slug: volanea-com-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-internal-api-openapi.yml
- filename: volanea-com-meta-api-openapi.yml
  format: yaml
  label: Volanea Meta API
  slug: volanea-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-meta-api-openapi.yml
- filename: volanea-com-segments-api-openapi.yml
  format: yaml
  label: Volanea Segments API
  slug: volanea-com-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-segments-api-openapi.yml
- filename: volanea-com-send-api-openapi.yml
  format: yaml
  label: Volanea Send API
  slug: volanea-com-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-send-api-openapi.yml
- filename: volanea-com-stats-api-openapi.yml
  format: yaml
  label: Volanea Stats API
  slug: volanea-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-stats-api-openapi.yml
- filename: volanea-com-suppressions-api-openapi.yml
  format: yaml
  label: Volanea Suppressions API
  slug: volanea-com-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-suppressions-api-openapi.yml
- filename: volanea-com-templates-api-openapi.yml
  format: yaml
  label: Volanea Templates API
  slug: volanea-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-templates-api-openapi.yml
- filename: volanea-com-verify-api-openapi.yml
  format: yaml
  label: Volanea Verify API
  slug: volanea-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-verify-api-openapi.yml
- filename: volanea-com-webhooks-api-openapi.yml
  format: yaml
  label: Volanea Webhooks API
  slug: volanea-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-webhooks-api-openapi.yml
- filename: volanea-com-workflows-api-openapi.yml
  format: yaml
  label: Volanea Workflows API
  slug: volanea-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-workflows-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: volanea.com
  spf: true
hosts:
- cert_expires: May  5 09:57:02 2027 GMT
  host: volanea.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Volanea Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Volanea, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Volanea
provider_slug: volanea-com
slug: volanea-com-domain-security
source_filename: volanea-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: volanea.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 09:57:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: volanea.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/volanea-com/security/volanea-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Email
- Transactional
- Software-as-a-Service
- AmazonSES
---
