---
api_specs:
- filename: passportcraft-com-categories-api-openapi.yml
  format: yaml
  label: PassportCraft Categories API
  slug: passportcraft-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportcraft-com/openapi/passportcraft-com-categories-api-openapi.yml
- filename: passportcraft-com-organizations-api-openapi.yml
  format: yaml
  label: PassportCraft Organizations API
  slug: passportcraft-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportcraft-com/openapi/passportcraft-com-organizations-api-openapi.yml
- filename: passportcraft-com-whoami-api-openapi.yml
  format: yaml
  label: PassportCraft Whoami API
  slug: passportcraft-com-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportcraft-com/openapi/passportcraft-com-whoami-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dnssec: false
  domain: passportcraft.com
  spf: true
hosts:
- cert_expires: Jan 14 05:18:44 2027 GMT
  host: passportcraft.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PassportCraft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PassportCraft, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PassportCraft
provider_slug: passportcraft-com
slug: passportcraft-com-domain-security
source_filename: passportcraft-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: passportcraft.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 05:18:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: passportcraft.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n"
source_yaml_url: https://artifacts.apis.io/passportcraft-com/security/passportcraft-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Digital Product Passport
- EU Compliance
- Software-as-a-Service
- B2B
- Sustainability
---
