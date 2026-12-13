# Design for ARM support in mockcpp

[中文版](ArmSupporting_zh.md)

## 1. Problem analysis

### 1.1 Testing requirements

We cannot mock C functions with mockpp in our ARM test environment. The proposed port of mockcpp covers ARM32 (A32 and Thumb-2) and AArch64. Tests can continue to use `MOCKER(function)` to set up a mock, `verify()` to check expectations and `reset()` to restore the original function. Production code needs no changes.

For example, a test might stub `socket` to simulate a failure to create a socket. The network module that calls `socket` lives in a shared library. If the stub intercepts only calls from the test executable, the network module still calls the system function and the test misses the error path.

### 1.2 Why the current implementation fails on ARM

mockcpp intercepts C++ virtual calls through the vtable. For C functions, the default API hook saves the first bytes of the function and replaces them with a jump to the stub. Reset restores the saved bytes.

| Problem | Cause and effect |
| --- | --- |
| Wrong instruction set | mockcpp selects an x86 or x64 jump template by word size, so it emits x86 instructions even on ARM. On ARM32, bit 0 of a function pointer can indicate Thumb state. Using that pointer as the write address shifts the patch by one byte. |
| Overwriting adjacent code | A jump and its target address can take up more space than the function itself. A 16-byte patch on an 8-byte function would overwrite the start of the next function. |
| Missed calls from shared libraries | In a non-PIE executable, an imported function pointer may refer to the executable's procedure linkage table (PLT). A shared library can call the function directly, bypassing that PLT. Looking up a glibc function by name alone can also select the wrong symbol version. |
| Failed installation or reset | On Unix, the page protection request can include an extra page. If that page is unmapped, the request fails. Even after a successful write, the processor may execute stale instructions until the instruction cache is synchronized. |
| Misinterpreted member-function pointers | mockcpp stores offsets in `int` and reads the virtual flag from the low bit of the function field. The GNU ARM ABI puts the flag in the low bit of the `this` adjustment. The current decoder can select the wrong vtable slot or base offset under multiple inheritance. |

## 2. Proposed approach

### 2.1 Options

| Approach | Coverage and limitations |
| --- | --- |
| Wrap calls in source code | With `MOCKCPP_USE_MOCKABLE`, macros forward calls to the mock. This requires editing call sites, which rules out calls inside a prebuilt library. |
| Patch the executable's PLT entry | Intercepts calls through that entry. Direct calls within the library bypass the stub. |
| Patch the function entry | Intercepts calls from both the executable and the library if they reach the same implementation. The jump must match the instruction set and fit within the function. |

To cover calls inside shared libraries, use the third approach. Keep the address supplied by the test as the lookup key for the mock. Determine the write address when generating the jump. On ARM32, clear the Thumb bit. On AArch64, check whether the address points to a PLT entry and, if so, locate the function in its shared library.

If the lookup fails or the jump is too large and no trampoline is available, patch the executable's PLT entry. Only calls through that entry will reach the stub.

### 2.2 Scope

- ARM32 and AArch64 both support direct function hooks. Resolving PLT entries to library functions requires little-endian AArch64 Linux with glibc and a resolver linked into the non-PIE main executable.
- Inlined calls bypass the function entry. For direct hooks and PLT fallback, the caller must ensure there is room for the jump and any embedded address.
- The test process needs permission to change code page protections. Other threads must avoid calling the target during installation and reset, when instructions may be partially written.

## 3. Detailed design

### 3.1 Registering a mock and finding the patch address

`HookMockObject` looks up a mock by the original function address. On first registration, `ApiHookKey` owns the `ApiHook` and stub holder. `JmpOnlyApiHook` patches the function entry. Subsequent registrations at the same address reuse the mock.

`JmpCode(from, to)` generates a jump from the original function to the stub. The caller obtains the write address from `getPatchAddress()` and the jump bytes and length from `getCodeData()` and `getCodeSize()`. Backup, installation and restoration must all cover the same byte range.

### 3.2 Jump instructions

In `JmpCodeArch.h`, check the compiler's ARM architecture macros first to select `JmpCodeARM.h` or `JmpCodeAArch64.h`, then handle x86 and x64. Copy the target address into the template with `memcpy` to avoid unaligned integer stores.

On ARM32, bit 0 of the original function pointer selects A32 (0) or Thumb-2 (1). Clear it before checking entry alignment. Keep the low bit of the stub pointer so the processor enters the correct instruction set.

On AArch64, prefer a single `B` instruction. Calculate the displacement by subtracting the actual write address from the stub address.

| Instruction set and condition | Bytes | Layout |
| --- | ---: | --- |
| A32 | 8 | `LDR PC` reads the target address 4 bytes past the entry. |
| Thumb-2, word-aligned entry | 8 | `LDR.W PC` reads the target address 4 bytes past the entry. |
| Thumb-2, entry 2 bytes past a word boundary | 10 | A 2-byte `NOP` after `LDR.W PC` puts the target address on a word boundary at offset 6. |
| AArch64, displacement divisible by 4 from −128 MiB through +128 MiB − 4 bytes | 4 | Divide the displacement by 4 and encode it in the signed 26-bit immediate of `B`. |
| AArch64, all other cases | 16 | `LDR X16` loads the 64-bit target address stored after the two instructions. `BR X16` jumps to it. |

### 3.3 Resolving shared library functions on AArch64

A new `AArch64PltResolver` will locate functions in shared libraries. It will give `JmpCode` the patch address, available byte count, library handle and PLT address to use if resolution fails or the function is too short.

1. Use `dladdr1` to check that the supplied address matches the start of a symbol. Treat it as a canonical PLT entry if the executable's function symbol is undefined, has a nonzero value and has global or weak binding. Use the supplied address directly for ordinary functions.
2. Read the function name from the ELF dynamic symbol and string tables. Use the symbol index to look up `DT_VERSYM`. If the import specifies a version, find its name in `DT_VERNEED`. Check address ranges, offset overflow, record counts and string termination. Use the PLT entry if the version information is invalid or ambiguous.
3. Search the `RTLD_NEXT` scope with `dlsym` for unversioned imports and `dlvsym` for versioned imports. The result must point to the start of a function in another module. Its memory must be readable and executable, and its symbol size must be nonzero.
4. Use `dlopen(RTLD_NOLOAD | RTLD_LAZY)` to keep the library loaded while the hook is active. Repeat the lookup using that handle. If the addresses differ, release the handle and use the PLT entry.

Declare `CMAKE_DL_LIBS` as a public link dependency of `mockcpp` in CMake. When linking directly against `libmockcpp.a` on Linux/AArch64 with glibc older than 2.34, add `-ldl` after the archive.

### 3.4 AArch64 landing instructions and trampolines

If the library function or fallback PLT entry starts with a Branch Target Identification (BTI) instruction, leave it in place and start writing at the next instruction. Deduct 4 bytes from the space available in the function. If the library function starts with `PACIASP` or `PACIBSP`, patch the executable's PLT entry instead. These instructions sign the return address, which an ordinary stub cannot authenticate.

At a resolved library function, the jump must fit both the function bounds and the readable, executable memory range. If the stub is out of direct branch range and the entry has room for 4 bytes but fewer than 16, use a trampoline.

1. Request a page near the function and check that the actual address is within range of a `B` instruction.
2. Write a jump to the stub on that page, synchronize the instruction cache and set the page permissions to read and execute (RX).
3. Write a single `B` instruction at the function entry to branch to the trampoline.

Use the executable's PLT entry if fewer than 4 bytes are available or if trampoline allocation or initialization fails.

### 3.5 Installing and removing hooks

`JmpOnlyApiHook` saves the original bytes before calling `CodeModifier` to write the jump. On Unix, only pages touched by the write get read, write and execute permissions (RWX). They retain those permissions after the write. Synchronize the instruction cache on both installation and restoration using `__builtin___clear_cache` with GCC or Clang and `FlushInstructionCache` on Windows.

If the Unix write fails, report the failed hook and release the backup, unused trampoline and library reference. If the `ApiHook` constructor throws, `ApiHookKey` releases the stub holder.

`GlobalMockObject::reset()` clears the registered mocks. The `ApiHookKey` destructor restores the function entry before releasing the stub holder. Calling `verify()` also triggers a reset after checking expectations.

Release the library reference after successful restoration. If restoration fails, the entry may still point to the trampoline, so retain both the library reference and the trampoline. Even after a successful reset, another thread may have fetched the old branch. Since mockcpp cannot tell when that thread has finished executing it, each trampoline that has been used must stay mapped until process exit. Repeated use of trampolines increases memory consumption.

### 3.6 GNU ARM member-function pointers

In `GnuMethodInfoReader`, use `ptrdiff_t` for the vtable byte offset `index` and the `this` adjustment field `delta`.

- If bit 0 of `delta` is clear, return the nonvirtual method address with the Thumb bit intact.
- If bit 0 is set, the virtual method's vtable slot is `index / sizeof(void*)`. Subtract 1 from `delta` and divide by 2 to get the `this` adjustment in bytes. The base-subobject index is `((delta - 1) / 2) / sizeof(void*)`.

## 4. Test strategy

### 4.1 Unit and regression tests

Run the full Linux unit suite on x86_64, ARM32 A32, ARM32 Thumb-2 and AArch64. Use separate ARM32 build directories for `-marm` and `-mthumb`. On native systems, run `bash build.sh` from the repository root. Under QEMU, make sure the test runner can launch child processes for the target architecture. Repeat installation and reset on ARM hardware to check instruction cache synchronization.

| Test | Procedure and expected results |
| --- | --- |
| Mocking and restoring C functions | Call the function with the same arguments before, during and after mocking. Expect the configured return value while mocked and the original result after reset. Test restoration through `reset()` and `verify()` separately. Assign different results to two functions with the same signature and check each one. |
| ARM32 jumps | Test A32 and both Thumb-2 entry alignments. Check the patch length, the instruction set used at the destination and calls to neighboring functions. |
| AArch64 jumps | Test forward and backward branches at both displacement limits. Offsets just outside the range or not divisible by 4 must select the 16-byte sequence. For misaligned offsets, inspect only the encoding. |
| Code page boundaries | A 1-byte write within a page must succeed when the next page is unmapped. Simulate a Unix page protection failure. Expect an installation error and intact original instructions. |
| C++ member-function pointers | Use multiple inheritance to check the vtable slots and `this` adjustments for two bases. Passing a virtual method to a nonvirtual method API or vice versa must report an error. |

### 4.2 AArch64 cross-library tests

Build a non-PIE test executable on little-endian AArch64 Linux with glibc. Link the test library with `-Bsymbolic-functions`. Check that the executable's PLT entry and the function in the library have distinct addresses, then test both lazy binding (`-z lazy`) and eager binding (`-z now`). Check calls from both the executable and the library in each case.

| Scenario | Expected results |
| --- | --- |
| Ordinary functions and functions starting with BTI | Both callers reach the stub. The BTI instruction stays intact. Both callers reach the original function after reset. |
| Short function requiring a trampoline | Place another function immediately after an 8-byte function and put the stub outside direct branch range. Both callers reach the stub. The adjacent function works throughout the test. |
| PACIASP or PACIBSP at entry, or failed trampoline allocation | The executable calls the stub through the PLT. Direct calls within the library reach the original function. After reset, the executable also calls the original function. |
| Versioned system APIs | Call `socket`, `listen`, `pthread_rwlock_rdlock` and `pthread_rwlock_destroy` from the library. Each must return its configured value while mocked and its original result after reset. |
| Invalid symbol version tables | Test out-of-range offsets, missing records and duplicate records separately. Expect the hook to use the executable's PLT entry and leave other versions of the function intact. |

All applicable tests must pass on each platform, including the existing x86_64 regression suite.
