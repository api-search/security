---
api_specs:
- filename: iprally-openapi-generated.yml
  format: yaml
  label: Iprally API
  slug: iprally-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iprally/openapi/_ae-authored/iprally-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@iprally.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: true
  domain: iprally.com
  spf: true
hosts:
- cert_expires: Jan 27 18:00:31 2027 GMT
  host: www.iprally.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Iprally Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Iprally, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Iprally
provider_slug: iprally
slug: iprally-domain-security
source_filename: iprally-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iprally.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 18:00:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: iprally.com\n  dnssec: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@iprally.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iprally/security/iprally-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Patents
- Search
- Intelligence
- Law
- Artificial Intelligence
---
