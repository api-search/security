---
api_specs:
- filename: bulko-io-account-api-openapi.yml
  format: yaml
  label: Bulko Account API
  slug: bulko-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-account-api-openapi.yml
- filename: bulko-io-campaigns-api-openapi.yml
  format: yaml
  label: Bulko Campaigns API
  slug: bulko-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-campaigns-api-openapi.yml
- filename: bulko-io-email-verifier-api-openapi.yml
  format: yaml
  label: Bulko Email Verifier API
  slug: bulko-io-email-verifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-email-verifier-api-openapi.yml
- filename: bulko-io-replies-api-openapi.yml
  format: yaml
  label: Bulko Replies API
  slug: bulko-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-replies-api-openapi.yml
- filename: bulko-io-smtp-access-api-openapi.yml
  format: yaml
  label: Bulko SMTP Access API
  slug: bulko-io-smtp-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-smtp-access-api-openapi.yml
- filename: bulko-io-subscribers-api-openapi.yml
  format: yaml
  label: Bulko Subscribers API
  slug: bulko-io-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-subscribers-api-openapi.yml
- filename: bulko-io-suppressions-api-openapi.yml
  format: yaml
  label: Bulko Suppressions API
  slug: bulko-io-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-suppressions-api-openapi.yml
- filename: bulko-io-webhooks-api-openapi.yml
  format: yaml
  label: Bulko Webhooks API
  slug: bulko-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: bulko.io
  spf: true
hosts:
- cert_expires: Jan  9 15:26:09 2027 GMT
  host: bulko.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bulko Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bulko, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bulko
provider_slug: bulko-io
slug: bulko-io-domain-security
source_filename: bulko-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bulko.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 15:26:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bulko.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bulko-io/security/bulko-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Email
- B2B
- Marketing
---
