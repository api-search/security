---
api_specs:
- filename: gradle-auth-api-openapi.yml
  format: yaml
  label: Gradle Auth API
  slug: gradle-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradle/openapi/gradle-auth-api-openapi.yml
- filename: gradle-buildcache-api-openapi.yml
  format: yaml
  label: Gradle BuildCache API
  slug: gradle-buildcache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradle/openapi/gradle-buildcache-api-openapi.yml
- filename: gradle-builds-api-openapi.yml
  format: yaml
  label: Gradle Builds API
  slug: gradle-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradle/openapi/gradle-builds-api-openapi.yml
- filename: gradle-comparison-api-openapi.yml
  format: yaml
  label: Gradle Comparison API
  slug: gradle-comparison-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradle/openapi/gradle-comparison-api-openapi.yml
- filename: gradle-failures-api-openapi.yml
  format: yaml
  label: Gradle Failures API
  slug: gradle-failures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradle/openapi/gradle-failures-api-openapi.yml
- filename: gradle-meta-api-openapi.yml
  format: yaml
  label: Gradle Meta API
  slug: gradle-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradle/openapi/gradle-meta-api-openapi.yml
- filename: gradle-projects-api-openapi.yml
  format: yaml
  label: Gradle Projects API
  slug: gradle-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradle/openapi/gradle-projects-api-openapi.yml
- filename: gradle-testdistribution-api-openapi.yml
  format: yaml
  label: Gradle TestDistribution API
  slug: gradle-testdistribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradle/openapi/gradle-testdistribution-api-openapi.yml
- filename: gradle-tests-api-openapi.yml
  format: yaml
  label: Gradle Tests API
  slug: gradle-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradle/openapi/gradle-tests-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: develocity.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 06:07:41 2027 GMT
  host: docs.develocity.ai
  hsts: false
  https: true
  https_record:
    alpn:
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
name: Gradle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gradle, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gradle
provider_slug: gradle
slug: gradle-domain-security
source_filename: gradle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.develocity.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:07:41 2027 GMT\n  hsts: false\ndomains:\n- domain: develocity.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gradle/security/gradle-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Developer Tools
- Build Automation
- Developer Productivity
- CI/CD
- Build Analytics
- Testing
- DevOps
- Java
- Build Cache
---
