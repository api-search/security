---
api_specs:
- filename: scanbimlabs-io-auth-api-openapi.yml
  format: yaml
  label: scanbimlabs-io Auth API
  slug: scanbimlabs-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanbimlabs-io/openapi/scanbimlabs-io-auth-api-openapi.yml
- filename: scanbimlabs-io-cde-api-openapi.yml
  format: yaml
  label: scanbimlabs-io Cde API
  slug: scanbimlabs-io-cde-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanbimlabs-io/openapi/scanbimlabs-io-cde-api-openapi.yml
- filename: scanbimlabs-io-keys-api-openapi.yml
  format: yaml
  label: scanbimlabs-io Keys API
  slug: scanbimlabs-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanbimlabs-io/openapi/scanbimlabs-io-keys-api-openapi.yml
- filename: scanbimlabs-io-morpheon-api-openapi.yml
  format: yaml
  label: scanbimlabs-io Morpheon API
  slug: scanbimlabs-io-morpheon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanbimlabs-io/openapi/scanbimlabs-io-morpheon-api-openapi.yml
- filename: scanbimlabs-io-zapier-api-openapi.yml
  format: yaml
  label: scanbimlabs-io Zapier API
  slug: scanbimlabs-io-zapier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanbimlabs-io/openapi/scanbimlabs-io-zapier-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dnssec: true
  domain: scanbimlabs.io
  spf: true
hosts:
- cert_expires: Dec 23 17:16:28 2026 GMT
  host: scanbimlabs.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: scanbimlabs-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for scanbimlabs-io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: scanbimlabs-io
provider_slug: scanbimlabs-io
slug: scanbimlabs-io-domain-security
source_filename: scanbimlabs-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-10-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scanbimlabs.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 23 17:16:28 2026 GMT\n  hsts: null\ndomains:\n- domain: scanbimlabs.io\n  dnssec: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n"
source_yaml_url: https://artifacts.apis.io/scanbimlabs-io/security/scanbimlabs-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
---
