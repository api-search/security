---
api_specs:
- filename: ravendb-openapi-generated.yml
  format: yaml
  label: RavenDB API
  slug: ravendb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravendb/openapi/_ae-authored/ravendb-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: ravendb.net
  spf: true
hosts:
- cert_expires: May 13 23:59:59 2027 GMT
  host: ravendb.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RavenDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RavenDB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: RavenDB
provider_slug: ravendb
slug: ravendb-domain-security
source_filename: ravendb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ravendb.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: ravendb.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ravendb/security/ravendb-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Database
- NoSQL
- Document Database
- ACID
- Database-as-a-Service
- AI Agents
- Vector Search
---
