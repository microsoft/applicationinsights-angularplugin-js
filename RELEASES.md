# Releases

## 15.4.3 (December 16th, 2026)

### Changes

- Updated `@microsoft/applicationinsights-web`, `@microsoft/applicationinsights-analytics-js`, `@microsoft/applicationinsights-core-js`, and `@microsoft/applicationinsights-properties-js` to `^3.4.7`.
- Updated build, development, and sample dependencies for security fixes, including `fast-uri`, `tar`, `css-what`, `minimatch`, and `cross-spawn`.
- Removed the vulnerable `keyv` dependency from the lint toolchain.
- Updated Angular and Node.js build tooling for the October 2026 Node.js security releases.
- Clarified that the Angular plugin is not ES3 compatible and follows Angular's browser support requirements.
- Refreshed GitHub Actions and added automated notifications, reminders, and follow-up for issues awaiting author feedback.

## 15.4.2 (September 9th, 2026)

### Changes

- Updated `@microsoft/applicationinsights-web`, `@microsoft/applicationinsights-analytics-js`, `@microsoft/applicationinsights-core-js`, and `@microsoft/applicationinsights-properties-js` to `^3.4.4`.
- Prevented Application Insights telemetry timers from blocking Angular application stability and server-side hydration.
- Added hydration coverage using a real `loadAppInsights()` initialization path.
- Documented how automatic page-view tracking uses the canonical page title and how to override it with `namePrefix`.
- Upgraded the Angular build toolchain to Angular 21 while preserving support for Angular 15 and later.
- Updated audited build dependencies, including `fast-uri`, `tar`, `js-yaml`, and related transitive tooling.
- Refreshed CI actions and expanded the Node.js test matrix through Node.js 24.

## 15.4.1 (June 22nd, 2026)

### Changes

- Bump `@microsoft/applicationinsights-core-js`, `@microsoft/applicationinsights-properties-js` and `@microsoft/applicationinsights-analytics-js` dependencies from `^3.4.1` to `^3.4.2`.
- Updated the sample app `@microsoft/applicationinsights-web` dependency to `^3.4.2`.
- Resolved npm audit security advisories in the build/dev toolchain via dependency `overrides` (`webpack`, `ajv`, `webpack-dev-server`, `uuid`, `piscina`, `js-yaml`).
- Updated the CI Node.js matrix from `16, 18, 20` to `18, 20, 22` (Node 16 is end-of-life), enabling the security-patched build tooling that requires Node 18+.

## 15.4.0 (April 8th, 2026)

### Potential Breaking Changes (from @microsoft/applicationinsights-web v3.4.1)

This release bumps the Application Insights dependency from ^3.3.10 to ^3.4.1. The 3.4.x release of Application Insights includes significant changes that may affect your application. Please review the following before upgrading.

This version is NOT supported on any earlier versions of Application Insights.

#### Package Deprecation

The following packages have been merged into `@microsoft/applicationinsights-core-js` and are now deprecated. They continue to be published as backward-compatible shims (re-exporting from Core) so existing code will not break, but you should migrate to importing from `@microsoft/applicationinsights-core-js` directly:

- **`@microsoft/applicationinsights-common`** — All exports have been merged into `@microsoft/applicationinsights-core-js`. The package is now a compatibility shim. See the [Migration Guide](https://github.com/microsoft/ApplicationInsights-JS/blob/main/docs/upgrade/MergeCommonToCore.md) for details. This package will be removed in a future major release (4.0.0).
- **`@microsoft/1ds-core-js`** — All exports have been merged into `@microsoft/applicationinsights-core-js`. See the [1DS Core Migration Guide](https://github.com/microsoft/ApplicationInsights-JS/blob/main/shared/1ds-core-js/README.md) for migration steps. This package will be removed in a future major release (4.0.0).

#### Interface Changes

- The `IDistributedTraceContext` interface has been significantly expanded to include W3C trace state management capabilities, which may affect custom telemetry processors that interact with distributed tracing context.
- The `TelemetryTrace` class has been removed. The `telemetryTrace` property is now an adapter to the existing `core.getTraceCtx()` value and is marked as deprecated.
- The internal `ajaxRecord` class has been removed from `@microsoft/applicationinsights-dependencies-js` and replaced with the `IAjaxRecordData` interface.
- The `flush` method parameter was renamed from `async` to `isAsync` in the `IChannelControls` interface.

#### Significant New Features in Application Insights 3.4.1

- W3C Trace State support with new distributed tracing modes (`AI_AND_W3C_TRACE`, `W3C_TRACE`)
- OpenTelemetry integration preparation with foundational interfaces
- Enhanced cookie management with in-memory caching when cookies are disabled

For full details see the [Application Insights JS 3.4.1 release notes](https://github.com/microsoft/ApplicationInsights-JS/blob/main/RELEASES.md#341-april-7th-2026).

### Changelog

- Update to Application Insights ^3.4.1
- [#123](https://github.com/microsoft/applicationinsights-angularplugin-js/issues/123) v3.0.2 (next: ITelemetryPluginChain | ITelemetryPlugin) => void' is not assignable to type '(next: ITelemetryPlugin | ITelemetryPluginChain) => void'
- #238 Bump flatted from 3.2.9 to 3.4.2
- #240 Bump lodash in /sample/applicationinsights-angularplugin-sample
- #241 Bump lodash from 4.17.21 to 4.18.1
- #226 Fix vulnerable dependencies
- #212 Bump on-headers and compression
- Update dependency overrides to address known security vulnerabilities (tar, serialize-javascript, basic-ftp)

**Application Insights Full Changelog**: https://github.com/microsoft/ApplicationInsights-JS/compare/3.3.11...3.4.1

## 15.3.7 (Sept 24th, 2025)

### Changelog

- #210 Update to Application Insights 3.3.10

## 15.3.7 (July 18th, 2025)

### Changelog

- #208 Update to Application Insights 3.3.9
- #205 Update Components to address Component Governance issues

## 15.3.6 (March 6th, 2025)

### Changelog
- #203 [pre-release] update application insights to 3.3.6 

## 15.3.5 (Feb 4th, 2025)

### Changelog

- #200 Update to Application Insights 3.3.5
- #195 Add support scripts to enable automated nightly integration testing
- #197 Update Stale Issue action 
- #198 Update Lock Issue action

## 15.3.4 (Oct 31st, 2024) 

### Changelog

- #190 Bump cookie, socket.io and express
- #192 [pre-release] update application insights to 3.3.4

## 15.3.3 (Sep 27th, 2024) 

### Changelog

- #182 Bump serve-static and express 
- #186 Bump serve-static and express 
- #187 [pre-release] update application insights to 3.3.3 

## 15.3.2 (Sep 3rd, 2024) 

This release contains a potential type break change due to the definition of the expCfg in [IConfiguration](https://github.com/microsoft/ApplicationInsights-JS/blob/main/shared/AppInsightsCore/src/JavaScriptSDK.Interfaces/IConfiguration.ts)

### Changelog

- #180 [pre-release] update application insights to 3.3.2 

## 15.3.1 (Aug 20th, 2024) 

### Changelog

- #158 Bump webpack-dev-middleware from 5.3.3 to 5.3.4
- #166 Bump express from 4.18.2 to 4.19.2 
- #167 Bump express from 4.19.1 to 4.19.2 in /sample/applicationinsights-angularplugin-sample
- #174 Bump ws, engine.io, socket.io-adapter and puppeteer 
- #176 Bump ws, engine.io and socket.io-adapter in /sample/applicationinsights-angularplugin-sample 
- #177 [pre-release] update application insights to 3.3.1 


## 15.3.0 (July 2nd, 2024) 

### Changelog

- #172 [pre-release] update application insights to 3.3.0
  - Adds support to internally defer initialization completion of the SDK while waiting for the connectionString, instrumentationKey or endpointURL to be resolved via a Promise.
  - During this period the SDK will not send any telemetry, and it will be internally batched if the promise(s) never resolve then the telemetry will be dropped.
- 170 cleanup the sample angular application
- 171 Bump braces from 3.0.2 to 3.0.3 

### Potential breaking change (from @microsoft/applicationInsights-web v3.3.0)

This release contains a potential break change due to enhancing the definition of the [IConfiguration](https://github.com/microsoft/ApplicationInsights-JS/blob/main/shared/AppInsightsCore/src/JavaScriptSDK.Interfaces/IConfiguration.ts) to support Promise types for the connectionString, instrumentationKey and endpointURL; any extension that relies on these base interfaces will VERY likely cause TypeScript to fail with potential warnings about the types being different.

## 15.2.0 (May 6th, 2024) 

- #168 [pre-release] update application insights to 3.2.0

## 15.1.2 (Mar 21st, 2024)

Notice: 15.1.1 is deprecated
- #159 [pre-release] update application insights to 3.1.2
- #157 Bump webpack-dev-middleware from 5.3.3 to 5.3.4 in /sample/applicationinsights-angularplugin-sample
- #155 [bug] Update package_groups.json to point to right dir

## 15.1.1 (Mar 14th, 2024) (deprecated)

- #150 [pre-release] update application insights to 3.1.1 

## 15.1.0 (Feb 15th, 2024)

- #147 Update to Application Insights ^3.1.0
- #146 Fix lint problem in tests

## 15.0.2 (Feb 12th, 2024)

- #135 Update workflow angular.yml to support angular 14 release branch
- #137 [main] Update codeql-analysis.yml to add Angular 14 branch
- #126 Add Issue state reporting script
- #143 Update GitHub Status script with -dump switch
- #144 Update to Application Insights ^3.0.8

## 15.0.1 (Nov 3rd, 2023)

- #132 [pre-release] udpate application insight dependency, get ready for release

## 15.0.0 (Oct 2nd, 2023)

Match the major version of the supported Angular-JS version (which will be v14.x as the first release)

### Changelog

- #125 Update dependency for angular 15 

## 14.0.0 (Sep 26th, 2023)

Re-numbering the plugin to match the major version number of the targeted angular version used to create the plugin.

### Changelog

- #121 add optional init arg 'injector' for angular plugin 
- #57 Re-Numbering the plugin release so the major number matches the Angular release
- #119 update eslint config and correct format error

## 3.0.3 (June 8th, 2023)

Version 3.x is now being maintained / released from the [release3.x branch](https://github.com/microsoft/applicationinsights-angularplugin-js/tree/release3.x) as
[main](https://github.com/microsoft/applicationinsights-angularplugin-js/tree/main) is being updated to support [ApplicationInsights 3.x](https://github.com/microsoft/ApplicationInsights-JS/blob/main/RELEASES.md) and will have it's major version number bumped to match the major version of the supported Angular-JS version (which will be v14.x as the first release)
### Changelog

- #44 [Update to ApplicationInsights ^2.8.14 from ^2.8.12](https://github.com/microsoft/ApplicationInsights-JS/blob/master/RELEASES.md)
- Moved to release3.x branch

## 3.0.2 (Apr, 12th, 2023)

### Changelog

- #98 Repository URL pointing to stale page in another repo
- #99 Update to ApplicationInsights v2.8.12
- #96 Internal Task 17133116: Add Policheck exclusion file

## 3.0.1 (Feb 7th, 2023)

### Changelog

- #76 Types incompatibility with @microsoft/applicationinsights-web
- #75 [Task]14057227: Add Angular Plugin Sample
- #78 Add license to package.json
- #94 update to ApplicationInsights v2.8.10
- #88 Bump json5 from 2.2.1 to 2.2.3 in /sample/applicationinsights-angularplugin-sample
- #91 Bump ua-parser-js from 0.7.31 to 0.7.33 in /sample/applicationinsights-angularplugin-sample
- #93 Bump http-cache-semantics from 4.1.0 to 4.1.1 in /sample/applicationinsights-angularplugin-sample
- #89 Add code owners
- #87 Bump json5 from 1.0.1 to 1.0.2
- #85 Bump engine.io from 6.2.0 to 6.2.1 in /sample/applicationinsights-angularplugin-sample
- #84 Bump engine.io from 6.2.0 to 6.2.1
- #86 Bump decode-uri-component from 0.2.0 to 0.2.2
- #79 Add license to the package.json here as well
- #83 Bump loader-utils from 2.0.2 to 2.0.4 in /sample/applicationinsights-angularplugin-sample
- #82 Bump loader-utils from 2.0.2 to 2.0.4

## 3.0.0 (Aug 2nd, 2022)

### Changelog

- #54 Create a compatibility table for the versions of the AngularPlugin -> ApplicationInsights versions
- #55 The root package.json has the ApplicationInsights components listed as devDependencies they should be dependencies
- #62 Missing Dependency either in package.json or documentation
- #68 [Testing] Re-enable test validation during PR validation on github
- #63 Angular 14 support

## 2.9.2 (July 27th, 2022)

This will likely be the last release from the `main` branch targeting Angular 13, once `main` targets a newer version a branch will be created to support any necessary security patches.
### Changelog

- Update to [ApplicationInsights to ^2.8.5 from ~2.8.2](https://github.com/microsoft/ApplicationInsights-JS/blob/master/RELEASES.md)
- #65 Update and add legal compliance notices and license terms

## 2.9.1 (May 2nd, 2022)

### Changelog

- #59 [IE8] Support for IE8 and ES3 support was broken a while ago
* Updates to Application Insights v2.8.2
 - [#1823 [BUG] IE8 Support was broken by several components](https://github.com/microsoft/ApplicationInsights-JS/issues/1823)
 - [#47 [IE8] The _checkPrototype always fails on IE in IE8 mode](https://github.com/microsoft/DynamicProto-JS/issues/47)

## 2.9.0 (Apr 19th, 2022)

### Significant changes

This release adds support from the base SDK to

- TelemetryInitializers have been moved to `BaseCore` so they are now available as part of all Sku's and not just those using the `analytics` plugin (@microsoft/applicationinsights-analytics-js) using the `appInsights.addTelemetryInitializer(...)`
- Web Events (addEventHandler) now support "event namespaces" (similar to jQuery) to enable the removing of events by just specifying the namespace and new specific `eventOn(...)` and `eventOff(...)` API's.
- Fully unload, removing all internal event handlers (may be re-initialized) via the `appInsights.unload(...)` function.
- Dynamically add a plugin to an already initialized SDK (optionally replacing an existing) via new `appInsights.addPlugin(...)` function
- New helper to get any plugin from an initialized SDK via `appInsights.getPlugin("...identifier...")`
- Dynamically remove a plugin via the `appInsights.getPlugin("...identifier..").remove()`
- Enable / Disable any plugin (even if the plugin doesn't support disabling itself) via `appInsights.getPlugin("...identifier...").setEnabled(true/false)`
- `fetch` Ajax tracking was also been change to be on by default from this version moving forward, if you are running in an environment without `fetch` support and you are using an incompatible polyfill (that doesn't identify itself as a polyfill) or the SDK you start seeing recursive or duplicate (`fetch` and `XHR` requests) being reported you WILL need to add `disableFetchTracking` with a value of `true` to your configuration to disable this functionality.

### Changelog

* Update to Application Insights v2.8.1
 - [#1807](https://github.com/microsoft/ApplicationInsights-JS/issues/1807) [BUG] Angular project doesn't build after install latest version v.2.8.0
 - [#1810](https://github.com/microsoft/ApplicationInsights-JS/issues/1810) v2.8.0 has incompatible TypeScript 3.x type declaration
 - [#1812](https://github.com/microsoft/ApplicationInsights-JS/issues/1812) [BUG] Browser exceptions are no longer automatically tracked after 2.8.0

## 2.8.1 (Apr 19th, 2022)

### Changelog

* Update and change dependency to Application Insights ~2.7.4
* [#1807](https://github.com/microsoft/ApplicationInsights-JS/issues/1807) [BUG] Angular project doesn't build after install latest version v.2.8.0

## 2.8.0 (Feb 3rd, 2022)

### Changelog

* Update to Application Insights v2.7.3
* #28 Add support for Angular v13
  * Update to Angular v13 (from v11)

## 2.7.0 (Nov 19th, 2021)

### Changelog

* Update to Application Insights v2.7.1


## 2.6.4

### Changelog

* Update to Application Insights v2.6.5
