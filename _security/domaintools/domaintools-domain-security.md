---
api_specs:
- filename: domaintools-flex-search-api-openapi.yml
  format: yaml
  label: DomainTools Flex search API
  slug: domaintools-flex-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-flex-search-api-openapi.yml
- filename: domaintools-information-api-openapi.yml
  format: yaml
  label: DomainTools Information API
  slug: domaintools-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-information-api-openapi.yml
- filename: domaintools-iris-detect-api-openapi.yml
  format: yaml
  label: DomainTools Iris Detect API
  slug: domaintools-iris-detect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-iris-detect-api-openapi.yml
- filename: domaintools-iris-enrich-api-openapi.yml
  format: yaml
  label: DomainTools Iris Enrich API
  slug: domaintools-iris-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-iris-enrich-api-openapi.yml
- filename: domaintools-iris-investigate-api-openapi.yml
  format: yaml
  label: DomainTools Iris Investigate API
  slug: domaintools-iris-investigate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-iris-investigate-api-openapi.yml
- filename: domaintools-lookups-api-openapi.yml
  format: yaml
  label: DomainTools Lookups API
  slug: domaintools-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-lookups-api-openapi.yml
- filename: domaintools-monitors-api-openapi.yml
  format: yaml
  label: DomainTools Monitors API
  slug: domaintools-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-monitors-api-openapi.yml
- filename: domaintools-ping-api-openapi.yml
  format: yaml
  label: DomainTools Ping API
  slug: domaintools-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-ping-api-openapi.yml
- filename: domaintools-rate-limit-api-openapi.yml
  format: yaml
  label: DomainTools Rate Limit API
  slug: domaintools-rate-limit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-rate-limit-api-openapi.yml
- filename: domaintools-rdata-lookups-api-openapi.yml
  format: yaml
  label: DomainTools rdata Lookups API
  slug: domaintools-rdata-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-rdata-lookups-api-openapi.yml
- filename: domaintools-rrset-lookups-api-openapi.yml
  format: yaml
  label: DomainTools rrset Lookups API
  slug: domaintools-rrset-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-rrset-lookups-api-openapi.yml
- filename: domaintools-siebatchd-api-openapi.yml
  format: yaml
  label: DomainTools Siebatchd API
  slug: domaintools-siebatchd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-siebatchd-api-openapi.yml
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
  domain: domaintools.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: dnsdb.info
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 30 18:19:18 2027 GMT
  host: www.domaintools.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan  2 23:59:59 2027 GMT
  host: docs.domaintools.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: api.dnsdb.info
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DomainTools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DomainTools, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DomainTools
provider_slug: domaintools
slug: domaintools-domain-security
source_filename: domaintools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.domaintools.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:19:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.domaintools.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.dnsdb.info\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: domaintools.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - miro\n  mx: 6\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dnsdb.info\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/domaintools/security/domaintools-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Threat Intelligence
- Domain Intelligence
- DNS
- WHOIS
- Passive DNS
- Cybersecurity
- Domain Monitoring
- Risk Scoring
- Security
---
