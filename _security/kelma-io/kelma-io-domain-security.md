---
api_specs:
- filename: kelma-io-account-api-openapi.yml
  format: yaml
  label: Kelma Account API
  slug: kelma-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-account-api-openapi.yml
- filename: kelma-io-applications-api-openapi.yml
  format: yaml
  label: Kelma Applications API
  slug: kelma-io-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-applications-api-openapi.yml
- filename: kelma-io-backups-api-openapi.yml
  format: yaml
  label: Kelma Backups API
  slug: kelma-io-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-backups-api-openapi.yml
- filename: kelma-io-cache-performance-api-openapi.yml
  format: yaml
  label: Kelma Cache & performance API
  slug: kelma-io-cache-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-cache-performance-api-openapi.yml
- filename: kelma-io-collaborators-api-openapi.yml
  format: yaml
  label: Kelma Collaborators API
  slug: kelma-io-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-collaborators-api-openapi.yml
- filename: kelma-io-credentials-api-openapi.yml
  format: yaml
  label: Kelma Credentials API
  slug: kelma-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-credentials-api-openapi.yml
- filename: kelma-io-cron-jobs-api-openapi.yml
  format: yaml
  label: Kelma Cron jobs API
  slug: kelma-io-cron-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-cron-jobs-api-openapi.yml
- filename: kelma-io-databases-api-openapi.yml
  format: yaml
  label: Kelma Databases API
  slug: kelma-io-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-databases-api-openapi.yml
- filename: kelma-io-dns-api-openapi.yml
  format: yaml
  label: Kelma DNS API
  slug: kelma-io-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-dns-api-openapi.yml
- filename: kelma-io-domains-api-openapi.yml
  format: yaml
  label: Kelma Domains API
  slug: kelma-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-domains-api-openapi.yml
- filename: kelma-io-git-api-openapi.yml
  format: yaml
  label: Kelma Git API
  slug: kelma-io-git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-git-api-openapi.yml
- filename: kelma-io-monitoring-reports-api-openapi.yml
  format: yaml
  label: Kelma Monitoring & reports API
  slug: kelma-io-monitoring-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-monitoring-reports-api-openapi.yml
- filename: kelma-io-push-to-live-api-openapi.yml
  format: yaml
  label: Kelma Push to live API
  slug: kelma-io-push-to-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-push-to-live-api-openapi.yml
- filename: kelma-io-redirects-api-openapi.yml
  format: yaml
  label: Kelma Redirects API
  slug: kelma-io-redirects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-redirects-api-openapi.yml
- filename: kelma-io-security-api-openapi.yml
  format: yaml
  label: Kelma Security API
  slug: kelma-io-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-security-api-openapi.yml
- filename: kelma-io-sites-api-openapi.yml
  format: yaml
  label: Kelma Sites API
  slug: kelma-io-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-sites-api-openapi.yml
- filename: kelma-io-terminal-api-openapi.yml
  format: yaml
  label: Kelma Terminal API
  slug: kelma-io-terminal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-terminal-api-openapi.yml
- filename: kelma-io-wordpress-api-openapi.yml
  format: yaml
  label: Kelma Word Press API
  slug: kelma-io-wordpress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-wordpress-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kelma.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - stripe
hosts:
- cert_expires: Feb 14 12:37:06 2027 GMT
  host: kelma.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kelma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kelma, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Kelma
provider_slug: kelma-io
slug: kelma-io-domain-security
source_filename: kelma-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kelma.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:37:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kelma.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - stripe\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kelma-io/security/kelma-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- WordPress
- WooCommerce
- Hosting
- Cloud
- MCP
- Middle East
- AI Agents
---
