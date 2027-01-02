# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.7.8 - 2027-01-02

### Fixes

- `check-ips` and `review-traffic` say a bot's operator, and whether it's verified, come with a paid plan that includes bot details ([`e794e9e`](https://github.com/vpndetection-io/openai-plugin/commit/e794e9eb1d7a2feda2173c19dd1a2bf4cdfc6660))
- `review-traffic` says which other details need a paid plan that includes them, such as an ISP proxy's confidence and the company that uses an address, and that the relay and Tor details, the reverse DNS name and the RPKI status come with any key ([`e794e9e`](https://github.com/vpndetection-io/openai-plugin/commit/e794e9eb1d7a2feda2173c19dd1a2bf4cdfc6660))

## 1.7.7 - 2027-01-01

### Fixes

- `check-ips` and `review-traffic` call a count of privacy relays partial only where flagged addresses were left out of the list ([`ab22b07`](https://github.com/vpndetection-io/openai-plugin/commit/ab22b07a9777cf8ce5e78e577f9ca9fa2a899e7c))
- `review-traffic` asks for a row for every address on its first call where a list is longer than 250, and counts relays without looking the list up again, so your addresses aren't counted against your quota twice ([`ab22b07`](https://github.com/vpndetection-io/openai-plugin/commit/ab22b07a9777cf8ce5e78e577f9ca9fa2a899e7c))
- `review-traffic` reads whether a DNS server looks names up for anybody from the full result of an address, since a list's rows don't say ([`ab22b07`](https://github.com/vpndetection-io/openai-plugin/commit/ab22b07a9777cf8ce5e78e577f9ca9fa2a899e7c))
- `database-files` says what publishing a changed copy of an Open database, or something built on it, asks of you: the same license, and a note of what you changed ([`ab22b07`](https://github.com/vpndetection-io/openai-plugin/commit/ab22b07a9777cf8ce5e78e577f9ca9fa2a899e7c))

## 1.7.6 - 2026-12-31

### Fixes

- `check-ips` asks for a row for every address on its first call where a list is longer than 250, so its addresses aren't counted against your quota twice ([`7f53053`](https://github.com/vpndetection-io/openai-plugin/commit/7f5305359f72fb05a1e9ae3c8135b15fae734c75))
- `check-ips` and `review-traffic` say when a count of relays is partial ([`7f53053`](https://github.com/vpndetection-io/openai-plugin/commit/7f5305359f72fb05a1e9ae3c8135b15fae734c75))
- `review-traffic` calls a DNS server an open one only where it looks names up for anybody ([`7f53053`](https://github.com/vpndetection-io/openai-plugin/commit/7f5305359f72fb05a1e9ae3c8135b15fae734c75))
- `database-files` says what sharing an Open database asks of you: the name, the license and a link to each ([`7f53053`](https://github.com/vpndetection-io/openai-plugin/commit/7f5305359f72fb05a1e9ae3c8135b15fae734c75))

## 1.7.5 - 2026-12-30

### Fixes

- Skills: say how many of a hosting or proxy count are privacy relays, and that a null `hard_limit` never stops answers ([`d36a7cd`](https://github.com/vpndetection-io/openai-plugin/commit/d36a7cdc26dc1f2628b991ba2d09be2270c336b5))
- database-files: read `starts` before calling a license expired, since one can be yet to begin ([`d36a7cd`](https://github.com/vpndetection-io/openai-plugin/commit/d36a7cdc26dc1f2628b991ba2d09be2270c336b5))

## 1.7.4 - 2026-12-29

### Fixes

- Skills: count an address under every kind it is, not its first alone ([`c033697`](https://github.com/vpndetection-io/openai-plugin/commit/c033697112767bf67a94d0a0bd180dd7570b8b96))
- Skills: say before a file goes that a free key has only 10 of its addresses checked ([`c033697`](https://github.com/vpndetection-io/openai-plugin/commit/c033697112767bf67a94d0a0bd180dd7570b8b96))

## 1.7.3 - 2026-12-29

### Fixes

- Skills: ask before more than 50 lookups go past the quota, and tell a bot that only claims its name ([`53ec452`](https://github.com/vpndetection-io/openai-plugin/commit/53ec4527d2dd1afb932afbd81ea8b73a8bc91da8))

## 1.7.2 - 2026-12-29

### Fixes

- Skills: say what a checked file left out, and read each cell for what it holds ([`fc2a5b0`](https://github.com/vpndetection-io/openai-plugin/commit/fc2a5b0cb752340acf247e5e732fb02d2764a9f5))
- Skills: ask before a long list goes past the quota, since that can be billed ([`aa98c82`](https://github.com/vpndetection-io/openai-plugin/commit/aa98c8210f80f76a2eb991743f5baa8c37b39e0f))

## 1.7.1 - 2026-12-29

### Fixes

- Call a plan's quota a quota in the listing and its review cases, as the pricing page does ([`8aaddce`](https://github.com/vpndetection-io/openai-plugin/commit/8aaddce089fd91cb8aa3d07b9cffdb37d8e65f4c))

## 1.7.0 - 2026-12-29

### Features

- Skills: read a list answered short, and hand a file over whole ([`b6b240f`](https://github.com/vpndetection-io/openai-plugin/commit/b6b240f8ba41ab7ab189f1fc038139ad473145e2))

### Fixes

- review-traffic: say how much an ISP proxy weighs and how sure we are of it, and leave the decision to the reader ([`b6b240f`](https://github.com/vpndetection-io/openai-plugin/commit/b6b240f8ba41ab7ab189f1fc038139ad473145e2))

## 1.6.1 - 2026-12-21

### Fixes

- review-traffic: what each ISP proxy confidence means, medium included ([`351f57e`](https://github.com/vpndetection-io/openai-plugin/commit/351f57e90fa4ba75157bdebaf32d1ef6a099055d))

## 1.6.0 - 2026-12-05

### Features

- check-ips, review-traffic and the listing: ISP proxies ([`1a6e260`](https://github.com/vpndetection-io/openai-plugin/commit/1a6e2604e5f323f406c89a9c0f2712c7e317b092))

## 1.5.3 - 2026-12-04

### Fixes

- check-ips, review-traffic and the README: the free plan's quota ([`b250ca2`](https://github.com/vpndetection-io/openai-plugin/commit/b250ca2bfa83999b56d3dc2371714d9c10670a6b))

## 1.5.2 - 2026-11-29

### Fixes

- check-ips and review-traffic: what a quota_exceeded lookup still holds ([`ed31603`](https://github.com/vpndetection-io/openai-plugin/commit/ed3160305336a551149ae081e65dab7d69317169))

## 1.5.1 - 2026-11-27

### Fixes

- review-traffic and the README: a bot and the network's type are a paid plan's ([`0877104`](https://github.com/vpndetection-io/openai-plugin/commit/087710478e9e2543f5118153cc31a44ce0b82996))

## 1.5.0 - 2026-11-24

### Features

- check-ips and review-traffic check the user agent an address sent ([`f1c2a53`](https://github.com/vpndetection-io/openai-plugin/commit/f1c2a53ea4d6fdf8838e4d8da9aa4f1c4f2063e3))

### Fixes

- README: the full logo in the footer, light and dark ([`0de639a`](https://github.com/vpndetection-io/openai-plugin/commit/0de639a3acccb498ce810e0e6e5e1abe39a09c3c))

## 1.4.1 - 2026-11-23

### Fixes

- A bot's operator is only claimed unless it's verified ([`77bb146`](https://github.com/vpndetection-io/openai-plugin/commit/77bb146387312afcb9e38f9d88ed2848ee813549))

## 1.4.0 - 2026-11-22

### Features

- check-ips and review-traffic read is_bot and whose bot it is ([`b0a2a0b`](https://github.com/vpndetection-io/openai-plugin/commit/b0a2a0b8eefb531e11b3ae4f54b74fb9864173b8))

### Fixes

- Name the bots that use an address ([`ba7d460`](https://github.com/vpndetection-io/openai-plugin/commit/ba7d46099e0cece32ef79fc1140e15519b2538d9))

## 1.3.0 - 2026-11-20

### Features

- review-traffic reads the service, carrier, satellite and company members ([`76f7c65`](https://github.com/vpndetection-io/openai-plugin/commit/76f7c6589b93ab8805131b2537c52fa5a0ba1a0c))

### Fixes

- README and listing: the free trial without a count ([`6ea4b97`](https://github.com/vpndetection-io/openai-plugin/commit/6ea4b9798d2aae53883ad9c8fe0b0a19485d1352))
- Name anycast, carrier and satellite space and the servers on an address ([`1554439`](https://github.com/vpndetection-io/openai-plugin/commit/1554439f0aac95314ab4ec15ef52029ac6b9aa1c))

## 1.2.6 - 2026-11-12

### Fixes

- The listing reads in sections, each under a heading, with bullets ([`7999e79`](https://github.com/vpndetection-io/openai-plugin/commit/7999e79054744adf0bcebf2d8debfda43a194040))

## 1.2.5 - 2026-11-12

### Fixes

- Say a list of more than 10 addresses needs a paid plan ([`fe5281f`](https://github.com/vpndetection-io/openai-plugin/commit/fe5281f0af824a52e99d89dce7376e42048faadb))

## 1.2.4 - 2026-11-11

### Fixes

- Say an account needs no paid plan, not that the free plan works ([`4cfb731`](https://github.com/vpndetection-io/openai-plugin/commit/4cfb73175ead6b0dca650095b662ff7be9b49087))

## 1.2.3 - 2026-11-11

### Fixes

- Link the listing in the plugin directory ChatGPT and Codex share ([`8d4f4f8`](https://github.com/vpndetection-io/openai-plugin/commit/8d4f4f87fd2d296f52cefc3f3356d3ff1bad0838))
- Say that ChatGPT sends the addresses and database IDs too ([`443fe75`](https://github.com/vpndetection-io/openai-plugin/commit/443fe75c422a3b73e2f7a1fb307f5f8e86510c53))

## 1.2.2 - 2026-11-02

### Fixes

- Write ID and IDs, not id and ids ([`835b40e`](https://github.com/vpndetection-io/openai-plugin/commit/835b40ee4c9e47a631af3ddceb10fabb057964a4))

## 1.2.1 - 2026-10-21

### Fixes

- Name the Open databases in the database skills ([`4dd57d6`](https://github.com/vpndetection-io/openai-plugin/commit/4dd57d60766f590d63ee710670eab55407d7a1e1))

## 1.2.0 - 2026-10-20

### Features

- Read location and asn when screening traffic ([`466972a`](https://github.com/vpndetection-io/openai-plugin/commit/466972aa17de7563de802e4ec15d4941ed5a40ad))

## 1.1.1 - 2026-10-19

### Fixes

- Name public proxies and web gateways in the descriptions ([`4a5b0c0`](https://github.com/vpndetection-io/openai-plugin/commit/4a5b0c00a815e5ec36aa69fa9d4a14f78b928e9d))

## 1.1.0 - 2026-10-18

### Features

- review-traffic weighs `is_pubproxy`, a public proxy ([`6a217c3`](https://github.com/vpndetection-io/openai-plugin/commit/6a217c37af14de8a0256b523cd220dc204ffc0f8))

### Fixes

- review-traffic reads `is_relay` as a privacy relay or an enterprise web gateway ([`eabfbad`](https://github.com/vpndetection-io/openai-plugin/commit/eabfbad7cbf1f29cb38d12b55972b3262ef6d8de))
- Say the database tools need a key with `db.download` ([`43776b5`](https://github.com/vpndetection-io/openai-plugin/commit/43776b5532a80d19daafd59af8e69590868fe463))

## 1.0.1 - 2026-10-12

### Fixes

- Link the walkthrough video OpenAI's review asks for ([`e81aa6a`](https://github.com/vpndetection-io/openai-plugin/commit/e81aa6a2519fec21e27d9fbdbc6b7116eac89b22))

## 1.0.0 - 2026-10-10

### Features

- Check IP addresses and look into the databases from ChatGPT and Codex ([`7b65e89`](https://github.com/vpndetection-io/openai-plugin/commit/7b65e8955d8c6ec2ff96e685f88712eb929f4dd8))
