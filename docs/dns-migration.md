# Moving a domain to Bunny DNS

Done for the 4 domains in November 2026. `local.dns_domains`
holds the state of each domain: `infomaniak` (delegated elsewhere; the Bunny zone is ready but
unused), `bunny` (delegated to Bunny; the TLS certificates of its redirections are issued),
`dnssec` (Bunny DNSSEC on, DS published at the registrar).

1. Write every record of the current zone in `infra/dns_bunny.tf`, apply, and compare the answers
   of both providers' name servers (`dig @<name server> <name> <type>`): identical for everything
   that must not change (site, mail, verification codes).
2. Registrar → domain → DNSSEC: disable it (removes the DS record at the registry), then wait for
   the TTL of the old DS (1 h for `.fr`; 48 h is safe): a DS not matching the new name servers'
   keys makes the domain unreachable (mail included).
3. Registrar → domain → DNS servers: `kiki.bunny.net`, `coco.bunny.net`.
4. Once the registry shows them (`dig NS <domain> @d.nic.fr` for `.fr`): set the domain to `bunny`,
   apply (certificates of its redirections), run
   `python3 scripts/smoke_test.py --env prod --redirect-domains`, and test the mail if it has any.
5. Set it to `dnssec`, apply, **wait one hour** (`dns_ttl`: resolvers must first drop the unsigned
   answers they cached; with the DS published sooner, they answer SERVFAIL until then, as seen for
   `lecolroule.fr`), then publish the DS record of `tofu output dns` at the registrar (DNSSEC → add
   a DS: key tag, algorithm, digest type, digest).

