---
api_specs:
- filename: amazee-io-auth-api-openapi.yml
  format: yaml
  label: amazee.io Auth API
  slug: amazee-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-auth-api-openapi.yml
- filename: amazee-io-health-api-openapi.yml
  format: yaml
  label: amazee.io Health API
  slug: amazee-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-health-api-openapi.yml
- filename: amazee-io-public-api-openapi.yml
  format: yaml
  label: amazee.io Public API
  slug: amazee-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-public-api-openapi.yml
- filename: amazee-io-system-api-openapi.yml
  format: yaml
  label: amazee.io System API
  slug: amazee-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-system-api-openapi.yml
description: ''
domains:
- caa:
  - 128 issue "pki.goog"
  - 128 issue "sectigo.com"
  - 128 issuewild "sectigo.com"
  - 0 iodef "mailto:technology+iodef@amazee.io"
  - 128 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: amazee.io
  spf: true
hosts:
- cert_expires: Dec 30 16:39:36 2026 GMT
  host: amazee.io
  hsts: true
  hsts_max_age: 31557600
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: amazee.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for amazee.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: amazee.io
provider_slug: amazee-io
slug: amazee-io-domain-security
source_filename: amazee-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: amazee.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 16:39:36 2026 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: amazee.io\n  dnssec: false\n  caa:\n  - 128 issue \"pki.goog\"\n  - 128 issue \"sectigo.com\"\n  - 128 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:technology+iodef@amazee.io\"\n  - 128 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazee-io/security/amazee-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Hosting
- Kubernetes
- Drupal
- Open Source
- Platform-as-a-Service
- AI Gateway
- GraphQL
---
