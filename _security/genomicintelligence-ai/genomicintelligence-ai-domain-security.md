---
api_specs:
- filename: genomicintelligence-ai-health-api-openapi.yml
  format: yaml
  label: Genomic Intelligence Health API
  slug: genomicintelligence-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genomicintelligence-ai/openapi/genomicintelligence-ai-health-api-openapi.yml
- filename: genomicintelligence-ai-tasks-api-openapi.yml
  format: yaml
  label: Genomic Intelligence Tasks API
  slug: genomicintelligence-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genomicintelligence-ai/openapi/genomicintelligence-ai-tasks-api-openapi.yml
- filename: genomicintelligence-ai-workflows-api-openapi.yml
  format: yaml
  label: Genomic Intelligence Workflows API
  slug: genomicintelligence-ai-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genomicintelligence-ai/openapi/genomicintelligence-ai-workflows-api-openapi.yml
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
  domain: genomicintelligence.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 23 15:57:13 2027 GMT
  host: genomicintelligence.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  5 10:32:36 2027 GMT
  host: docs.genomicintelligence.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: api.genomicintelligence.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Genomic Intelligence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Genomic Intelligence, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Genomic Intelligence
provider_slug: genomicintelligence-ai
slug: genomicintelligence-ai-domain-security
source_filename: genomicintelligence-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: genomicintelligence.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 15:57:13 2027 GMT\n  hsts: false\n- host: docs.genomicintelligence.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 10:32:36 2027 GMT\n  hsts: false\n- host: api.genomicintelligence.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: genomicintelligence.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genomicintelligence-ai/security/genomicintelligence-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Genomics
- Artificial Intelligence
- Bioinformatics
- DNA
---
