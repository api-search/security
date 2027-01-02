---
api_specs:
- filename: masaischool-api-openapi.json
  format: json
  label: FastAPI API
  slug: fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masaischool/openapi/_original/masaischool-api-openapi.json
description: ''
domains:
- caa:
  - 0 iodef "mailto:grievanceofficer@masaischool.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: masaischool.com
  spf: true
hosts:
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: www.masaischool.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Masaischool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Masaischool, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Masaischool
provider_slug: masaischool
slug: masaischool-domain-security
source_filename: masaischool-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.masaischool.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: masaischool.com\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:grievanceofficer@masaischool.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/masaischool/security/masaischool-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Certification
- Enterprise AI
---
