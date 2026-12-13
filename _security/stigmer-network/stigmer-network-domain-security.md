---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: stigmer.network
  spf: true
hosts:
- cert_expires: Feb 17 15:56:27 2027 GMT
  host: stigmer.network
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stigmer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stigmer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Stigmer
provider_slug: stigmer-network
slug: stigmer-network-domain-security
source_filename: stigmer-network-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stigmer.network\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 15:56:27 2027 GMT\n  hsts: false\ndomains:\n- domain: stigmer.network\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stigmer-network/security/stigmer-network-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Amazon Web Services
- Contracts
- Open Source
- Knowledge-Network
---
