---
api_specs:
- filename: outagedeck-com-badges-api-openapi.yml
  format: yaml
  label: OutageDeck Badges API
  slug: outagedeck-com-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outagedeck-com/openapi/outagedeck-com-badges-api-openapi.yml
- filename: outagedeck-com-incidents-api-openapi.yml
  format: yaml
  label: OutageDeck Incidents API
  slug: outagedeck-com-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outagedeck-com/openapi/outagedeck-com-incidents-api-openapi.yml
- filename: outagedeck-com-monitoring-api-openapi.yml
  format: yaml
  label: OutageDeck Monitoring API
  slug: outagedeck-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outagedeck-com/openapi/outagedeck-com-monitoring-api-openapi.yml
- filename: outagedeck-com-providers-api-openapi.yml
  format: yaml
  label: OutageDeck Providers API
  slug: outagedeck-com-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outagedeck-com/openapi/outagedeck-com-providers-api-openapi.yml
- filename: outagedeck-com-services-api-openapi.yml
  format: yaml
  label: OutageDeck Services API
  slug: outagedeck-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outagedeck-com/openapi/outagedeck-com-services-api-openapi.yml
- filename: outagedeck-com-status-api-openapi.yml
  format: yaml
  label: OutageDeck Status API
  slug: outagedeck-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outagedeck-com/openapi/outagedeck-com-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: outagedeck.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 20:00:44 2027 GMT
  host: outagedeck.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OutageDeck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OutageDeck, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: OutageDeck
provider_slug: outagedeck-com
slug: outagedeck-com-domain-security
source_filename: outagedeck-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: outagedeck.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 20:00:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: outagedeck.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/outagedeck-com/security/outagedeck-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cloud Status
- incident tracking
- Alerts
- Developer Tools
---
