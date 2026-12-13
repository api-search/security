---
api_specs:
- filename: socialfaktory-com-api-openapi.json
  format: json
  label: SocialFaktory API API
  slug: socialfaktory-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialfaktory-com/openapi/_original/socialfaktory-com-api-openapi.json
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:hello@socialfaktory.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: socialfaktory.com
  spf: true
hosts:
- cert_expires: Jan 23 18:20:24 2027 GMT
  host: socialfaktory.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SocialFaktory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SocialFaktory, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SocialFaktory
provider_slug: socialfaktory-com
slug: socialfaktory-com-domain-security
source_filename: socialfaktory-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socialfaktory.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 18:20:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: socialfaktory.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:hello@socialfaktory.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socialfaktory-com/security/socialfaktory-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Social Media
- Content Generation
- Video
- Marketing
---
