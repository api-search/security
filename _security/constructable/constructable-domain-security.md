---
api_specs:
- filename: constructable-openapi-generated.yml
  format: yaml
  label: Constructable API
  slug: constructable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/constructable/openapi/_ae-authored/constructable-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "amazonaws.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: constructable.ai
  spf: true
hosts:
- cert_expires: Feb  7 23:32:50 2027 GMT
  host: www.constructable.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Constructable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Constructable, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Constructable
provider_slug: constructable
slug: constructable-domain-security
source_filename: constructable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.constructable.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:32:50 2027 GMT\n  hsts: false\ndomains:\n- domain: constructable.ai\n  dnssec: true\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/constructable/security/constructable-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Construction
- Artificial Intelligence
- Project Management
- Software-as-a-Service
---
