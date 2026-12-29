## 0.1.10 (29-12-2026):

Minor optimization: use `SetUnsafe` for annotations collection (`ImmutableArrayDictionary`) if we can guarantee ownership.

## 0.1.9 (26-08-2025):

Minor optimisation: pre-create a bigger ImmutableArrayDictionary for spans.

## 0.1.8 (12-12-2024): 

Bump NuGet deps versions

## 0.1.7 (13-01-2022):

Optimize GUID creation in .Net 6. Optimize GUID creation in Windows.

## 0.1.6 (06-12-2021):

Added `net6.0` target.

## 0.1.4 (21-09-2021):

Updated `EnvironmentInfo.Application` from `vostok.commons.environment` module.

## 0.1.3 (20-07-2021):

Optimize GUID creation on Linux

## 0.1.2 (16-04-2021):

Transform ParentSpanId = Guid.Empty into null. 

## 0.1.1 (06-04-2020):

Local hostname can be configured using 'VOSTOK_LOCAL_HOSTNAME' environment variables.

## 0.1.0 (23-03-2019): 

Initial prerelease.
