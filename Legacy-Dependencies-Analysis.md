# LINDAS Ecosystem - Legacy Dependencies Analysis

## 1. Executive Summary

Analysis performed on 9 LINDAS repositories.

- **Deprecated/Legacy Packages Found**: 8
- **Packages with Version Inconsistencies**: 132
- **Potential Unused/Duplicate Dependencies**: 4

This analysis helps prioritize technical debt reduction and security improvements across the LINDAS ecosystem.

## 2. Deprecated & Legacy Packages

| Package | Repository | Location | Version | Reason | Suggested Replacement |
|---------|------------|----------|---------|--------|-----------------------|
| `lodash` | lindas-barnard59 | lindas-barnard59/packages/cli | `^4.17.21` | Prefer modular imports | lodash-es or specific methods |
| `lodash` | lindas-barnard59 | lindas-barnard59/packages/cube | `^4.17.21` | Prefer modular imports | lodash-es or specific methods |
| `lodash` | lindas-barnard59 | lindas-barnard59/packages/rdf | `^4.17.21` | Prefer modular imports | lodash-es or specific methods |
| `aws-sdk` | lindas-cube-creator | lindas-cube-creator/apis/core | `^2.1361.0` | v2 is in maintenance mode | @aws-sdk/* |
| `node-fetch` | lindas-cube-creator | lindas-cube-creator/apis/core | `^2.6.1` | Using node-fetch v2 (legacy) | node-fetch v3+ or global fetch |
| `aws-sdk` | lindas-cube-creator | lindas-cube-creator/cli | `^2.559.0` | v2 is in maintenance mode | @aws-sdk/* |
| `node-fetch` | lindas-cube-creator | lindas-cube-creator/cli | `^2.6.1` | Using node-fetch v2 (legacy) | node-fetch v3+ or global fetch |
| `lodash` | lindas-trifid | lindas-trifid/packages/core | `^4.17.21` | Prefer modular imports | lodash-es or specific methods |

## 3. Version Inconsistencies

Packages used with different versions across the ecosystem (showing top 20 most fragmented).

| Package | Versions Used |
|---------|---------------|
| `chai` | ^4.3.10, ^4.3.7, ^4.3.4, ^4.3.0, ^4.2.0, ^6.2.0 |
| `readable-stream` | ^3.0.6, ^3.6.0, 3 - 4, ^4.5.2, >=3, ^3 |
| `sinon` | ^17.0.0, ^15.0.4, ^15, ^15.2.0, ^9.0.2, ^13.0.0 |
| `@types/clownface` | ^2.0.8, ^1.0.3, ^1.2.6, ^1, ^1.5.0, ^2.0.7 |
| `rdf-validate-shacl` | ^0.6.5, ^0.6.3, ^0.4.3, ^0.4.4, ^0.4.0, ^0.5.5 |
| `@tpluscode/rdf-string` | ^1.3.4, ^1.1.2, ^0.2.29, ^0.2.21, ^0.2.24, ^1.3.3 |
| `clownface` | ^1.0.0, ^1.4.0, ^1, ^1.2.0, ^1.1.0, ^1.5.1 |
| `@types/node` | ^18, ^20.10.5, ^14.14.7, ^20.12.12, ^24.7.0 |
| `typescript` | ^5.4.5, ~4.5.0, ~5.4.2, ~5.3.3, ^5.9.3 |
| `@types/readable-stream` | ^4.0.11, ^4.0.10, ^4.0.9, ^2.3.9, ^2.3.11 |
| `get-stream` | ^6.0.1, ^7.0.1, ^8.0.1, ^6.0.0, ^5.1.0 |
| `commander` | ^11.0.0, ^6.1.0, ^4.1.1, ^7.0.0, ^14.0.0 |
| `@changesets/cli` | ^2.26.1, ^2.29.7, ^2.27.5, ^2.26.2 |
| `@tpluscode/eslint-config` | ^0.4.9, ^0.4.4, ^0.3.3, ^0.6.4 |
| `c8` | ^7.6.0, ^7.14.0, ^7.13.0, ^10.1.3 |
| `lint-staged` | ^16.1.4, ^13.2.2, ^13.1.0, ^16.2.3 |
| `is-stream` | ^3.0.0, ^3, ^2, ^2.0.0 |
| `is-graph-pointer` | ^2.1.0, ^1.3.0, ^1.2.2, ^2.2.0 |
| `nock` | ^13.1.0, ^13.2.4, ^13.1.1, ^13.3.1 |
| `sparql-http-client` | ^3.0.0, ^3.0.1, ^2.2.2, ^2.4.0 |

## 4. Potential Issues

### 4.1 Duplicate Dependencies

Packages listed in both `dependencies` and `devDependencies`:

| Package | Repository | Location |
|---------|------------|----------|
| `lindas-trifid-core` | lindas-admin-ch | root |
| `rdf-literal` | lindas-cube-creator | lindas-cube-creator/apis/core |
| `@tpluscode/rdf-ns-builders` | lindas-cube-creator | lindas-cube-creator/cli |
| `@tpluscode/sparql-builder` | lindas-cube-creator | lindas-cube-creator/cli |

### 4.2 Security Considerations

- **Eval**: Manual review recommended for any usage of `eval()` in source code
- **Unmaintained**: `aws-sdk` v2 is in maintenance mode. `request` is deprecated
- **Node.js Version**: Ensure all packages are compatible with the Node.js version in use
- **Outdated Dependencies**: Run `npm audit` regularly across all repositories

## 5. Recommendations

### 5.1 High Priority (Security & Maintenance)

1. **Upgrade `aws-sdk` v2 → v3**: 
   - Affected: `lindas-cube-creator` (core API and CLI)
   - Migration to `@aws-sdk/client-s3` provides better performance and smaller bundle sizes
   - Timeline: Q1 2025

2. **Upgrade `node-fetch` v2 → v3**:
   - Several repositories are using v2
   - Alternative: Use Node.js built-in `fetch` (Node 18+)
   - Benefits: ESM support, better performance

3. **Remove Duplicate Dependencies**:
   - Clean up packages listed in both `dependencies` and `devDependencies`
   - This prevents version conflicts and reduces confusion

### 5.2 Medium Priority (Version Alignment)

4. **Standardize Common Package Versions**:
   - Align versions of:
     - `sparql-http-client`: Migrate all to v3.x
     - `typescript`: Plan TypeScript 5.x migration across all repos
     - `@opentelemetry/*`: Align on latest compatible versions
     - `chai`, `sinon`, `mocha`: Standardize testing framework versions

5. **Update RDF Libraries**:
   - `clownface`: Consider upgrading from v1.x to v2.x where possible
   - `rdf-validate-shacl`: Align on latest stable version
   - Benefits: Better performance, bug fixes, new features

### 5.3 Low Priority (Code Quality)

6. **Replace `lodash` with Modular Imports**:
   - Instead of: `import _ from 'lodash'`
   - Use: `import { map, filter } from 'lodash-es'`
   - Benefits: Smaller bundle sizes, better tree-shaking

7. **Create Shared Dependency Catalog**:
   - Document approved versions for common packages
   - Use workspace protocol in monorepos
   - Implement automated dependency update workflows

## 6. Migration Strategy

### Phase 1: Security Critical (Immediate)
- [ ] Audit all `aws-sdk` v2 usage
- [ ] Create migration plan for `@aws-sdk/*` v3
- [ ] Test cube-creator API and CLI with new SDK

### Phase 2: Version Alignment (1-2 months)
- [ ] Create shared `package.json` with common dependency versions
- [ ] Update `sparql-http-client` to v3.x across all repos
- [ ] Standardize OpenTelemetry versions
- [ ] Align TypeScript versions

### Phase 3: Code Quality (3-6 months)
- [ ] Refactor `lodash` imports to modular style
- [ ] Remove duplicate dependencies
- [ ] Update testing frameworks to latest stable versions
- [ ] Document dependency guidelines

## 7. Impact Assessment

### High Impact Changes

| Change | Affected Repos | Estimated Effort | Risk Level |
|--------|---------------|------------------|------------|
| AWS SDK v2 → v3 | cube-creator | 2-3 days | Medium |
| node-fetch v2 → v3 | multiple | 1-2 days | Low |
| sparql-http-client v3 | all repos | 3-5 days | Medium |

### Medium Impact Changes

| Change | Affected Repos | Estimated Effort | Risk Level |
|--------|---------------|------------------|------------|
| TypeScript 5 migration | all repos | 5-10 days | Medium |
| OpenTelemetry alignment | trifid, barnard59, cube-creator | 2-3 days | Low |
| Testing framework updates | monorepos | 3-5 days | Low |

## 8. Monitoring & Maintenance

### Automated Checks

1. **Set up Dependabot or Renovate**:
   - Automatic PR creation for dependency updates
   - Security vulnerability alerts
   - Version grouping for coordinated updates

2. **Regular Audits**:
   - Run `npm audit` weekly in CI/CD
   - Review and address HIGH/CRITICAL vulnerabilities within 48 hours
   - Track MEDIUM vulnerabilities for quarterly review

3. **Version Tracking**:
   - Maintain a dashboard of package versions across repos
   - Alert on version drift beyond acceptable thresholds
   - Document breaking changes in CHANGELOG.md

### Documentation

- **Dependency Guidelines**: Create a document outlining:
  - Approved package versions
  - Update procedures
  - Testing requirements before upgrades
  - Rollback procedures

- **Change Log**: Maintain detailed logs of:
  - Dependency updates
  - Reasons for version choices
  - Known issues and workarounds

## 9. Additional Resources

### Tools for Dependency Management

- **npm-check-updates**: `npx npm-check-updates -u`
- **depcheck**: Find unused dependencies
- **bundle-phobia**: Check package sizes
- **synp**: Convert between package-lock.json and yarn.lock

### External References

- [npm Security Best Practices](https://docs.npmjs.com/security-best-practices)
- [AWS SDK v3 Migration Guide](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/migrating-to-v3.html)
- [Node.js Security Best Practices](https://nodejs.org/en/docs/guides/security/)

---

**Related Documentation:**
- [[Ecosystem-Dependencies-Overview]] - Main overview and statistics
- [[Inter-Component-Dependencies]] - Internal component relationships
- [[External-NPM-Dependencies]] - External package hierarchy