---
description: ''
domains:
- caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "certainly.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: meetup.com
  spf: true
hosts:
- cert_expires: Jan  3 06:22:16 2027 GMT
  host: www.meetup.com
  hsts: true
  hsts_max_age: 7776000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  6 19:03:05 2027 GMT
  host: api.meetup.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Meetup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Meetup, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Meetup
provider_slug: meetup
slug: meetup-domain-security
source_filename: meetup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.meetup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 06:22:16 2027 GMT\n  hsts: true\n  hsts_max_age: 7776000\n- host: api.meetup.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  6 19:03:05 2027 GMT\n  hsts: null\ndomains:\n- domain: meetup.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"certainly.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meetup/security/meetup-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Event
- Community
- Group
- Meetups
- Social
- GraphQL
---
