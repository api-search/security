---
api_specs:
- filename: lumail-io-campaigns-api-openapi.yml
  format: yaml
  label: Lumail Campaigns API
  slug: lumail-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumail-io/openapi/lumail-io-campaigns-api-openapi.yml
- filename: lumail-io-domains-api-openapi.yml
  format: yaml
  label: Lumail Domains API
  slug: lumail-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumail-io/openapi/lumail-io-domains-api-openapi.yml
- filename: lumail-io-email-api-openapi.yml
  format: yaml
  label: Lumail Email API
  slug: lumail-io-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumail-io/openapi/lumail-io-email-api-openapi.yml
- filename: lumail-io-events-api-openapi.yml
  format: yaml
  label: Lumail Events API
  slug: lumail-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumail-io/openapi/lumail-io-events-api-openapi.yml
- filename: lumail-io-subscribers-api-openapi.yml
  format: yaml
  label: Lumail Subscribers API
  slug: lumail-io-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumail-io/openapi/lumail-io-subscribers-api-openapi.yml
- filename: lumail-io-tags-api-openapi.yml
  format: yaml
  label: Lumail Tags API
  slug: lumail-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumail-io/openapi/lumail-io-tags-api-openapi.yml
- filename: lumail-io-verify-api-openapi.yml
  format: yaml
  label: Lumail Verify API
  slug: lumail-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumail-io/openapi/lumail-io-verify-api-openapi.yml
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
  dnssec: false
  dnssec_validated: false
  domain: lumail.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 08:05:25 2027 GMT
  host: lumail.io
  hsts: false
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
name: Lumail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lumail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lumail
provider_slug: lumail-io
slug: lumail-io-domain-security
source_filename: lumail-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lumail.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:05:25 2027 GMT\n  hsts: false\ndomains:\n- domain: lumail.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lumail-io/security/lumail-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Email Marketing
- Automation
- Software-as-a-Service
---
