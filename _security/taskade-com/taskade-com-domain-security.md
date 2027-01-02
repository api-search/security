---
api_specs:
- filename: taskade-com-agent-api-openapi.yml
  format: yaml
  label: Taskade Agent API
  slug: taskade-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-agent-api-openapi.yml
- filename: taskade-com-bundle-api-openapi.yml
  format: yaml
  label: Taskade Bundle API
  slug: taskade-com-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-bundle-api-openapi.yml
- filename: taskade-com-folder-api-openapi.yml
  format: yaml
  label: Taskade Folder API
  slug: taskade-com-folder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-folder-api-openapi.yml
- filename: taskade-com-me-api-openapi.yml
  format: yaml
  label: Taskade Me API
  slug: taskade-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-me-api-openapi.yml
- filename: taskade-com-media-api-openapi.yml
  format: yaml
  label: Taskade Media API
  slug: taskade-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-media-api-openapi.yml
- filename: taskade-com-project-api-openapi.yml
  format: yaml
  label: Taskade Project API
  slug: taskade-com-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-project-api-openapi.yml
- filename: taskade-com-task-api-openapi.yml
  format: yaml
  label: Taskade Task API
  slug: taskade-com-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-task-api-openapi.yml
- filename: taskade-com-workspace-api-openapi.yml
  format: yaml
  label: Taskade Workspace API
  slug: taskade-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-workspace-api-openapi.yml
- filename: taskade-com-action-api-openapi.yml
  format: yaml
  label: Taskade Action API (v2, Beta)
  slug: taskade-com-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-action-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  domain: taskade.com
  spf: true
hosts:
- cert_expires: Jan 20 13:00:19 2027 GMT
  host: taskade.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 18 05:01:30 2027 GMT
  host: www.taskade.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Taskade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taskade, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Taskade
provider_slug: taskade-com
slug: taskade-com-domain-security
source_filename: taskade-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taskade.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 13:00:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.taskade.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 05:01:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: taskade.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taskade-com/security/taskade-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Collaboration
- Artificial Intelligence
- Productivity
- Remote Work
- Low-Code
---
