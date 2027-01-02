---
api_specs:
- filename: agentfilings-com-earnings-api-openapi.yml
  format: yaml
  label: AgentFilings Earnings API
  slug: agentfilings-com-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfilings-com/openapi/agentfilings-com-earnings-api-openapi.yml
- filename: agentfilings-com-filings-api-openapi.yml
  format: yaml
  label: AgentFilings Filings API
  slug: agentfilings-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfilings-com/openapi/agentfilings-com-filings-api-openapi.yml
- filename: agentfilings-com-health-api-openapi.yml
  format: yaml
  label: AgentFilings Health API
  slug: agentfilings-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfilings-com/openapi/agentfilings-com-health-api-openapi.yml
- filename: agentfilings-com-insiders-api-openapi.yml
  format: yaml
  label: AgentFilings Insiders API
  slug: agentfilings-com-insiders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfilings-com/openapi/agentfilings-com-insiders-api-openapi.yml
- filename: agentfilings-com-probe-api-openapi.yml
  format: yaml
  label: AgentFilings Probe API
  slug: agentfilings-com-probe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfilings-com/openapi/agentfilings-com-probe-api-openapi.yml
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
  domain: agentfilings.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 14 23:09:03 2027 GMT
  host: agentfilings.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 23:33:57 2027 GMT
  host: api.agentfilings.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AgentFilings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentFilings, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: AgentFilings
provider_slug: agentfilings-com
slug: agentfilings-com-domain-security
source_filename: agentfilings-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentfilings.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 23:09:03 2027 GMT\n  hsts: false\n- host: api.agentfilings.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:33:57 2027 GMT\n  hsts: false\ndomains:\n- domain: agentfilings.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentfilings-com/security/agentfilings-com-domain-security.yml
summary_line: TLSv1.3
tags:
- SEC
- EDGAR
- Finance
- Artificial Intelligence
- Data
- Filings
---
