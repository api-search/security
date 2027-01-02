---
api_specs:
- filename: whats-up-docker-app-api-openapi.yml
  format: yaml
  label: What's Up Docker App API
  slug: whats-up-docker-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whats-up-docker/openapi/whats-up-docker-app-api-openapi.yml
- filename: whats-up-docker-authentication-api-openapi.yml
  format: yaml
  label: What's Up Docker Authentication API
  slug: whats-up-docker-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whats-up-docker/openapi/whats-up-docker-authentication-api-openapi.yml
- filename: whats-up-docker-containers-api-openapi.yml
  format: yaml
  label: What's Up Docker Containers API
  slug: whats-up-docker-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whats-up-docker/openapi/whats-up-docker-containers-api-openapi.yml
- filename: whats-up-docker-events-api-openapi.yml
  format: yaml
  label: What's Up Docker Events API
  slug: whats-up-docker-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whats-up-docker/openapi/whats-up-docker-events-api-openapi.yml
- filename: whats-up-docker-logs-api-openapi.yml
  format: yaml
  label: What's Up Docker Logs API
  slug: whats-up-docker-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whats-up-docker/openapi/whats-up-docker-logs-api-openapi.yml
- filename: whats-up-docker-registries-api-openapi.yml
  format: yaml
  label: What's Up Docker Registries API
  slug: whats-up-docker-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whats-up-docker/openapi/whats-up-docker-registries-api-openapi.yml
- filename: whats-up-docker-server-api-openapi.yml
  format: yaml
  label: What's Up Docker Server API
  slug: whats-up-docker-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whats-up-docker/openapi/whats-up-docker-server-api-openapi.yml
- filename: whats-up-docker-store-api-openapi.yml
  format: yaml
  label: What's Up Docker Store API
  slug: whats-up-docker-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whats-up-docker/openapi/whats-up-docker-store-api-openapi.yml
- filename: whats-up-docker-triggers-api-openapi.yml
  format: yaml
  label: What's Up Docker Triggers API
  slug: whats-up-docker-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whats-up-docker/openapi/whats-up-docker-triggers-api-openapi.yml
- filename: whats-up-docker-watchers-api-openapi.yml
  format: yaml
  label: What's Up Docker Watchers API
  slug: whats-up-docker-watchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whats-up-docker/openapi/whats-up-docker-watchers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getwud.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  3 05:22:06 2027 GMT
  host: getwud.app
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: What's Up Docker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for What''s Up Docker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: What's Up Docker
provider_slug: whats-up-docker
slug: whats-up-docker-domain-security
source_filename: whats-up-docker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getwud.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 05:22:06 2027 GMT\n  hsts: false\ndomains:\n- domain: getwud.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whats-up-docker/security/whats-up-docker-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Container Management
- Docker
- Kubernetes
- Open Source
- Automation
---
