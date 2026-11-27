# rustxng-mirror

Mirror of the RustXNG v0.32.0 linux-x86_64 release binary, kept because the upstream repository (formerly github.com/sahenjp/RustXNG) was removed, which broke downstream Docker builds that download the binary.

The binary is split into `.part1`..`.part4` (9 MB chunks). Reassemble with `cat rustxng-v0.32.0-x86_64-unknown-linux-gnu.part* > rustxng-v0.32.0-x86_64-unknown-linux-gnu` and verify against the `.sha256` file (sha256 b19d2fbea16a1b182823edad000518391d435a1a9cca8d182ec61a6df38a484e).

RustXNG is licensed under AGPL-3.0-or-later; see LICENSE and NOTICE. Source was available from the upstream project.
