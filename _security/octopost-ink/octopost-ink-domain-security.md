---
api_specs:
- filename: octopost-ink-accounts-api-openapi.yml
  format: yaml
  label: octopost-ink Accounts API
  slug: octopost-ink-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopost-ink/openapi/octopost-ink-accounts-api-openapi.yml
- filename: octopost-ink-posts-api-openapi.yml
  format: yaml
  label: octopost-ink Posts API
  slug: octopost-ink-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopost-ink/openapi/octopost-ink-posts-api-openapi.yml
- filename: octopost-ink-queue-settings-api-openapi.yml
  format: yaml
  label: octopost-ink Queue Settings API
  slug: octopost-ink-queue-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopost-ink/openapi/octopost-ink-queue-settings-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild ";"
  - 0 iodef "mailto:hello@greatwork.company"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: octopost.ink
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 22:12:58 2027 GMT
  host: octopost.ink
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: octopost-ink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for octopost-ink, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: octopost-ink
provider_slug: octopost-ink
slug: octopost-ink-domain-security
source_filename: octopost-ink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: octopost.ink\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 22:12:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: octopost.ink\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \";\"\n  - 0 iodef \"mailto:hello@greatwork.company\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/octopost-ink/security/octopost-ink-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Social Media
- Automation
- Marketing
---
