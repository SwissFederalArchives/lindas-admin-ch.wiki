> **📢 Important Update**: LINDAS is undergoing a major infrastructure migration to LINDASnext. The current Stardog-based system is being replaced with GraphDB EE. New contracts have been awarded in two lots for the period 2025-2034: **Lot 1** (Infrastructure) to **Cognizone** and **Lot 2** (Application Development) to **Liip**, **Zazuko**, and **Adnovum** with their respective partners. Services remain operational during transition. See **[LINDASnext](LINDASnext)** for details.

# Data Integration into LINDAS

## Overview

This document provides a comprehensive checklist and decision tree approach for integrating new datasets into LINDAS using Cube Creator, with the goal of publication on visualize.admin.ch.

### 🔗 Key Resources

- **[Cube Creator Handbook](https://github.com/zazuko/cube-creator/wiki)**: Complete guidance for using Cube Creator
- **[CSV Preparation Guide](https://github.com/zazuko/cube-creator/wiki/CSV-Preparation)**: Detailed formatting requirements
- **[Cube Creator Formats](https://github.com/zazuko/cube-creator/wiki/CSV-Preparation#formats)**: Supported data formats

---

## 🔄 Integration Decision Tree

### Main Flow

```mermaid
flowchart TD
    A[Start Integration Process] --> B{Data Owner Defined<br/>Target Datasets?}
    
    B -->|Yes| C[Proceed to Frequency Check]
    B -->|No| B1[❌ Define datasets first<br/>before proceeding]
    B1 --> END1[Process Blocked]
    
    C --> D{Update Frequency?}
    D -->|More than yearly| D1[⚠️ Automatic interface needed<br/>Cube Creator unsuitable]
    D -->|Yearly or less| E{Data Externally<br/>Managed?}
    D1 --> END2[Consider Alternative Integration]
    
    E -->|Yes| E1[📝 Document external source<br/>and contact person]
    E -->|No| F[Continue to Format Check]
    E1 --> F
    
    F --> G{CSV Flat Table<br/>Available?}
    G -->|No| G1[❌ Convert to CSV<br/>flat table first]
    G -->|Yes| H{Meets Cube Creator<br/>Format Requirements?}
    G1 --> END3[Format Conversion Required]
    
    H -->|No| H1[📋 Review CSV Preparation Guide]
    H -->|Yes| I[Define Column Structure]
    H1 --> I
    
    I --> J[Continue to Language Check]
    J --> K{Available in<br/>DE, FR, IT, EN?}
    K -->|No| K1[⚠️ Limited language display]
    K -->|Yes| L[Proceed to Content Analysis]
    K1 --> L
    
    L --> M{Codes/Abbreviations<br/>Present?}
    M -->|Yes| M1[📝 Document code management<br/>and nomenclature]
    M -->|No| N{Geo-references<br/>Present?}
    M1 --> N
    
    N -->|Yes| N1[📍 Specify geo-format<br/>Check transformation needs]
    N -->|No| O{Metadata<br/>Available?}
    N1 --> O
    
    O -->|No| O1[❌ Critical: Metadata required<br/>for dataset and dimensions]
    O -->|Yes| P{Data Masking<br/>Required?}
    O1 --> END4[Metadata Creation Required]
    
    P -->|Yes| P1[🔒 Implement masking<br/>before integration]
    P -->|No| SUCCESS[✅ Ready for Integration]
    P1 --> SUCCESS
    
    style SUCCESS fill:#d4edda,stroke:#28a745,stroke-width:3px
    style END1 fill:#f8d7da,stroke:#dc3545,stroke-width:2px
    style END2 fill:#f8d7da,stroke:#dc3545,stroke-width:2px
    style END3 fill:#f8d7da,stroke:#dc3545,stroke-width:2px
    style END4 fill:#f8d7da,stroke:#dc3545,stroke-width:2px
```

### Data Format Validation Subprocess

```mermaid
flowchart TD
    A[Data Format Check] --> B{File Format}
    
    B -->|CSV| C{Flat Table Structure?}
    B -->|Excel/Other| B1[❌ Convert to CSV]
    B1 --> B2[Use appropriate tools<br/>to flatten data]
    B2 --> C
    
    C -->|No| C1[❌ Restructure as<br/>flat table]
    C -->|Yes| D{Headers Present<br/>and Clean?}
    C1 --> D
    
    D -->|No| D1[🔧 Clean headers<br/>Remove special characters]
    D -->|Yes| E{Consistent Data Types<br/>per Column?}
    D1 --> E
    
    E -->|No| E1[🔧 Standardize<br/>data types]
    E -->|Yes| F{Missing Values<br/>Handled?}
    E1 --> F
    
    F -->|No| F1[🔧 Address missing values<br/>Use appropriate indicators]
    F -->|Yes| G{Special Characters<br/>Properly Encoded?}
    F1 --> G
    
    G -->|No| G1[🔧 Fix encoding<br/>Use UTF-8]
    G -->|Yes| SUCCESS[✅ Format Valid]
    G1 --> SUCCESS
    
    style SUCCESS fill:#d4edda,stroke:#28a745,stroke-width:3px
```

### Geo-Reference Handling

```mermaid
flowchart TD
    A[Geo-Reference Detected] --> B{Geo-Reference Type}
    
    B -->|Coordinates| C{Coordinate System}
    B -->|Administrative Units| D{Unit Type}
    B -->|Postal Codes| E{Coverage Area}
    
    C -->|WGS84| C1[✅ Standard format<br/>No transformation needed]
    C -->|Swiss Grid| C2[🔧 Transform to WGS84<br/>if required]
    C -->|Other| C3[🔧 Identify system<br/>Plan transformation]
    
    D -->|Municipality| D1[✅ Use Swisstopo<br/>municipality shapes]
    D -->|Canton| D2[✅ Use Swisstopo<br/>canton shapes]
    D -->|Custom| D3[📝 Define custom<br/>shape requirements]
    
    E -->|Switzerland| E1[✅ Standard postal codes]
    E -->|International| E2[📝 Verify coverage<br/>and format]
    
    C1 --> F[Continue Processing]
    C2 --> F
    C3 --> F
    D1 --> F
    D2 --> F
    D3 --> F
    E1 --> F
    E2 --> F
    
    style F fill:#d4edda,stroke:#28a745,stroke-width:3px
```

---

## 📋 Detailed Checklist

### 1. Initial Assessment

#### 1.1 Data Ownership and Definition
- [ ] **Dataset Definition**: Has the data owner clearly defined which datasets should be made available on Visualize?
  - ✅ **Yes**: Proceed to next step
  - ❌ **No**: Dataset definition required before technical integration

#### 1.2 Update Frequency Analysis
- [ ] **Update Schedule**: How often are the data updated?
  - Input: `_________________`
  - ⚠️ **Warning**: If updated more than once per year, automatic interface likely needed (Cube Creator unsuitable)

#### 1.3 External Data Management
- [ ] **External Management**: Are data collected and managed externally?
  - ✅ **Yes**: Document external source and contact person
    - Source: `_________________`
    - Contact: `_________________`
  - ❌ **No**: Continue to format check

### 2. Data Format Requirements

#### 2.1 Base Format Validation
- [ ] **CSV Flat Table**: Are data available as flat table in CSV format?
  - ✅ **Yes**: Proceed to format validation
  - ❌ **No**: Convert to CSV flat table format required

#### 2.2 Cube Creator Compliance
- [ ] **Format Compliance**: Does data format meet [Cube Creator requirements](https://github.com/zazuko/cube-creator/wiki/CSV-Preparation)?
  - ✅ **Yes**: Continue to column analysis
  - ❌ **No**: Review and adjust format according to guidelines

#### 2.3 Column Structure Definition
- [ ] **Unique Identifier**: Define unique identifier column
  - Identifier: `_________________`
- [ ] **Visualization Columns**: Select columns for display in Visualize
  - Columns: `_________________`
- [ ] **Key Dimensions**: Identify dataset-describing columns
  - Key Dimensions: `_________________`
- [ ] **Measure Dimensions**: Identify measurement data columns
  - Measure Dimensions: `_________________`

### 3. Multilingual Support

#### 3.1 Language Availability
- [ ] **Language Coverage**: Is dataset available in DE, FR, IT, and EN?
  - ✅ **Yes**: Full multilingual support
  - ❌ **No**: Limited display in available languages only
    - Available languages: `_________________`

### 4. Data Content Analysis

#### 4.1 Codes and Abbreviations
- [ ] **Codes Present**: Are there codes/abbreviations in the dataset?
  - ✅ **Yes**: Document code management approach
    - Management system: `_________________`
    - International nomenclature: `_________________`
  - ❌ **No**: Continue to geo-reference check

#### 4.2 Geographic References
- [ ] **Geo-References**: Are there geographic references in the dataset?
  - ✅ **Yes**: Specify format and transformation requirements
    - Format: `_________________`
    - Transformation needed: `_________________`
    - 📍 **Note**: Geographic shapes (municipalities, cantons) provided by Swisstopo
  - ❌ **No**: Continue to metadata check

### 5. Metadata Requirements

#### 5.1 Metadata Availability
- [ ] **Metadata Present**: Are metadata available for the dataset?
  - ✅ **Yes**: Verify completeness for dataset and dimensions
  - ❌ **No**: ⚠️ **Critical**: Metadata mandatory for Cube Creator integration
    - Required: Dataset-level and dimension-level metadata

### 6. Data Privacy and Security

#### 6.1 Data Masking Requirements
- [ ] **Sensitive Data**: Are there columns/values requiring masking?
  - ✅ **Yes**: Implement masking before integration
    - Columns to mask: `_________________`
    - Masking method: `_________________`
  - ❌ **No**: Proceed to integration

---

## 🎯 Integration Readiness Summary

### Prerequisites Checklist
- [ ] Dataset definition completed
- [ ] Update frequency compatible with Cube Creator
- [ ] CSV flat table format available
- [ ] Cube Creator format requirements met
- [ ] Column structure defined
- [ ] Language requirements addressed
- [ ] Codes and geo-references documented
- [ ] Complete metadata available
- [ ] Data privacy requirements met

### Next Steps
1. **Technical Setup**: Configure Cube Creator environment
2. **Data Import**: Import validated CSV data
3. **Metadata Configuration**: Set up dataset and dimension metadata
4. **Quality Assurance**: Validate data transformation
5. **Publication**: Deploy to visualize.admin.ch

---

## 🆘 Troubleshooting Common Issues

### Format Issues
- **Problem**: Data not in flat table structure
- **Solution**: Reshape data using appropriate tools (Excel, R, Python)

### Encoding Problems
- **Problem**: Special characters not displaying correctly
- **Solution**: Ensure UTF-8 encoding throughout pipeline

### Missing Metadata
- **Problem**: Insufficient metadata for dimensions
- **Solution**: Work with data owner to create comprehensive metadata

### Geo-Reference Conflicts
- **Problem**: Incompatible coordinate systems
- **Solution**: Transform coordinates using appropriate GIS tools

---
