---
api_specs:
- filename: genmb-com-6f1c2a9e4b7d40e3a5c8f2b19d0e7a64-txt-api-openapi.yml
  format: yaml
  label: GenMB 6f1c2a9e4b7d40e3a5c8f2b19d0e7a64.txt API
  slug: genmb-com-6f1c2a9e4b7d40e3a5c8f2b19d0e7a64-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-6f1c2a9e4b7d40e3a5c8f2b19d0e7a64-txt-api-openapi.yml
- filename: genmb-com-default-api-openapi.yml
  format: yaml
  label: GenMB Com Default API
  slug: genmb-com-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-default-api-openapi.yml
- filename: genmb-com-genmb-deploy-service-api-openapi.yml
  format: yaml
  label: GenMB GenMB Deploy Service API
  slug: genmb-com-genmb-deploy-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-genmb-deploy-service-api-openapi.yml
- filename: genmb-com-health-api-openapi.yml
  format: yaml
  label: GenMB Health API
  slug: genmb-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-health-api-openapi.yml
- filename: genmb-com-llms-full-txt-api-openapi.yml
  format: yaml
  label: GenMB Llms Full.txt API
  slug: genmb-com-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-llms-full-txt-api-openapi.yml
- filename: genmb-com-llms-txt-api-openapi.yml
  format: yaml
  label: GenMB Llms.txt API
  slug: genmb-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-llms-txt-api-openapi.yml
- filename: genmb-com-robots-txt-api-openapi.yml
  format: yaml
  label: GenMB Robots.txt API
  slug: genmb-com-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-robots-txt-api-openapi.yml
- filename: genmb-com-sitemap-xml-api-openapi.yml
  format: yaml
  label: GenMB Sitemap.xml API
  slug: genmb-com-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmb-com/openapi/genmb-com-sitemap-xml-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: genmb.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- host: genmb.com
  https: false
  https_record:
    present: false
- host: api.genmb.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GenMB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GenMB, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GenMB
provider_slug: genmb-com
slug: genmb-com-domain-security
source_filename: genmb-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: genmb.com\n  https_record:\n    present: false\n  https: false\n- host: api.genmb.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: genmb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genmb-com/security/genmb-com-domain-security.yml
summary_line: DMARC
tags:
- Company
- Technology
- Development
- Placeholder
---
