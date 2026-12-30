# slskNet.Runtime

<p align="center">
  <a href="https://github.com/snapetech-org/slskNet.Runtime/actions/workflows/build.yml"><img src="https://github.com/snapetech-org/slskNet.Runtime/actions/workflows/build.yml/badge.svg" alt="Build and test status"></a>
  <a href="https://github.com/snapetech-org/slskNet.Runtime/releases/latest"><img src="https://img.shields.io/github/v/release/snapetech-org/slskNet.Runtime?sort=date&amp;label=version&amp;color=007ec6" alt="Latest release"></a>
  <a href="https://github.com/snapetech-org/slskNet.Runtime/releases/latest"><img src="https://img.shields.io/badge/NuGet-.nupkg-004880?logo=nuget&amp;logoColor=white" alt="NuGet .nupkg"></a>
  <a href="https://github.com/snapetech-org/slskNet.Runtime/releases/latest"><img src="https://img.shields.io/badge/symbols-.snupkg-007ec6" alt="symbols .snupkg"></a>
  <br>
  <a href="https://github.com/jpdillingham/Soulseek.NET"><img src="https://img.shields.io/badge/base-Soulseek.NET-873aac" alt="base Soulseek.NET"></a>
  <a href="#license"><img src="https://img.shields.io/badge/license-GPL--3.0%20%2B%20terms-de5a32" alt="license GPL-3.0 + terms"></a>
  <a href="https://github.com/snapetech-org/slskNet.Runtime/issues"><img src="https://img.shields.io/badge/support-issues-5865F2?logo=github&amp;logoColor=white" alt="support issues"></a>
</p>

slskNet.Runtime is a slskdN-maintained .NET Standard runtime transport library for the Soulseek network.

This is a modified version of Soulseek.NET. It is not maintained by, endorsed by, or affiliated with the Soulseek.NET project or its author(s).

[Releases](https://github.com/snapetech-org/slskNet.Runtime/releases) · [Runtime changes](#runtime-changes) · [Examples](examples/) · [Protocol APIs](guides/transport-and-protocol-reference.md#added-protocol-apis) · [Licence](#license) · [All guides](guides/README.md)

## Using the library

Start in [examples](examples/) and compare the client options with your application’s current dependency. Test one connection and a single request before opting into peer capability discovery. Keep configuration and test credentials separate from published examples.

| Integration question | Reference |
| --- | --- |
| Which behaviours differ from Soulseek.NET? | [Runtime change notes](docs/fork-runtime-changes.md) |
| Will an existing client still work? | [Compatibility](guides/transport-and-protocol-reference.md#compatibility) and [version ranges](guides/transport-and-protocol-reference.md#reserved-minor-version-ranges) |
| How do I subscribe to recommendations or send messages? | [Protocol API additions](guides/transport-and-protocol-reference.md#added-protocol-apis) |
| What is planned for the mesh? | [Migration plan](docs/mesh-migration-plan.md) |

Check the [changelog](CHANGELOG.md) against the package version in the consuming application. Test fallback behaviour with peers that do not announce optional extensions. Report the package version and failing operation without including user credentials.

## Runtime Changes

- Package and repository branding changed to `slskNet.Runtime`.
- Optional Soulseek type-1 peer/distributed/transfer obfuscation metadata is supported in `SetListenPort`, peer-address responses, and `ConnectToPeer` responses.
- A dedicated type-1 obfuscated peer/distributed/transfer listener can be configured.
- Outbound peer/distributed/transfer dials can prefer compatible obfuscated endpoints while keeping regular direct and indirect fallback paths.
- slskdN peer capability descriptors can be exchanged over reserved peer-message envelopes and tracked in a runtime registry.
- Ed25519 descriptor signing and verification helpers are available for applications that need signed slskdN capability metadata.
- Mesh rendezvous helpers can use native Soulseek interests and similar-user lookups without adding a new distributed wire format.
- Wishlist search scheduling can honor server-provided wishlist interval information.
- Server interest and recommendation protocol messages are exposed through first-class client APIs.
- Multi-user private-message sends are exposed through a bounded, deduplicated client API.
- `CannotCreateRoom` server responses are surfaced as room join failures instead of being ignored.
- New protocol parsers validate collection counts before allocating or reading repeated values.

Type-1 obfuscation is not encryption. It is a compatibility/privacy posture for peer-message (`P`), distributed-message (`D`), and file-transfer (`F`) streams with regular fallback retained.

## License

This software is licensed under the GNU General Public License v3.0 with Additional Terms pursuant to Section 7 of the GPLv3. The complete license text is in [LICENSE](LICENSE), and the required notices are in [NOTICE](NOTICE).

Original Soulseek.NET copyright and license notices are preserved in source files. Modified source files include slskdN modification notices.

## Guides

<a id="added-protocol-apis"></a><a id="authentication-hash"></a><a id="compatibility"></a><a id="feature-summary"></a><a id="interests-and-recommendations"></a><a id="multi-user-private-messages"></a><a id="peerdistributedtransfer-obfuscation"></a><a id="reserved-minor-version-ranges"></a><a id="room-creation-failures"></a><a id="slskdn-capability-descriptors-and-rendezvous"></a>

**[Transport and protocol reference](guides/transport-and-protocol-reference.md)**

<a id="local-security-scanning"></a><a id="references"></a>

**[Provenance and checks](guides/provenance-and-checks.md)**

[Changelog](CHANGELOG.md) · [Contribute](CONTRIBUTING.md) · [Attribution](NOTICE) · [License](LICENSE) · [Issues](https://github.com/snapetech-org/slskNet.Runtime/issues)
