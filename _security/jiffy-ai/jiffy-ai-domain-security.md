---
api_specs:
- filename: jiffy-ai-certifications-api-openapi.yml
  format: yaml
  label: JIFFY.ai Certifications API
  slug: jiffy-ai-certifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jiffy-ai/openapi/jiffy-ai-certifications-api-openapi.yml
- filename: jiffy-ai-documents-api-openapi.yml
  format: yaml
  label: JIFFY.ai Documents API
  slug: jiffy-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jiffy-ai/openapi/jiffy-ai-documents-api-openapi.yml
- filename: jiffy-ai-sub-processors-api-openapi.yml
  format: yaml
  label: JIFFY.ai Sub Processors API
  slug: jiffy-ai-sub-processors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jiffy-ai/openapi/jiffy-ai-sub-processors-api-openapi.yml
- filename: jiffy-ai-verify-api-openapi.yml
  format: yaml
  label: JIFFY.ai Verify API
  slug: jiffy-ai-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jiffy-ai/openapi/jiffy-ai-verify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "godaddy.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jiffy.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: jiffy.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  9 02:37:17 2027 GMT
  host: trust.jiffy.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: JIFFY.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JIFFY.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: JIFFY.ai
provider_slug: jiffy-ai
slug: jiffy-ai-domain-security
source_filename: jiffy-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jiffy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: false\n- host: trust.jiffy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 02:37:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jiffy.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/jiffy-ai/security/jiffy-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Wealth Management
- Fintech
- Client Engagement
---
