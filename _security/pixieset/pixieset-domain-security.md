---
api_specs:
- filename: pixieset-clients-api-openapi.yml
  format: yaml
  label: Pixieset Clients API
  slug: pixieset-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixieset/openapi/pixieset-clients-api-openapi.yml
- filename: pixieset-collections-api-openapi.yml
  format: yaml
  label: Pixieset Collections API
  slug: pixieset-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixieset/openapi/pixieset-collections-api-openapi.yml
- filename: pixieset-contracts-api-openapi.yml
  format: yaml
  label: Pixieset Contracts API
  slug: pixieset-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixieset/openapi/pixieset-contracts-api-openapi.yml
- filename: pixieset-invoices-api-openapi.yml
  format: yaml
  label: Pixieset Invoices API
  slug: pixieset-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixieset/openapi/pixieset-invoices-api-openapi.yml
- filename: pixieset-sessions-api-openapi.yml
  format: yaml
  label: Pixieset Sessions API
  slug: pixieset-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixieset/openapi/pixieset-sessions-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: pixieset.com
  spf: true
hosts:
- cert_expires: Feb 27 21:15:54 2027 GMT
  host: pixieset.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 27 21:15:54 2027 GMT
  host: studio.pixieset.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 27 21:15:54 2027 GMT
  host: galleries.pixieset.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pixieset Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pixieset, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Pixieset
provider_slug: pixieset
slug: pixieset-domain-security
source_filename: pixieset-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pixieset.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 21:15:54 2027 GMT\n  hsts: false\n- host: studio.pixieset.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 21:15:54 2027 GMT\n  hsts: null\n- host: galleries.pixieset.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 21:15:54 2027 GMT\n  hsts: false\ndomains:\n- domain: pixieset.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pixieset/security/pixieset-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Photography
- Client Galleries
- Studio Management
- CRM
- Booking
- Invoicing
- Contracts
---
