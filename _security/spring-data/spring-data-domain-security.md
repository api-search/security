---
api_specs:
- filename: spring-data-association-api-openapi.yml
  format: yaml
  label: Spring Data Association API
  slug: spring-data-association-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-data/openapi/spring-data-association-api-openapi.yml
- filename: spring-data-collection-api-openapi.yml
  format: yaml
  label: Spring Data Collection API
  slug: spring-data-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-data/openapi/spring-data-collection-api-openapi.yml
- filename: spring-data-discovery-api-openapi.yml
  format: yaml
  label: Spring Data Discovery API
  slug: spring-data-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-data/openapi/spring-data-discovery-api-openapi.yml
- filename: spring-data-item-api-openapi.yml
  format: yaml
  label: Spring Data Item API
  slug: spring-data-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-data/openapi/spring-data-item-api-openapi.yml
- filename: spring-data-profile-api-openapi.yml
  format: yaml
  label: Spring Data Profile API
  slug: spring-data-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-data/openapi/spring-data-profile-api-openapi.yml
- filename: spring-data-search-api-openapi.yml
  format: yaml
  label: Spring Data Search API
  slug: spring-data-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-data/openapi/spring-data-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: spring.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: spring.io
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spring Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spring Data, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Spring Data
provider_slug: spring-data
slug: spring-data-domain-security
source_filename: spring-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spring.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: spring.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spring-data/security/spring-data-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data Access
- Database
- Framework
- Java
- JPA
- MongoDB
- ORM
- Redis
- REST
- Spring
---
