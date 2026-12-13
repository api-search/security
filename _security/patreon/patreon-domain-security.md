---
api_specs:
- filename: patreon-oauth2-api-openapi.yml
  format: yaml
  label: Patreon Oauth2 API
  slug: patreon-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patreon/openapi/patreon-oauth2-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: patreon.com
  spf: true
hosts:
- cert_expires: Feb  7 05:40:30 2027 GMT
  host: www.patreon.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  7 05:40:30 2027 GMT
  host: docs.patreon.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Patreon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Patreon, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Patreon
provider_slug: patreon
slug: patreon-domain-security
source_filename: patreon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.patreon.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:40:30 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.patreon.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:40:30 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: patreon.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/patreon/security/patreon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Creator Economy
- Membership
- Subscription
- Content
- Community
---
