---
api_specs:
- filename: fuseinsight-com-openapi-openapi.json
  format: json
  label: FuseApp External API Openapi API
  slug: fuseapp-external-api-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuseinsight-com/openapi/_original/fuseinsight-com-openapi-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: fuseinsight.com
  spf: true
hosts:
- cert_expires: Mar  3 11:47:16 2027 GMT
  host: www.fuseinsight.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fuse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fuse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Fuse
provider_slug: fuseinsight-com
slug: fuseinsight-com-domain-security
source_filename: fuseinsight-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fuseinsight.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:47:16 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: fuseinsight.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fuseinsight-com/security/fuseinsight-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Revenue Cycle
- Automation
---
