---
api_specs:
- filename: abacore-net-abacore-workspace-api-openapi.yml
  format: yaml
  label: Abacore Abacore Workspace API
  slug: abacore-net-abacore-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-abacore-workspace-api-openapi.yml
- filename: abacore-net-ai-api-openapi.yml
  format: yaml
  label: Abacore AI API
  slug: abacore-net-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-ai-api-openapi.yml
- filename: abacore-net-cabinet-api-openapi.yml
  format: yaml
  label: Abacore Cabinet API
  slug: abacore-net-cabinet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-cabinet-api-openapi.yml
- filename: abacore-net-discovery-api-openapi.yml
  format: yaml
  label: Abacore Discovery API
  slug: abacore-net-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-discovery-api-openapi.yml
- filename: abacore-net-healthz-api-openapi.yml
  format: yaml
  label: Abacore Healthz API
  slug: abacore-net-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-healthz-api-openapi.yml
- filename: abacore-net-livez-api-openapi.yml
  format: yaml
  label: Abacore Livez API
  slug: abacore-net-livez-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-livez-api-openapi.yml
- filename: abacore-net-llms-txt-api-openapi.yml
  format: yaml
  label: Abacore Llms.txt API
  slug: abacore-net-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-llms-txt-api-openapi.yml
- filename: abacore-net-meta-api-openapi.yml
  format: yaml
  label: Abacore Meta API
  slug: abacore-net-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-meta-api-openapi.yml
- filename: abacore-net-opportunities-api-openapi.yml
  format: yaml
  label: Abacore Opportunities API
  slug: abacore-net-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-opportunities-api-openapi.yml
- filename: abacore-net-register-api-openapi.yml
  format: yaml
  label: Abacore Register API
  slug: abacore-net-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-register-api-openapi.yml
- filename: abacore-net-request-api-openapi.yml
  format: yaml
  label: Abacore Request API
  slug: abacore-net-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-request-api-openapi.yml
- filename: abacore-net-resources-api-openapi.yml
  format: yaml
  label: Abacore Resources API
  slug: abacore-net-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-resources-api-openapi.yml
- filename: abacore-net-school-api-openapi.yml
  format: yaml
  label: Abacore School API
  slug: abacore-net-school-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-school-api-openapi.yml
- filename: abacore-net-sitemap-xml-api-openapi.yml
  format: yaml
  label: Abacore Sitemap.xml API
  slug: abacore-net-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-sitemap-xml-api-openapi.yml
- filename: abacore-net-well-known-api-openapi.yml
  format: yaml
  label: Abacore .well Known API
  slug: abacore-net-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-well-known-api-openapi.yml
- filename: abacore-net-workspace-api-openapi.yml
  format: yaml
  label: Abacore Workspace API
  slug: abacore-net-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abacore-net/openapi/abacore-net-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: abacore.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 25 20:15:20 2027 GMT
  host: abacore.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 08:06:56 2027 GMT
  host: workspace.abacore.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Abacore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Abacore, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Abacore
provider_slug: abacore-net
slug: abacore-net-domain-security
source_filename: abacore-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: abacore.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 20:15:20 2027 GMT\n  hsts: false\n- host: workspace.abacore.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 08:06:56 2027 GMT\n  hsts: null\ndomains:\n- domain: abacore.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abacore-net/security/abacore-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Cybersecurity
- Blockchain
- IoT
- Data Center
---
