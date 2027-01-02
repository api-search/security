---
api_specs:
- filename: kleap-co-account-api-openapi.yml
  format: yaml
  label: Kleap Account API
  slug: kleap-co-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleap-co/openapi/kleap-co-account-api-openapi.yml
- filename: kleap-co-apps-api-openapi.yml
  format: yaml
  label: Kleap Apps API
  slug: kleap-co-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleap-co/openapi/kleap-co-apps-api-openapi.yml
- filename: kleap-co-auth-api-openapi.yml
  format: yaml
  label: Kleap Auth API
  slug: kleap-co-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleap-co/openapi/kleap-co-auth-api-openapi.yml
- filename: kleap-co-tasks-api-openapi.yml
  format: yaml
  label: Kleap Tasks API
  slug: kleap-co-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleap-co/openapi/kleap-co-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kleap.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 15 12:22:37 2027 GMT
  host: kleap.co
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
- cert_expires: Feb 20 00:31:46 2027 GMT
  host: developers.kleap.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kleap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kleap, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kleap
provider_slug: kleap-co
slug: kleap-co-domain-security
source_filename: kleap-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kleap.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 12:22:37 2027 GMT\n  hsts: false\n- host: developers.kleap.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 00:31:46 2027 GMT\n  hsts: false\ndomains:\n- domain: kleap.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kleap-co/security/kleap-co-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Website Builder
- No-Code
- Entrepreneurship
- Software-as-a-Service
---
