# AirTrack 🌬️ - Immutable Air Quality Ledger

## Overview

AirTrack is a decentralized air quality monitoring platform built on the Stacks blockchain. The system creates an immutable ledger of pollution data, enabling transparent environmental tracking and providing a reliable source of truth for air quality measurements across different locations.

## Features

### Core Functionality
- **Immutable Data Recording**: Permanent storage of air quality measurements on-chain
- **Multi-Parameter Monitoring**: Track PM2.5, PM10, CO2, NO2, and Air Quality Index (AQI)
- **Station Management**: Register and manage air quality monitoring stations
- **Historical Data Access**: Complete audit trail of all environmental measurements
- **Data Integrity**: Blockchain-secured pollution data that cannot be tampered with
- **Real-time Alerts**: Threshold-based pollution level monitoring

### Smart Contract Architecture
- **Station Registry Contract**: Manages monitoring station registration and metadata
- **Air Quality Ledger Contract**: Records and stores immutable pollution measurements
- **Decentralized Verification**: Multiple data sources for enhanced reliability

## Technical Stack

- **Blockchain**: Stacks 2.0
- **Smart Contracts**: Clarity language
- **Development**: Clarinet framework
- **Testing**: Vitest with Clarinet SDK
- **CI/CD**: GitHub Actions

## Project Structure

```
AirTrack/
├── contracts/
│   ├── station-registry.clar        # Monitoring station management
│   └── pollution-ledger.clar        # Air quality data recording
├── tests/
│   ├── station-registry_test.ts     # Station management tests
│   └── pollution-ledger_test.ts     # Data recording tests
├── settings/
│   ├── Devnet.toml                 # Development network config
│   ├── Testnet.toml                # Test network config
│   └── Mainnet.toml                # Main network config
├── Clarinet.toml                   # Project configuration
├── package.json                    # Node.js dependencies
└── README.md                       # This file
```

## Getting Started

### Prerequisites
- [Clarinet](https://github.com/hirosystems/clarinet)
- [Node.js](https://nodejs.org/) (for testing)
- [Git](https://git-scm.com/)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd AirTrack
```

2. Install dependencies:
```bash
npm install
```

3. Check contract syntax:
```bash
clarinet check
```

4. Run tests:
```bash
npm test
```

## Usage

### Deploying Contracts

1. **Development Network**:
```bash
clarinet integrate
```

2. **Testnet Deployment**:
```bash
clarinet deploy --testnet
```

### Key Operations

#### Register a Monitoring Station
```clarity
(contract-call? .station-registry register-station 
    "Downtown Air Monitor"           ;; station-name
    "City Center, Main St"           ;; location
    {lat: 40712775, lon: -74005973}) ;; coordinates
```

#### Record Air Quality Data
```clarity
(contract-call? .pollution-ledger record-measurement 
    u1                    ;; station-id
    u35                   ;; pm25 (μg/m³)
    u45                   ;; pm10 (μg/m³)
    u400                  ;; co2 (ppm)
    u25                   ;; no2 (ppb)
    u85)                  ;; aqi (0-500 scale)
```

#### Query Historical Data
```clarity
(contract-call? .pollution-ledger get-station-measurements u1 u100) ;; station-id, count
```

## Contract Details

### Station Registry Contract
- Maintains registry of authorized monitoring stations
- Tracks station metadata (location, coordinates, operator)
- Manages station authorization and deactivation
- Provides station lookup and verification functions

### Pollution Ledger Contract
- Records immutable air quality measurements
- Maintains historical data with timestamps
- Calculates pollution trends and averages
- Provides data query and filtering capabilities

## Air Quality Parameters

### Measured Pollutants
- **PM2.5**: Fine particulate matter (μg/m³)
- **PM10**: Coarse particulate matter (μg/m³)
- **CO2**: Carbon dioxide concentration (ppm)
- **NO2**: Nitrogen dioxide levels (ppb)
- **AQI**: Air Quality Index (0-500 scale)

### AQI Scale Reference
- **0-50**: Good (Green)
- **51-100**: Moderate (Yellow)
- **101-150**: Unhealthy for Sensitive Groups (Orange)
- **151-200**: Unhealthy (Red)
- **201-300**: Very Unhealthy (Purple)
- **301-500**: Hazardous (Maroon)

## Data Integrity

### Immutable Storage
- All measurements are permanently recorded on-chain
- Cryptographic hashing ensures data integrity
- Historical records cannot be modified or deleted
- Transparent and auditable environmental data

### Quality Assurance
- Station authentication required for data submission
- Timestamp verification for chronological accuracy
- Range validation for all pollution parameters
- Duplicate measurement prevention

## Testing

Run the complete test suite:
```bash
npm test
```

Individual contract testing:
```bash
clarinet test tests/station-registry_test.ts
clarinet test tests/pollution-ledger_test.ts
```

## Environmental Impact

### Benefits
- **Transparency**: Open access to pollution data
- **Accountability**: Immutable records for environmental compliance
- **Public Health**: Real-time air quality information for communities
- **Research**: Historical data for environmental studies
- **Policy**: Evidence-based environmental decision making

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Security Considerations

- Station registration requires proper authorization
- Data validation prevents invalid measurements
- Immutable storage ensures data cannot be tampered with
- Access controls protect critical functions

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Roadmap

- [ ] IoT device integration
- [ ] Mobile app for data access
- [ ] Real-time alerting system
- [ ] Data visualization dashboard
- [ ] International air quality standards compliance
- [ ] Carbon credit tracking integration

## Contact

For questions and support, please open an issue on GitHub.

---

Built with 🌍 for a cleaner environment on Stacks blockchain
