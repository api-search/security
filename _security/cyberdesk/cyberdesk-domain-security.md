---
api_specs:
- filename: cyberdesk-computer-api-openapi.yml
  format: yaml
  label: Cyberdesk Computer API
  slug: cyberdesk-computer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-computer-api-openapi.yml
- filename: cyberdesk-connections-api-openapi.yml
  format: yaml
  label: Cyberdesk Connections API
  slug: cyberdesk-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-connections-api-openapi.yml
- filename: cyberdesk-cyberdesk-cloud-api-openapi.yml
  format: yaml
  label: Cyberdesk Cyberdesk Cloud API
  slug: cyberdesk-cyberdesk-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-cyberdesk-cloud-api-openapi.yml
- filename: cyberdesk-cyberdriver-auth-api-openapi.yml
  format: yaml
  label: Cyberdesk Cyberdriver Auth API
  slug: cyberdesk-cyberdriver-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-cyberdriver-auth-api-openapi.yml
- filename: cyberdesk-health-api-openapi.yml
  format: yaml
  label: Cyberdesk Health API
  slug: cyberdesk-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-health-api-openapi.yml
- filename: cyberdesk-machines-api-openapi.yml
  format: yaml
  label: Cyberdesk Machines API
  slug: cyberdesk-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-machines-api-openapi.yml
- filename: cyberdesk-model-configurations-api-openapi.yml
  format: yaml
  label: Cyberdesk Model Configurations API
  slug: cyberdesk-model-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-model-configurations-api-openapi.yml
- filename: cyberdesk-pools-api-openapi.yml
  format: yaml
  label: Cyberdesk Pools API
  slug: cyberdesk-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-pools-api-openapi.yml
- filename: cyberdesk-provider-credentials-api-openapi.yml
  format: yaml
  label: Cyberdesk Provider Credentials API
  slug: cyberdesk-provider-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-provider-credentials-api-openapi.yml
- filename: cyberdesk-request-logs-api-openapi.yml
  format: yaml
  label: Cyberdesk Request Logs API
  slug: cyberdesk-request-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-request-logs-api-openapi.yml
- filename: cyberdesk-run-attachments-api-openapi.yml
  format: yaml
  label: Cyberdesk Run Attachments API
  slug: cyberdesk-run-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-run-attachments-api-openapi.yml
- filename: cyberdesk-runs-api-openapi.yml
  format: yaml
  label: Cyberdesk Runs API
  slug: cyberdesk-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-runs-api-openapi.yml
- filename: cyberdesk-trajectories-api-openapi.yml
  format: yaml
  label: Cyberdesk Trajectories API
  slug: cyberdesk-trajectories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-trajectories-api-openapi.yml
- filename: cyberdesk-usage-api-openapi.yml
  format: yaml
  label: Cyberdesk Usage API
  slug: cyberdesk-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-usage-api-openapi.yml
- filename: cyberdesk-workflow-tag-groups-api-openapi.yml
  format: yaml
  label: Cyberdesk Workflow Tag Groups API
  slug: cyberdesk-workflow-tag-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-workflow-tag-groups-api-openapi.yml
- filename: cyberdesk-workflow-tags-api-openapi.yml
  format: yaml
  label: Cyberdesk Workflow Tags API
  slug: cyberdesk-workflow-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-workflow-tags-api-openapi.yml
- filename: cyberdesk-workflows-api-openapi.yml
  format: yaml
  label: Cyberdesk Workflows API
  slug: cyberdesk-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-workflows-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: cyberdesk.io
  spf: true
hosts:
- cert_expires: Mar  7 02:51:03 2027 GMT
  host: www.cyberdesk.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cyberdesk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cyberdesk, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cyberdesk
provider_slug: cyberdesk
slug: cyberdesk-domain-security
source_filename: cyberdesk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cyberdesk.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 02:51:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cyberdesk.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cyberdesk/security/cyberdesk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Computer Use Agents
- Desktop Automation
- Artificial Intelligence
- Robotic Process Automation
- Windows
- Workflow Automation
---
