---
api_specs:
- filename: squid-cache-statistics-api-openapi.yml
  format: yaml
  label: Squid Cache Statistics API
  slug: squid-cache-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squid/openapi/squid-cache-statistics-api-openapi.yml
- filename: squid-configuration-api-openapi.yml
  format: yaml
  label: Squid Configuration API
  slug: squid-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squid/openapi/squid-configuration-api-openapi.yml
- filename: squid-connections-api-openapi.yml
  format: yaml
  label: Squid Connections API
  slug: squid-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squid/openapi/squid-connections-api-openapi.yml
- filename: squid-memory-api-openapi.yml
  format: yaml
  label: Squid Memory API
  slug: squid-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squid/openapi/squid-memory-api-openapi.yml
- filename: squid-operations-api-openapi.yml
  format: yaml
  label: Squid Operations API
  slug: squid-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squid/openapi/squid-operations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: squid-cache.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 21:56:14 2027 GMT
  host: www.squid-cache.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Squid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Squid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Squid
provider_slug: squid
slug: squid-domain-security
source_filename: squid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.squid-cache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 21:56:14 2027 GMT\n  hsts: false\ndomains:\n- domain: squid-cache.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/squid/security/squid-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Caching Proxy
- Proxy
- HTTP Proxy
- Web Cache
- Access Control
- Content Filtering
---
