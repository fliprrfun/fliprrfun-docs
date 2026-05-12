# THREAT MODEL & SECURITY POLICY

## 1. Overview
Fliprr relies on rapid trade execution, centralized taste computation, and decentralized settlement. This hybrid architecture introduces specific trust boundaries and attack surfaces. This document outlines the adversarial analysis and mitigation controls.

## 2. Trust Boundaries & Data Flow

### Client to Edge API
User actions (swipes) are submitted from the Next.js PWA to the Vercel Edge API.
- **Risk**: API abuse, sybil swipe farming to manipulate global token analytics, and unauthorized access to other users' Taste Profiles.
- **Control**: Strict JWT authentication. Every swipe submission must be cryptographically signed by the connected wallet (Phantom) or embedded identity provider.
- **IDOR Prevention**: All endpoints retrieving or modifying taste data enforce explicit ownership checks. Admin service accounts are heavily restricted and isolated.

### Edge API to Solana RPC / Jupiter
Trade intents are constructed on the Edge API but executed on the blockchain via Jupiter.
- **Risk**: MEV front-running, sandwich attacks, and transaction malleability.
- **Control**: Slippage tolerance is strictly hardcoded for automated actions (e.g., Super-flips). RPC endpoints are authenticated and monitored for latency. Routing relies entirely on Jupiter's verified contract infrastructure.

### Database Layer
The PostgreSQL database stores sensitive historical trading behavior and preferences.
- **Risk**: Data exfiltration exposing user trading strategies.
- **Control**: Encryption at rest. Principle of least privilege enforced via Row-Level Security (RLS). No direct external access to the database layer.

## 3. Application Security Testing
All deployments require:
1. Static analysis (SAST) of Edge function code.
2. Dependency scanning for vulnerable NPM packages.
3. Automated validation of JWT implementation to prevent signature stripping or algorithm substitution attacks.

## 4. Incident Response
If a vulnerability is discovered within the routing logic or API infrastructure, the platform can enter a graceful degradation mode where trading is paused but portfolio visibility remains active.
