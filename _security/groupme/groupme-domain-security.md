---
api_specs:
- filename: groupme-openapi-generated.yml
  format: yaml
  label: GroupMe API
  slug: groupme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groupme/openapi/_ae-authored/groupme-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com"
  - 0 issue "microsoft.com"
  - 128 contactemail "caarecordaware@microsoft.com"
  - 0 iodef "mailto:caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: groupme.com
  spf: false
hosts:
- cert_expires: Mar  6 12:05:18 2027 GMT
  host: groupme.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  6 12:05:18 2027 GMT
  host: dev.groupme.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.2
- cert_expires: Mar  6 12:05:18 2027 GMT
  host: api.groupme.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GroupMe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GroupMe, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: GroupMe
provider_slug: groupme
slug: groupme-domain-security
source_filename: groupme-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: groupme.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 12:05:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.groupme.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  6 12:05:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.groupme.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  6 12:05:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: groupme.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"microsoft.com\"\n  - 128 contactemail \"caarecordaware@microsoft.com\"\n  - 0 iodef \"mailto:caarecordaware@microsoft.com\"\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/groupme/security/groupme-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Consumer
- Messaging
- Chat
- Bots
- Group Messaging
- Communications
- Social
---
