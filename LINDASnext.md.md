# LINDASnext - Future of LINDAS Platform

LINDASnext represents the next generation of the LINDAS platform, featuring a migration from Stardog to GraphDB EE and a new contractual structure to support the growing demands of Swiss federal linked data services.

## Migration Overview

### Current Situation
- **Contract End**: Current Stardog-based infrastructure contract ended in May 2025
- **Technology Transition**: Migration from Stardog to GraphDB EE in progress
- **Service Continuity**: All services remain operational during transition
- **Timeline**: Full migration targeted for 2026-2027

### Key Improvements

| Aspect | Current (Legacy) | LINDASnext |
|--------|------------------|------------|
| **Triplestore** | Stardog | GraphDB EE |
| **Performance** | Limited scalability | Enhanced enterprise features |
| **Architecture** | Kubernetes-based | Improved auto-scaling |
| **Management** | Manual processes | Enhanced automation |
| **Contract Structure** | Single provider model | Multi-provider ecosystem |

## New Contract Structure

### Procurement Results

Following the end of the previous contract in May 2025, new contracts have been awarded through public procurement in two lots:

#### Lot 1: Infrastructure, Migration & Operations

| Role | Organization | Services |
|------|--------------|----------|
| **Prime Contractor** | **Cognizone** | Lead infrastructure provider |
| **Subcontractors** | Liip, Ontotext | Supporting infrastructure services |

**Services Include:**
- GraphDB EE triplestore deployment and management
- Migration from Stardog to GraphDB EE
- Infrastructure operation and maintenance
- Performance optimization and scaling
- Security and access control management

#### Lot 2: Application Development

| Prime Contractor | Subcontractors | Focus Areas |
|------------------|----------------|-------------|
| **Liip** | Interactive Things, Cognizone, MetaSolutions | Core application development |
| **Zazuko** | Puzzle ICT, bit42 | Application development + opendata.swiss |
| **Adnovum** | Squirro | Application development and analytics |

**Services Include:**
- Cube Creator enhancement and maintenance
- Data pipeline development and optimization
- I14Y (Interoperability) platform development
- opendata.swiss platform implementation (Zazuko)
- Custom application development for federal offices

### Contract Execution Model

#### Mini-Tender Process
For Lot 2 (Application Development), specific work packages are assigned through **mini-tenders** - competitive processes among the three pre-selected contractors (Liip, Zazuko, and Adnovum). This ensures:

- **Quality Competition**: Ongoing competition for excellence among qualified providers
- **Cost Efficiency**: Competitive pricing for individual work packages  
- **Flexibility**: Ability to match specific expertise to project requirements
- **Risk Distribution**: Work spread across multiple proven contractors

#### Special Projects
- **opendata.swiss next development**: Handled separately from the mini-tender process, specifically assigned to Zazuko consortium

## Technical Migration

Triplestore Migration: Stardog → GraphDB EE

### Migration Process

The migration from Stardog to GraphDB EE will follow a staged approach to ensure service continuity and minimize disruption to users and partner systems. The process will include infrastructure preparation, parallel system testing, gradual data migration, and coordinated endpoint transitions. Throughout the migration, close coordination with partner organizations and satellite systems will be maintained to address compatibility requirements and ensure smooth transitions for all stakeholders.

> **⚠️ Migration Details TBC**: The migration process is currently in planning phase. Detailed timelines, technical procedures, and coordination schedules will be communicated as they are finalized.

### Satellite Systems Coordination

| Stakeholder | Role | Coordination Needs |
|-------------|------|-------------------|
| **Federal Offices** | Data publishers | Pipeline updates, new tool training |
| **Application Developers** | System integrators | API changes, testing environments |
| **End Users** | Data consumers | Service continuity, new features |
| **Technical Partners** | Infrastructure users | Migration timeline, compatibility |

### Communication Channels

- **Regular Updates**: Fortnightly meetings
- **Testing Environments**: Access to LINDASnext features

### Partner Coordination Requirements

#### For Application Developers

1. **Compatibility Testing**
   - Test applications against GraphDB EE
   - Validate SPARQL query performance
   - Check authentication flows

2. **Performance Optimization**
   - Optimize queries for new triplestore
   - Update caching strategies
   - Monitor resource usage

3. **Feature Updates**
   - Leverage new GraphDB EE capabilities
   - Update error handling

#### For Data Publishers

1. **Pipeline Updates**
   - Test existing pipelines with new infrastructure
   - Update metadata and validation
   - Train staff on new tools

2. **Data Quality**
   - Validate data integrity post-migration
   - Update documentation and schemas
   - Implement new quality checks

## Benefits and Opportunities

### Enhanced Capabilities

| Area | Improvements |
|------|-------------|
| **Performance** | Faster query processing, improved concurrent user support |
| **Scalability** | Better handling of growing data volumes |
| **Features** | Advanced analytics, improved visualization capabilities |
| **Integration** | Enhanced API capabilities, better third-party tool support |
| **Reliability** | Improved uptime, better disaster recovery |

### New Opportunities

- **Advanced Analytics**: Leveraging GraphDB EE's analytics capabilities
- **Better Integration**: Enhanced connectivity with federal IT systems
- **Cost Optimization**: More efficient resource utilization
- **Innovation Platform**: Foundation for future linked data initiatives

## Timeline and Milestones

### 2025 Milestones

- **Q2**: Contract finalization and team setup
- **Q3**: Infrastructure deployment and initial testing
- **Q4**: Partner coordination and compatibility testing

### 2026 Milestones

- **Q1**: Pilot migrations and performance validation
- **Q2**: Production migration phases begin
- **Q3**: Major application migrations completed
- **Q4**: Full production operation

### 2027 and Beyond

- **Q1**: Legacy system decommissioning
- **Ongoing**: Continuous improvement and feature development

## Support and Resources

### Technical Support

| Support Type | Contact | Availability |
|--------------|---------|--------------|
| **Migration Assistance** | support.lindas@bar.admin.ch | Business hours |
| **Technical Issues** | Platform-specific channels | 24/7 for critical issues |
| **Training** | Scheduled workshops | As needed |

### Documentation

- **Migration Guides**: Step-by-step migration procedures
- **API Documentation**: Updated endpoints and examples
- **Best Practices**: Optimization guidelines for new system
- **Troubleshooting**: Common issues and solutions

### Resources

- **Testing Environments**: Early access to LINDASnext features
- **Performance Tools**: Benchmarking and optimization utilities
- **Communication Channels**: Regular updates and community support

For ongoing updates and specific technical questions, contact the LINDAS team at support.lindas@bar.admin.ch.