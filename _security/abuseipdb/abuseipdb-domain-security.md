---
api_specs:
- filename: abuseipdb-blacklist-api-openapi.yml
  format: yaml
  label: AbuseIPDB Blacklist API
  slug: abuseipdb-blacklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abuseipdb/openapi/abuseipdb-blacklist-api-openapi.yml
- filename: abuseipdb-management-api-openapi.yml
  format: yaml
  label: AbuseIPDB Management API
  slug: abuseipdb-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abuseipdb/openapi/abuseipdb-management-api-openapi.yml
- filename: abuseipdb-reports-api-openapi.yml
  format: yaml
  label: AbuseIPDB Reports API
  slug: abuseipdb-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abuseipdb/openapi/abuseipdb-reports-api-openapi.yml
- filename: abuseipdb-reputation-api-openapi.yml
  format: yaml
  label: AbuseIPDB Reputation API
  slug: abuseipdb-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abuseipdb/openapi/abuseipdb-reputation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: abuseipdb.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 27 22:00:30 2027 GMT
  host: www.abuseipdb.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 17:25:53 2027 GMT
  host: docs.abuseipdb.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 22:00:30 2027 GMT
  host: api.abuseipdb.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AbuseIPDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AbuseIPDB, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: AbuseIPDB
provider_slug: abuseipdb
slug: abuseipdb-domain-security
source_filename: abuseipdb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.abuseipdb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 22:00:30 2027 GMT\n  hsts: null\n- host: docs.abuseipdb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 17:25:53 2027 GMT\n  hsts: false\n- host: api.abuseipdb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 22:00:30 2027 GMT\n  hsts: null\ndomains:\n- domain: abuseipdb.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abuseipdb/security/abuseipdb-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Anti Malware
- Blacklist
- Cybersecurity
- IP Reputation
- Network Security
- Public APIs
- Threat Intelligence
---
