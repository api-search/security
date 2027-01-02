---
api_specs:
- filename: usagemax-com-agent-protocols-api-openapi.yml
  format: yaml
  label: UsageMax Agent protocols API
  slug: usagemax-com-agent-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usagemax-com/openapi/usagemax-com-agent-protocols-api-openapi.yml
- filename: usagemax-com-cli-ingestion-api-openapi.yml
  format: yaml
  label: UsageMax CLI ingestion API
  slug: usagemax-com-cli-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usagemax-com/openapi/usagemax-com-cli-ingestion-api-openapi.yml
- filename: usagemax-com-delegated-oauth-api-openapi.yml
  format: yaml
  label: UsageMax Delegated OAuth API
  slug: usagemax-com-delegated-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usagemax-com/openapi/usagemax-com-delegated-oauth-api-openapi.yml
- filename: usagemax-com-private-gateway-api-openapi.yml
  format: yaml
  label: UsageMax Private gateway API
  slug: usagemax-com-private-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usagemax-com/openapi/usagemax-com-private-gateway-api-openapi.yml
- filename: usagemax-com-public-reads-api-openapi.yml
  format: yaml
  label: UsageMax Public reads API
  slug: usagemax-com-public-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usagemax-com/openapi/usagemax-com-public-reads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usagemax.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 22:41:22 2027 GMT
  host: usagemax.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UsageMax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UsageMax, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: UsageMax
provider_slug: usagemax-com
slug: usagemax-com-domain-security
source_filename: usagemax-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usagemax.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 22:41:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: usagemax.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usagemax-com/security/usagemax-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Software-as-a-Service
- Analytics
- Software Usage
- DevOps
---
