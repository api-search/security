---
api_specs:
- filename: apriori-agent-api-openapi.yml
  format: yaml
  label: aPriori Agent API
  slug: apriori-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apriori/openapi/apriori-agent-api-openapi.yml
- filename: apriori-workflow-api-openapi.yml
  format: yaml
  label: aPriori Workflow API
  slug: apriori-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apriori/openapi/apriori-workflow-api-openapi.yml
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
  domain: apriori.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 16 01:00:50 2027 GMT
  host: www.apriori.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 12:32:36 2027 GMT
  host: docs.apriori.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: aPriori Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for aPriori, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: aPriori
provider_slug: apriori
slug: apriori-domain-security
source_filename: apriori-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apriori.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 01:00:50 2027 GMT\n  hsts: null\n- host: docs.apriori.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 12:32:36 2027 GMT\n  hsts: null\ndomains:\n- domain: apriori.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apriori/security/apriori-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Manufacturing
- Product Cost Management
- Design for Manufacturability
- Should Cost
- Plm Integration
- Cost Engineering
- Digital Manufacturing
- Sustainability
- Workflow Automation
- CAD
---
