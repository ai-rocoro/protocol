# Changelog

All notable changes to the LLM Share Protocol will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Initial protocol specification v1.0
- Core protocol specification (protocol-spec.md)
- API specification with OpenAI compatibility (api-spec.md)
- P2P network specification (p2p-spec.md)
- Tokenomics specification (tokenomics-spec.md)
- Data format specification (data-formats.md)
- JSON Schemas for request, response, usage, and provider
- Architecture documentation
- FAQ and Glossary
- Project roadmap

## [1.0.0] - 2025-02-20

### Added

#### Core Protocol
- Protocol version 1.0 specification
- Provider, Consumer, and Relay Node role definitions
- Provider registration and discovery mechanism
- API request/response flow specification
- Settlement and token minting flow
- Error handling and error codes

#### API Specification
- OpenAI-compatible endpoints:
  - POST /v1/chat/completions
  - POST /v1/completions
  - POST /v1/embeddings
  - GET /v1/models
- Token balance and usage APIs
- Provider management APIs
- WebSocket API for real-time communication
- Streaming support (SSE)
- Rate limiting specification

#### P2P Network
- libp2p-based network architecture
- Kademlia DHT implementation specification
- GossipSub message protocol
- NAT traversal (STUN/TURN/ICE)
- Noise Protocol for secure communication
- Network discovery and heartbeat mechanisms

#### Tokenomics
- SHARE Token specification (ERC20 on 0G Chain)
- Dynamic minting mechanism based on LLM token consumption
- Minting coefficient table for various models
- Distribution: 85% Provider, 10% Treasury, 5% Liquidity
- Staking tiers and penalty mechanisms
- 5-year supply projection

#### Data Schemas
- request.schema.json - API request format
- response.schema.json - API response format
- usage.schema.json - Usage record format
- provider.schema.json - Provider information format

#### Documentation
- README with quick start guide
- CONTRIBUTING guide
- CODE_OF_CONDUCT
- SECURITY policy
- Architecture overview, components, and data flow docs
- FAQ and Glossary
- Project roadmap

---

## Version History Summary

| Version | Date | Description |
|---------|------|-------------|
| 1.0.0 | 2025-02-20 | Initial release with complete v1.0 specification |

---

## Future Roadmap

### [1.1.0] - Planned
- Enhanced streaming protocols
- Additional model support
- Improved error handling

### [2.0.0] - Planned
- Smart contract reference implementation
- SDK development
- Cross-chain considerations
- Privacy features

---

[Unreleased]: https://github.com/token-is-token/protocol/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/token-is-token/protocol/releases/tag/v1.0.0
