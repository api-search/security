---
api_specs:
- filename: spring-beans-api-openapi.yml
  format: yaml
  label: Spring Framework Beans API
  slug: spring-beans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-beans-api-openapi.yml
- filename: spring-environment-api-openapi.yml
  format: yaml
  label: Spring Framework Environment API
  slug: spring-environment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-environment-api-openapi.yml
- filename: spring-health-api-openapi.yml
  format: yaml
  label: Spring Framework Health API
  slug: spring-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-health-api-openapi.yml
- filename: spring-info-api-openapi.yml
  format: yaml
  label: Spring Framework Info API
  slug: spring-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-info-api-openapi.yml
- filename: spring-loggers-api-openapi.yml
  format: yaml
  label: Spring Framework Loggers API
  slug: spring-loggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-loggers-api-openapi.yml
- filename: spring-mappings-api-openapi.yml
  format: yaml
  label: Spring Framework Mappings API
  slug: spring-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-mappings-api-openapi.yml
- filename: spring-metadata-api-openapi.yml
  format: yaml
  label: Spring Framework Metadata API
  slug: spring-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-metadata-api-openapi.yml
- filename: spring-metrics-api-openapi.yml
  format: yaml
  label: Spring Framework Metrics API
  slug: spring-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-metrics-api-openapi.yml
- filename: spring-project-generation-api-openapi.yml
  format: yaml
  label: Spring Framework Project Generation API
  slug: spring-project-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-project-generation-api-openapi.yml
- filename: spring-threads-api-openapi.yml
  format: yaml
  label: Spring Framework Threads API
  slug: spring-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-threads-api-openapi.yml
- filename: spring-filters-api-openapi.yml
  format: yaml
  label: Spring Framework Filters API
  slug: spring-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-filters-api-openapi.yml
- filename: spring-predicates-api-openapi.yml
  format: yaml
  label: Spring Framework Predicates API
  slug: spring-predicates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-predicates-api-openapi.yml
- filename: spring-routes-api-openapi.yml
  format: yaml
  label: Spring Framework Routes API
  slug: spring-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring/openapi/spring-routes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:spring-administration.pdl@broadcom.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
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
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: start.spring.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spring Framework Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spring Framework, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Spring Framework
provider_slug: spring
slug: spring-domain-security
source_filename: spring-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spring.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.spring.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: start.spring.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: spring.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"ssl.com\"\
  \n  - 0 iodef \"mailto:spring-administration.pdl@broadcom.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spring/security/spring-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Spring Framework
- Artificial Intelligence
- Cloud-Native
- Enterprise
- Framework
- Java
- Microservices
- Open Source
- REST
- Spring Boot
---
