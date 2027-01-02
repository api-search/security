---
api_specs:
- filename: caddy-adapt-api-openapi.yml
  format: yaml
  label: Caddy Adapt API
  slug: caddy-adapt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caddy/openapi/caddy-adapt-api-openapi.yml
- filename: caddy-configuration-api-openapi.yml
  format: yaml
  label: Caddy Configuration API
  slug: caddy-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caddy/openapi/caddy-configuration-api-openapi.yml
- filename: caddy-lifecycle-api-openapi.yml
  format: yaml
  label: Caddy Lifecycle API
  slug: caddy-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caddy/openapi/caddy-lifecycle-api-openapi.yml
- filename: caddy-pki-api-openapi.yml
  format: yaml
  label: Caddy PKI API
  slug: caddy-pki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caddy/openapi/caddy-pki-api-openapi.yml
- filename: caddy-reverse-proxy-api-openapi.yml
  format: yaml
  label: Caddy Reverse Proxy API
  slug: caddy-reverse-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caddy/openapi/caddy-reverse-proxy-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: caddyserver.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 11 00:58:23 2027 GMT
  host: caddyserver.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Caddy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Caddy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Caddy
provider_slug: caddy
slug: caddy-domain-security
source_filename: caddy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: caddyserver.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 00:58:23 2027 GMT\n  hsts: false\ndomains:\n- domain: caddyserver.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/caddy/security/caddy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Automatic HTTPS
- Go
- Load Balancer
- Reverse Proxy
- TLS
- Web Server
---
