---
api_specs:
- filename: cedardb-openapi-generated.yml
  format: yaml
  label: CedarDB API
  slug: cedardb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cedardb/openapi/_ae-authored/cedardb-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: cedardb.com
  spf: true
hosts:
- cert_expires: Feb  8 09:12:14 2027 GMT
  host: cedardb.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CedarDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CedarDB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CedarDB
provider_slug: cedardb
slug: cedardb-domain-security
source_filename: cedardb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cedardb.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 09:12:14 2027 GMT\n  hsts: false\ndomains:\n- domain: cedardb.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cedardb/security/cedardb-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Database
- Cloud
- Analytics
- Open Source
---
