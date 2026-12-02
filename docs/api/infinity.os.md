# infinity.os

Provides information about the operating system, the processor architecture and the memory of the system, on which the INFINITY.JS instance is being run, as well as access to environment variables.

Module: none (built-in)

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Properties:</div>

- [processorCount](#infinity.os.processorCount_property)
- [hostName](#infinity.os.hostName_property)
- [architecture](#infinity.os.architecture_property)
- [architectureName](#infinity.os.architectureName_property)
- [build](#infinity.os.build_property)
- [major](#infinity.os.major_property)
- [memoryFree](#infinity.os.memoryFree_property)
- [memoryTotal](#infinity.os.memoryTotal_property)
- [minor](#infinity.os.minor_property)
- [name](#infinity.os.name_property)
- [platform](#infinity.os.platform_property)
- [platformName](#infinity.os.platformName_property)
- [processMemory](#infinity.os.processMemory_property)
- [uptime](#infinity.os.uptime_property)

<div class="doc-toc-heading">Functions:</div>

- [environment](#infinity.os.environment_function)

<div class="doc-toc-heading">Enums:</div>

- [architectures](#infinity.os.architectures_enum)
- [platforms](#infinity.os.platforms_enum)

</div>

---

<div class="doc-heading">Properties</div>

---

## processorCount {: #infinity.os.processorCount_property .doc-property .doc-readonly}

Type: `number`

Gets the amount of logical processors on the current system.

---

## hostName {: #infinity.os.hostName_property .doc-property .doc-readonly}

Type: `string`

Gets the hostname of the current operating system.

---

## architecture {: #infinity.os.architecture_property .doc-property .doc-readonly}

Type: [`infinity.os.architectures`](#infinity.os.architectures_enum)

Gets the processor architecture identifier, which the current operating system is running on, according to [`infinity.os.architectures`](#infinity.os.architectures_enum) enums.

---

## architectureName {: #infinity.os.architectureName_property .doc-property .doc-readonly}

Type: `string`

Gets the name of the processor architecture: `'IntelX86'`, `'IntelX64'`, `'ARM32'` or `'ARM64'` (`undefined` for an unknown architecture).

---

## build {: #infinity.os.build_property .doc-property .doc-readonly}

Type: `number`

Gets the build number of the current operating system.

---

## major {: #infinity.os.major_property .doc-property .doc-readonly}

Type: `number`

Gets the major release number of the current operating system.

---

## memoryFree {: #infinity.os.memoryFree_property .doc-property .doc-readonly}

Type: `number`

Gets the physical memory in bytes that is available for new processes (Windows: available physical memory, Linux: `MemAvailable` of `/proc/meminfo`). Returns `-1` if the value cannot be determined. Since 3.10.174.

---

## memoryTotal {: #infinity.os.memoryTotal_property .doc-property .doc-readonly}

Type: `number`

Gets the total physical memory of the system in bytes (Windows: total physical memory, Linux: `MemTotal` of `/proc/meminfo`). Returns `-1` if the value cannot be determined. Since 3.10.174.

---

## minor {: #infinity.os.minor_property .doc-property .doc-readonly}

Type: `number`

Gets the minor release number of the current operating system.

---

## name {: #infinity.os.name_property .doc-property .doc-readonly}

Type: `string`

Gets the name of the current operating system.

---

## platform {: #infinity.os.platform_property .doc-property .doc-readonly}

Type: [`infinity.os.platforms`](#infinity.os.platforms_enum)

Gets the general platform identifier of the current operating system, according to [`infinity.os.platforms`](#infinity.os.platforms_enum) enums.

Example:

```typescript
if (infinity.os.platform === infinity.os.platforms.linux) {
    console.info('Running on Linux');
}
```

---

## platformName {: #infinity.os.platformName_property .doc-property .doc-readonly}

Type: `string`

Gets the name of the platform: `'Windows'`, `'MacOS'`, `'iOS'`, `'Android'`, `'WinRT'` or `'Linux'` (`undefined` for an unknown platform).

---

## processMemory {: #infinity.os.processMemory_property .doc-property .doc-readonly}

Type: `number`

Gets the memory currently used by the INFINITY.JS process in bytes (resident memory: Windows working set, Linux `VmRSS` of `/proc/self/status`). Returns `-1` if the value cannot be determined. Since 3.10.174.

---

## uptime {: #infinity.os.uptime_property .doc-property .doc-readonly}

Type: `number`

Gets the number of whole seconds since the system has been started. Returns `-1` if the value cannot be determined. Since 3.10.174.

Example:

```typescript
console.info('Memory: ' + Math.round(infinity.os.processMemory / 1048576) + ' MB used by this process, ' +
    Math.round(infinity.os.memoryFree / 1048576) + ' of ' + Math.round(infinity.os.memoryTotal / 1048576) + ' MB available');
console.info('System uptime: ' + Math.floor(infinity.os.uptime / 3600) + ' hours');
```



---

<div class="doc-heading">Functions</div>

---

## environment() {: #infinity.os.environment_function .doc-function}

Returns the value of an environment variable of the INFINITY.JS process. Since 3.10.174.

Signature:
```
environment( name: string ): string
```

Parameters:

- name: `string`
  >The name of the environment variable.


Return type: `string`

Returns an empty string if the variable is not set.

Example:

```typescript
let home = infinity.os.environment(infinity.os.platform === infinity.os.platforms.windows ? 'USERPROFILE' : 'HOME');
```



---

<div class="doc-heading">Enums</div>

---

## infinity.os.architectures {: #infinity.os.architectures_enum .doc-enum}

Values:

- intelX86: `0`
  >Stands for the x86 processor architecture family.

- intelX64: `1`
  >Stands for the x64 processor architecture family.

- arm32: `2`
  >Stands for the 32-bit ARM processor architecture family.

- arm64: `3`
  >Stands for the 64-bit ARM processor architecture family.

Example:

```typescript
let isX64 = (infinity.os.architecture === infinity.os.architectures.intelX64);
```



---

## infinity.os.platforms {: #infinity.os.platforms_enum .doc-enum}

Values:

- windows: `0`
  >Stands for the Microsoft Windows operating systems platform.

- macOS: `1`
  >Stands for the Apple macOS operating systems platform.

- iOS: `2`
  >Stands for the Apple iOS operating systems platform.

- android: `3`
  >Stands for the Google Android operating systems platform.

- winRt: `4`
  >Stands for the Microsoft Windows Runtime operating systems platform.

- linux: `5`
  >Stands for the Linux operating systems platform. Note: before version 3.10.174 this constant had the wrong value `2`, although `infinity.os.platform` returns `5` under Linux.

Example:

```typescript
let isWindows = (infinity.os.platform === infinity.os.platforms.windows);
```





