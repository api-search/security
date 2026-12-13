---
api_specs:
- filename: yunqi-analytics-agent-api-openapi.yml
  format: yaml
  label: Yunqi Analytics Agent Open API
  slug: yunqi-analytics-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-analytics-agent-api-openapi.yml
- filename: yunqi-ai-gateway-api-openapi.yml
  format: yaml
  label: Yunqi AI Gateway API
  slug: yunqi-ai-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-ai-gateway-api-openapi.yml
- filename: yunqi-dqc-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Dqc API
  slug: yunqi-dqc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-dqc-api-openapi.yml
- filename: yunqi-instance-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Instance API
  slug: yunqi-instance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-instance-api-openapi.yml
- filename: yunqi-multirealtimeditask-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Multi Realtime Di Task API
  slug: yunqi-multirealtimeditask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-multirealtimeditask-api-openapi.yml
- filename: yunqi-realtimetask-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Realtime Task API
  slug: yunqi-realtimetask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-realtimetask-api-openapi.yml
- filename: yunqi-scheduletask-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Schedule Task API
  slug: yunqi-scheduletask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-scheduletask-api-openapi.yml
- filename: yunqi-user-management-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) User Management API
  slug: yunqi-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-user-management-api-openapi.yml
- filename: yunqi-virtualcluster-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Virtual Cluster API
  slug: yunqi-virtualcluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-virtualcluster-api-openapi.yml
- filename: yunqi-workspace-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Workspace API
  slug: yunqi-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-workspace-api-openapi.yml
- filename: yunqi-data-source-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Data Source API
  slug: yunqi-data-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-data-source-api-openapi.yml
- filename: yunqi-datasource-api-openapi.yml
  format: yaml
  label: Yunqi (ClickZetta / Singdata Lakehouse) Data Source API
  slug: yunqi-datasource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yunqi/openapi/yunqi-datasource-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: yunqi.tech
  spf: true
- caa: []
  dmarc: false
  dnssec: false
  domain: clickzetta.com
  spf: true
hosts:
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: www.yunqi.tech
  hsts: true
  hsts_max_age: 15724800
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: yunqi.tech
  hsts: true
  hsts_max_age: 15724800
  https: true
  tls_version: TLSv1.3
- host: api.clickzetta.com
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Yunqi (ClickZetta / Singdata Lakehouse) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yunqi (ClickZetta / Singdata Lakehouse), probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Yunqi (ClickZetta / Singdata Lakehouse)
provider_slug: yunqi
slug: yunqi-domain-security
source_filename: yunqi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.yunqi.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: yunqi.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: api.clickzetta.com\n  https: false\ndomains:\n- domain: yunqi.tech\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n- domain: clickzetta.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n"
source_yaml_url: https://artifacts.apis.io/yunqi/security/yunqi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Lakehouse
- Analytics
- SQL
- Cloud
- Data Engineering
- Artificial Intelligence
- Apache Iceberg
- Database
---
