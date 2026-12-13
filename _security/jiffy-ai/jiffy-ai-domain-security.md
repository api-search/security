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
- caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "godaddy.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: jiffy.ai
  spf: true
hosts:
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: jiffy.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: JIFFY.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JIFFY.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: JIFFY.ai
provider_slug: jiffy-ai
slug: jiffy-ai-domain-security
source_filename: jiffy-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jiffy.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: jiffy.ai\n  dnssec: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"godaddy.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jiffy-ai/security/jiffy-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Wealth Management
- Fintech
- Client Engagement
---
