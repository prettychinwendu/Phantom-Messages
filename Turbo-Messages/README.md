# Quantum Chat Smart Contract

## Overview

QuantumChat is an advanced decentralized messaging platform built on the Stacks blockchain. It provides a quantum-resistant, privacy-focused communication system featuring encrypted messaging, comprehensive user identity management, conversation threading, and robust access controls designed for censorship-resistant communication.

## Features

### Core Messaging
- **Encrypted Message Transmission**: Send quantum-encrypted messages with comprehensive validation
- **Message Storage**: Secure storage with metadata tracking including timestamps and priority levels
- **Message Retrieval**: Paginated message retrieval for both sent and received messages
- **Conversation Threading**: Multi-participant conversation threads with privacy controls

### User Management
- **Profile Creation**: Establish user profiles with quantum-safe encryption keys
- **Profile Modification**: Update display names, encryption keys, and privacy levels
- **Privacy Controls**: Configurable privacy levels (0-10) for enhanced user control
- **Account Status Tracking**: Monitor account creation timestamps and current status

### Relationship Management
- **User Blocking**: Block problematic users with detailed reasons
- **Trusted Contacts**: Add trusted contacts with customizable trust levels (0-10)
- **Contact Management**: Organize contacts with nicknames and categories
- **Relationship Validation**: Prevent self-targeting and duplicate relationships

### Group Communication
- **Thread Creation**: Create multi-participant conversation threads
- **Thread Management**: Update thread status and privacy settings
- **Access Control**: Verify user permissions for thread participation
- **Participant Limits**: Support up to 10 participants per thread

### Administrative Features
- **Platform Controls**: Configure operational status and maintenance mode
- **Emergency Shutdown**: Emergency platform shutdown capabilities
- **Usage Statistics**: Comprehensive platform usage and performance metrics
- **Administrator Tools**: Platform-wide management and monitoring

## Technical Specifications

### Constants and Limits
- **Maximum Message Length**: 1,000 characters
- **Maximum Display Name**: 50 characters
- **Maximum Encryption Key Size**: 100 characters
- **Maximum Thread Participants**: 10 users
- **Trust Level Range**: 0-10
- **Privacy Level Range**: 0-10
- **Message Priority Range**: 0-10

### Data Structures

#### Message Storage
```clarity
{
    message-sender: principal,
    message-recipient: principal,
    encrypted-content: (string-ascii 1000),
    creation-timestamp: uint,
    uses-quantum-encryption: bool,
    conversation-thread-id: (optional uint),
    message-priority-level: uint
}
```

#### User Profiles
```clarity
{
    user-display-name: (string-ascii 50),
    quantum-safe-public-key: (optional (string-ascii 100)),
    account-creation-timestamp: uint,
    user-privacy-level: uint,
    current-account-status: (string-ascii 20)
}
```

#### Conversation Threads
```clarity
{
    thread-creator: principal,
    thread-participant-list: (list 10 principal),
    thread-creation-timestamp: uint,
    thread-privacy-level: uint,
    thread-active-status: bool
}
```

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 200 | ERR-UNAUTHORIZED-ACCESS | Access denied for the requested operation |
| 201 | ERR-MESSAGE-NOT-FOUND | Message with specified ID not found |
| 202 | ERR-INVALID-RECIPIENT | Invalid or blocked recipient |
| 203 | ERR-MESSAGE-TOO-LONG | Message exceeds maximum length |
| 204 | ERR-USER-ALREADY-BLOCKED | User is already blocked |
| 205 | ERR-USER-NOT-BLOCKED | User is not currently blocked |
| 206 | ERR-CANNOT-TARGET-SELF | Cannot perform action on self |
| 207 | ERR-INVALID-PAGINATION | Invalid pagination parameters |
| 208 | ERR-INVALID-PARAMETERS | Invalid function parameters |
| 209 | ERR-INVALID-THREAD | Thread does not exist |
| 210 | ERR-TRUST-LEVEL-OUT-OF-RANGE | Trust level outside valid range |
| 211 | ERR-PRIVACY-LEVEL-OUT-OF-RANGE | Privacy level outside valid range |
| 212 | ERR-PLATFORM-DISABLED | Platform is currently disabled |
| 213 | ERR-INSUFFICIENT-PERMISSIONS | Insufficient permissions for operation |
| 214 | ERR-INVALID-ENCRYPTION-KEY | Invalid encryption key format |
| 215 | ERR-TOO-MANY-PARTICIPANTS | Thread exceeds participant limit |

## Public Functions

### Message Functions
- `transmit-encrypted-message`: Send encrypted messages with optional thread assignment
- `fetch-user-sent-messages`: Retrieve paginated sent messages
- `fetch-user-received-messages`: Retrieve paginated received messages

### Profile Functions
- `establish-user-profile`: Create user profile with encryption keys
- `modify-user-profile-information`: Update existing profile information

### Relationship Functions
- `block-problematic-user`: Block users with specified reasons
- `unblock-previously-blocked-user`: Remove users from blocked list
- `add-trusted-contact-relationship`: Add contacts with trust levels
- `remove-trusted-contact-relationship`: Remove trusted contacts

### Thread Functions
- `create-group-conversation-thread`: Create multi-participant threads
- `update-conversation-thread-status`: Modify thread active status
- `fetch-conversation-thread-messages`: Retrieve thread messages

### Administrative Functions
- `configure-platform-operational-status`: Toggle platform operations
- `toggle-system-maintenance-mode`: Enable/disable maintenance mode
- `emergency-platform-shutdown`: Emergency platform shutdown

## Read-Only Functions

### Information Retrieval
- `retrieve-message-by-id`: Get message by unique identifier
- `fetch-user-profile-data`: Retrieve user profile information
- `verify-user-blocking-status`: Check blocking relationships
- `get-trusted-contact-details`: Get contact information
- `fetch-conversation-thread-details`: Get thread information

### Platform Information
- `get-total-platform-message-count`: Total messages processed
- `verify-platform-operational-status`: Check platform status
- `get-platform-comprehensive-info`: Complete platform information
- `fetch-administrator-information`: Administrative details
- `fetch-platform-usage-statistics`: Usage and performance metrics

## Security Features

### Quantum Resistance
- Support for quantum-safe encryption keys
- Quantum encryption flag for future-proof messaging
- Encryption key validation and format checking

### Access Control
- Principal-based authentication
- Thread participation verification
- Administrator privilege validation
- Self-targeting prevention

### Privacy Protection
- Configurable privacy levels
- User blocking mechanisms
- Trusted contact systems
- Message content encryption

## Usage Examples

### Creating a User Profile
```clarity
(establish-user-profile 
    "Alice" 
    (some "quantum-safe-key-abc123") 
    u5)
```

### Sending an Encrypted Message
```clarity
(transmit-encrypted-message 
    'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7
    "Hello, this is an encrypted message"
    true
    none
    u1)
```

### Creating a Conversation Thread
```clarity
(create-group-conversation-thread 
    (list 'SP1... 'SP2... 'SP3...)
    u3)
```

## Platform Information

- **Platform Name**: QuantumChat
- **Blockchain**: Stacks
- **Language**: Clarity Smart Contract Language