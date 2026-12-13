---
api_specs:
- filename: fandom-openapi-generated.yml
  format: yaml
  label: Fandom API
  slug: fandom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fandom/openapi/_ae-authored/fandom-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 iodef "mailto:domains@fandom.com"
  - 0 iodef "mailto:ops-l@fandom.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: fandom.com
  spf: true
hosts:
- cert_expires: Feb  8 14:27:21 2027 GMT
  host: www.fandom.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 10 19:04:08 2027 GMT
  host: community.fandom.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fandom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fandom, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fandom
provider_slug: fandom
slug: fandom-domain-security
source_filename: fandom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fandom.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 14:27:21 2027 GMT\n  hsts: null\n- host: community.fandom.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 19:04:08 2027 GMT\n  hsts: null\ndomains:\n- domain: fandom.com\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:domains@fandom.com\"\n  - 0 iodef \"mailto:ops-l@fandom.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fandom/security/fandom-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Consumer
- Wiki
- Media Wiki
- Media
- Entertainment
- Community
- Content
- Fan Community
---
