---
api_specs:
- filename: docker-swarm-config-api-openapi.yml
  format: yaml
  label: Docker Config API
  slug: docker-swarm-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker-swarm/openapi/docker-swarm-config-api-openapi.yml
- filename: docker-swarm-container-api-openapi.yml
  format: yaml
  label: Docker Container API
  slug: docker-swarm-container-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker-swarm/openapi/docker-swarm-container-api-openapi.yml
- filename: docker-swarm-distribution-api-openapi.yml
  format: yaml
  label: Docker Distribution API
  slug: docker-swarm-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker-swarm/openapi/docker-swarm-distribution-api-openapi.yml
- filename: docker-swarm-exec-api-openapi.yml
  format: yaml
  label: Docker Exec API
  slug: docker-swarm-exec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker-swarm/openapi/docker-swarm-exec-api-openapi.yml
- filename: docker-swarm-image-api-openapi.yml
  format: yaml
  label: Docker Image API
  slug: docker-swarm-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker-swarm/openapi/docker-swarm-image-api-openapi.yml
- filename: docker-swarm-network-api-openapi.yml
  format: yaml
  label: Docker Network API
  slug: docker-swarm-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker-swarm/openapi/docker-swarm-network-api-openapi.yml
- filename: docker-swarm-node-api-openapi.yml
  format: yaml
  label: Docker Node API
  slug: docker-swarm-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker-swarm/openapi/docker-swarm-node-api-openapi.yml
- filename: docker-swarm-plugin-api-openapi.yml
  format: yaml
  label: Docker Plugin API
  slug: docker-swarm-plugin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker-swarm/openapi/docker-swarm-plugin-api-openapi.yml
- filename: docker-swarm-secret-api-openapi.yml
  format: yaml
  label: Docker Secret API
  slug: docker-swarm-secret-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker-swarm/openapi/docker-swarm-secret-api-openapi.yml
- filename: docker-swarm-service-api-openapi.yml
  format: yaml
  label: Docker Service API
  slug: docker-swarm-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker-swarm/openapi/docker-swarm-service-api-openapi.yml
- filename: docker-swarm-session-api-openapi.yml
  format: yaml
  label: Docker Session API
  slug: docker-swarm-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker-swarm/openapi/docker-swarm-session-api-openapi.yml
- filename: docker-swarm-swarm-api-openapi.yml
  format: yaml
  label: Docker Swarm API
  slug: docker-swarm-swarm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker-swarm/openapi/docker-swarm-swarm-api-openapi.yml
- filename: docker-swarm-system-api-openapi.yml
  format: yaml
  label: Docker System API
  slug: docker-swarm-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker-swarm/openapi/docker-swarm-system-api-openapi.yml
- filename: docker-swarm-task-api-openapi.yml
  format: yaml
  label: Docker Task API
  slug: docker-swarm-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker-swarm/openapi/docker-swarm-task-api-openapi.yml
- filename: docker-swarm-volume-api-openapi.yml
  format: yaml
  label: Docker Volume API
  slug: docker-swarm-volume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker-swarm/openapi/docker-swarm-volume-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 iodef "mailto:infra+caa-iodef@docker.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-18'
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
provider_slug: docker-swarm
slug: docker-swarm-domain-security
source_filename: docker-swarm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.docker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:52:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\ndomains:\n- domain: docker.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 iodef \"mailto:infra+caa-iodef@docker.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docker-swarm/security/docker-swarm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Clustering
- Container Orchestration
- DevOps
- Docker
- Containers
- Sandbox
- AI Governance
- Hardened Images
- Developer Tools
---
