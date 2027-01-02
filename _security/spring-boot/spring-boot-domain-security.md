---
api_specs:
- filename: spring-boot-application-api-openapi.yml
  format: yaml
  label: Spring Boot Application API
  slug: spring-boot-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-boot/openapi/spring-boot-application-api-openapi.yml
- filename: spring-boot-caches-api-openapi.yml
  format: yaml
  label: Spring Boot Caches API
  slug: spring-boot-caches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-boot/openapi/spring-boot-caches-api-openapi.yml
- filename: spring-boot-configuration-api-openapi.yml
  format: yaml
  label: Spring Boot Configuration API
  slug: spring-boot-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-boot/openapi/spring-boot-configuration-api-openapi.yml
- filename: spring-boot-environment-api-openapi.yml
  format: yaml
  label: Spring Boot Environment API
  slug: spring-boot-environment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-boot/openapi/spring-boot-environment-api-openapi.yml
- filename: spring-boot-health-api-openapi.yml
  format: yaml
  label: Spring Boot Health API
  slug: spring-boot-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-boot/openapi/spring-boot-health-api-openapi.yml
- filename: spring-boot-info-api-openapi.yml
  format: yaml
  label: Spring Boot Info API
  slug: spring-boot-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-boot/openapi/spring-boot-info-api-openapi.yml
- filename: spring-boot-jvm-api-openapi.yml
  format: yaml
  label: Spring Boot JVM API
  slug: spring-boot-jvm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-boot/openapi/spring-boot-jvm-api-openapi.yml
- filename: spring-boot-lifecycle-api-openapi.yml
  format: yaml
  label: Spring Boot Lifecycle API
  slug: spring-boot-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-boot/openapi/spring-boot-lifecycle-api-openapi.yml
- filename: spring-boot-loggers-api-openapi.yml
  format: yaml
  label: Spring Boot Loggers API
  slug: spring-boot-loggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-boot/openapi/spring-boot-loggers-api-openapi.yml
- filename: spring-boot-metrics-api-openapi.yml
  format: yaml
  label: Spring Boot Metrics API
  slug: spring-boot-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-boot/openapi/spring-boot-metrics-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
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
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: docs.spring.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Spring Boot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spring Boot, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Spring Boot
provider_slug: spring-boot
slug: spring-boot-domain-security
source_filename: spring-boot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spring.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.spring.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: spring.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spring-boot/security/spring-boot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Spring Boot
- Auto-Configuration
- Embedded Server
- Framework
- Java
- Microservices
- REST API
- Spring
- Web Development
---
