---
api_specs:
- filename: docker-config-api-openapi.yml
  format: yaml
  label: Docker Config API
  slug: docker-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-config-api-openapi.yml
- filename: docker-container-api-openapi.yml
  format: yaml
  label: Docker Container API
  slug: docker-container-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-container-api-openapi.yml
- filename: docker-distribution-api-openapi.yml
  format: yaml
  label: Docker Distribution API
  slug: docker-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-distribution-api-openapi.yml
- filename: docker-exec-api-openapi.yml
  format: yaml
  label: Docker Exec API
  slug: docker-exec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-exec-api-openapi.yml
- filename: docker-image-api-openapi.yml
  format: yaml
  label: Docker Image API
  slug: docker-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-image-api-openapi.yml
- filename: docker-network-api-openapi.yml
  format: yaml
  label: Docker Network API
  slug: docker-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-network-api-openapi.yml
- filename: docker-node-api-openapi.yml
  format: yaml
  label: Docker Node API
  slug: docker-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-node-api-openapi.yml
- filename: docker-plugin-api-openapi.yml
  format: yaml
  label: Docker Plugin API
  slug: docker-plugin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-plugin-api-openapi.yml
- filename: docker-secret-api-openapi.yml
  format: yaml
  label: Docker Secret API
  slug: docker-secret-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-secret-api-openapi.yml
- filename: docker-service-api-openapi.yml
  format: yaml
  label: Docker Service API
  slug: docker-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-service-api-openapi.yml
- filename: docker-session-api-openapi.yml
  format: yaml
  label: Docker Session API
  slug: docker-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-session-api-openapi.yml
- filename: docker-swarm-api-openapi.yml
  format: yaml
  label: Docker Swarm API
  slug: docker-swarm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-swarm-api-openapi.yml
- filename: docker-system-api-openapi.yml
  format: yaml
  label: Docker System API
  slug: docker-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-system-api-openapi.yml
- filename: docker-task-api-openapi.yml
  format: yaml
  label: Docker Task API
  slug: docker-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-task-api-openapi.yml
- filename: docker-volume-api-openapi.yml
  format: yaml
  label: Docker Volume API
  slug: docker-volume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-volume-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:infra+caa-iodef@docker.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: docker.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Feb 25 08:52:05 2027 GMT
  host: www.docker.com
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Docker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Docker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Docker
provider_slug: docker
slug: docker-domain-security
source_filename: docker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.docker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:52:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\ndomains:\n- domain: docker.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:infra+caa-iodef@docker.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docker/security/docker-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud
- Containers
- Developer Tools
- DevOps
- Infrastructure
- Microservices
- Docker
---
