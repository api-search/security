---
api_specs:
- filename: don-schema-register-openapi.json
  format: json
  label: Schema-register API
  slug: schema-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developer-overheid-nl/openapi/don-schema-register-openapi.json
- filename: don-tools-api-openapi.yaml
  format: yaml
  label: Tools API
  slug: tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developer-overheid-nl/openapi/don-tools-api-openapi.yaml
description: ''
domains:
- caa:
  - 0 issuewild "sectigo.com"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:systemteam@logius.nl"
  - 0 issue "certsign.ro"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: overheid.nl
  spf: true
hosts:
- cert_expires: Dec 14 10:31:25 2026 GMT
  host: apis.developer.overheid.nl
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dutch Government API Register Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dutch Government API Register, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Dutch Government API Register
provider_slug: developer-overheid-nl
slug: developer-overheid-nl-domain-security
source_filename: developer-overheid-nl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apis.developer.overheid.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 14 10:31:25 2026 GMT\n  hsts: false\ndomains:\n- domain: overheid.nl\n  dnssec: true\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:systemteam@logius.nl\"\n  - 0 issue \"certsign.ro\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/developer-overheid-nl/security/developer-overheid-nl-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Government
- Netherlands
- Open Data
- Transparency
---
