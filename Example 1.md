We have included a few test binaries along with the Binee repository. These are located in the `tests` folder in the Binee project root. This example will cover the basic functionality of Binee. All examples leverage the Docker container included with the project and outlined in the Setup section.

## Basic Functionality
Running Binee with no options aside from the file name will only print function calls:
```
root@b5a411b1b3da:~/go/src/binee# ./binee tests/ConsoleApplication1_x86.exe 
[1] 0x200250b0: F GetSystemTimeAsFileTime(lpSystemTimeAsFileTime = 0xb7feffe0) = 0xb7feffe0
[1] 0x2001eb40: P GetCurrentThreadId() = 0x0
[1] 0x2002c8d0: P GetCurrentProcessId() = 0x2001
[1] 0x203e9f30: P GetCurrentProcessId() = 0x2001
[1] 0x2001eb50: F QueryPerformanceCounter(lpPerformanceCount = 0xb7feffd8) = 0x1
[1] 0x20025500: F IsProcessorFeaturePresent(ProcessorFeature = 0xa) = 0x1
[1] 0x20dc4570: F _initterm_e(PVFV = 0x4020d8, PVFV = 0x4020e4) = 0x0
[1] 0x20dc4970: F _initterm(PVPV = 0x4020cc, PVPV = 0x4020d4) = 0x0
[1] 0x20dd3980: F __p___argv() = 0x7ffe000a
[1] 0x20dce6f0: F __p___argc() = 0x7ffe0000
[1] 0x20dd3c50: F _get_initial_narrow_environment() = 0x7ffe0000
[1] 0x20dc10a0: P __acrt_iob_func() = 0x5d2ceba0
[1] 0x20dd0710: F __stdio_common_vfprintf(stream = 0x0, format = 'GENERIC_READ = 0x%llx\n', p0 = 0x80000000) = 0x403380
[1] 0x20dc10a0: P __acrt_iob_func() = 0x403380
[1] 0x20dd0710: F __stdio_common_vfprintf(stream = 0x0, format = 'GENERIC_WRITE = 0x%llx\n', p0 = 0x40000000) = 0x403380
[1] 0x20dc10a0: P __acrt_iob_func() = 0x403380
[1] 0x20dd0710: F __stdio_common_vfprintf(stream = 0x0, format = 'INVALID_HANDLE = 0x%llx\n', p0 = 0xffffffff) = 0x403380
[1] 0x20dc10a0: P __acrt_iob_func() = 0x1
[1] 0x20dd0710: F __stdio_common_vfprintf(stream = 0x0, format = 'CREATE_ALWAYS = 0x%x\n', p0 = 0x2) = 0x403380
[1] 0x20dc10a0: P __acrt_iob_func() = 0x403380
[1] 0x20dd0710: F __stdio_common_vfprintf(stream = 0x0, format = 'FILE_ATTRIBUTE_NORMAL = 0x%x\n', p0 = 0x80) = 0x403380
[1] 0x20dc10a0: P __acrt_iob_func() = 0x403380
[1] 0x20dd0710: F __stdio_common_vfprintf(stream = 0x0, format = 'ERROR_SUCCESS = 0x%x\n', p0 = 0x0) = 0x403380
[1] 0x2002cb80: F CreateFileA(lpFileName = 'malfile.exe', dwDesiredAccess = 0xc0000000, dwShareMode = 0x0, lpSecurityAttributes = 0x0, dwCreationDisposition = 0x2, dwFlagsAndAttributes = 0x80, hTemplateFile = 0x0) = 0xa00007b6
[1] 0x20084fbe: F VerSetConditionMask() = 0xa00007b6
[1] 0x20dc10a0: P __acrt_iob_func() = 0xa00007b6
[1] 0x20dd0710: F __stdio_common_vfprintf(stream = 0x0, format = 'out = 0x%x\n', p0 = 0xa00007b6) = 0x403380
[1] 0x20084fbe: F VerSetConditionMask() = 0x403380
[1] 0x20dc10a0: P __acrt_iob_func() = 0x403380
[1] 0x20dd0710: F __stdio_common_vfprintf(stream = 0x0, format = 'out = 0x%x\n', p0 = 0x403380) = 0x403380
[1] 0x20084fbe: F VerSetConditionMask() = 0x403380
[1] 0x20dc10a0: P __acrt_iob_func() = 0x403380
[1] 0x20dd0710: F __stdio_common_vfprintf(stream = 0x0, format = 'out = 0x%x\n', p0 = 0x403380) = 0x403380
[1] 0x21bc0780: P memset(dest = 0xb7feff1c, char = 0x0, count = 0x58) = 0xb7feff1c
[1] 0x2002d000: F WriteFile(hFile = 0xa00007b6, lpBuffer = 0xb7feff10, nNumberOfBytesToWrite = 0xb, lpNumberOfBytesWritten = 0xb7feff0c, lpOverlapped = 0x0) = 0xb
[1] 0x20025500: F IsProcessorFeaturePresent(ProcessorFeature = 0x17) = 0x1
[1] 0x20028ef0: F SetUnhandledExceptionFilter(lpTopLevelExceptionFilter = 0x0) = 0x4
[1] 0x20040950: F UnhandledExceptionFilter(ExceptionInfo = 0x402100) = 0x1
[1] 0x2002c8c0: P GetCurrentProcess() = 0x1
[1] 0x203edcb0: P GetCurrentProcess() = 0x1
[1] 0x20029690: F TerminateProcess(hProcess = 0xffffffff, uExitCode = 0xc0000409) = 0xffffffff
```
The format can be read as follows:
`[Thread #] <address of call>: <Full/Partial hook (F/P)> <FunctionName>(arg1 = value1...) = <return value>`

Do note that due to the nature of how we are hooking function calls, functions that are fully hooked show the proper return value. For unhooked or partial hooks, the return value is a lagging indicator and may show up in a later function call return value place.

Any `Function Name` with `**` around it indicates an unhooked function, and may need to be added to Binee's hook system.

## Verbose Mode [-v]
Binee can also print every instruction (including function calls as outlined above) during its emulation.
```
[1] 0x0040142d: call 0x3f4
[1] 0x00401821: mov ecx, dword ptr [0x403000]
[1] 0x00401827: push esi
[1] 0x00401828: push edi
[1] 0x00401829: mov edi, 0xbb40e64e
[1] 0x0040182e: mov esi, 0xffff0000
[1] 0x00401833: cmp ecx, edi
[1] 0x00401835: je 6
[1] 0x0040183b: call 0xffffff97
[1] 0x004017d2: push ebp
[1] 0x004017d3: mov ebp, esp
[1] 0x004017d5: sub esp, 0x14
[1] 0x004017d8: and dword ptr [ebp - 0xc], 0
[1] 0x004017dc: lea eax, [ebp - 0xc]
[1] 0x004017df: and dword ptr [ebp - 8], 0
[1] 0x004017e3: push eax
[1] 0x004017e4: call dword ptr [0x402014]
[1] 0x2190c0b0: F GetSystemTimeAsFileTime(lpSystemTimeAsFileTime = 0xb7feffe0) = 0xb7feffe0
[1] 0x004017ea: mov eax, dword ptr [ebp - 8]
[1] 0x004017ed: xor eax, dword ptr [ebp - 0xc]
[1] 0x004017f0: mov dword ptr [ebp - 4], eax
[1] 0x004017f3: call dword ptr [0x402018]
[1] 0x21905b40: P GetCurrentThreadId() = 0x0
[1] 0x21905b46: mov eax, dword ptr [eax + 0x24]
[1] 0x21905b49: ret 
[1] 0x004017f9: xor dword ptr [ebp - 4], eax
[1] 0x004017fc: call dword ptr [0x40201c]
[1] 0x219138d0: P GetCurrentProcessId() = 0x2001
[1] 0x2011ef30: P GetCurrentProcessId() = 0x2001
[1] 0x2011ef36: mov eax, dword ptr [eax + 0x20]
[1] 0x2011ef39: ret 
[1] 0x00401802: xor dword ptr [ebp - 4], eax
[1] 0x00401805: lea eax, [ebp - 0x14]
[1] 0x00401808: push eax
[1] 0x00401809: call dword ptr [0x402020]
[1] 0x21905b50: F QueryPerformanceCounter(lpPerformanceCount = 0xb7feffd8) = 0x1
[1] 0x0040180f: mov eax, dword ptr [ebp - 0x10]
[1] 0x00401812: lea ecx, [ebp - 4]
[1] 0x00401815: xor eax, dword ptr [ebp - 0x14]
[1] 0x00401818: xor eax, dword ptr [ebp - 4]
[1] 0x0040181b: xor eax, ecx
[1] 0x0040181d: mov esp, ebp
[1] 0x0040181f: pop ebp
[1] 0x00401820: ret 
[1] 0x00401840: mov ecx, eax
[1] 0x00401842: cmp ecx, edi
[1] 0x00401844: jne 9
[1] 0x0040184d: test esi, ecx
[1] 0x0040184f: jne 0xc
[1] 0x0040185b: mov dword ptr [0x403000], ecx
[1] 0x00401861: not ecx
[1] 0x00401863: pop edi
[1] 0x00401864: mov dword ptr [0x403004], ecx
[1] 0x0040186a: pop esi
[1] 0x0040186b: ret 
[1] 0x00401432: jmp 0xfffffe83
[1] 0x004012b5: push 0x14
[1] 0x004012b7: push 0x402630
[1] 0x004012bc: call 0x844
[1] 0x00401b00: push 0x401b5b
[1] 0x00401b05: push dword ptr fs:[0]
[1] 0x00401b0c: mov eax, dword ptr [esp + 0x10]
[1] 0x00401b10: mov dword ptr [esp + 0x10], ebp
[1] 0x00401b14: lea ebp, [esp + 0x10]
[1] 0x00401b18: sub esp, eax
[1] 0x00401b1a: push ebx
[1] 0x00401b1b: push esi
[1] 0x00401b1c: push edi
[1] 0x00401b1d: mov eax, dword ptr [0x403000]
[1] 0x00401b22: xor dword ptr [ebp - 4], eax
[1] 0x00401b25: xor eax, ebp
[1] 0x00401b27: push eax
[1] 0x00401b28: mov dword ptr [ebp - 0x18], esp
[1] 0x00401b2b: push dword ptr [ebp - 8]
[1] 0x00401b2e: mov eax, dword ptr [ebp - 4]
[1] 0x00401b31: mov dword ptr [ebp - 4], 0xfffffffe
[1] 0x00401b38: mov dword ptr [ebp - 8], eax
[1] 0x00401b3b: lea eax, [ebp - 0x10]
[1] 0x00401b3e: mov dword ptr fs:[0], eax
[1] 0x00401b44: bnd ret 
[1] 0x004012c1: push 1
[1] 0x004012c3: call 0x30d
[1] 0x004015d0: push ebp
[1] 0x004015d1: mov ebp, esp
[1] 0x004015d3: cmp dword ptr [ebp + 8], 0
[1] 0x004015d7: jne 9
[1] 0x004015e0: call 0x59e
[1] 0x00401b7e: push ebp
[1] 0x00401b7f: mov ebp, esp
[1] 0x00401b81: and dword ptr [0x403374], 0
[1] 0x00401b88: sub esp, 0x24
[1] 0x00401b8b: push ebx
[1] 0x00401b8c: xor ebx, ebx
[1] 0x00401b8e: inc ebx
[1] 0x00401b8f: or dword ptr [0x403010], ebx
[1] 0x00401b95: push 0xa
[1] 0x00401b97: call 0x228
[1] 0x00401dbf: jmp dword ptr [0x402024]
[1] 0x2190c500: F IsProcessorFeaturePresent(ProcessorFeature = 0xa) = 0x1
[1] 0x00401b9c: test eax, eax
[1] 0x00401b9e: je 0x172
[1] 0x00401ba4: and dword ptr [ebp - 0x10], 0
[1] 0x00401ba8: xor eax, eax
[1] 0x00401baa: or dword ptr [0x403010], 2
[1] 0x00401bb1: xor ecx, ecx
[1] 0x00401bb3: push esi
[1] 0x00401bb4: push edi
[1] 0x00401bb5: mov dword ptr [0x403374], ebx
[1] 0x00401bbb: lea edi, [ebp - 0x24]
[1] 0x00401bbe: push ebx
[1] 0x00401bbf: cpuid 
[1] 0x00401bc1: mov esi, ebx
[1] 0x00401bc3: pop ebx
[1] 0x00401bc4: mov dword ptr [edi], eax
[1] 0x00401bc6: mov dword ptr [edi + 4], esi
[1] 0x00401bc9: mov dword ptr [edi + 8], ecx
[1] 0x00401bcc: xor ecx, ecx
[1] 0x00401bce: mov dword ptr [edi + 0xc], edx
[1] 0x00401bd1: mov eax, dword ptr [ebp - 0x24]
[1] 0x00401bd4: mov edi, dword ptr [ebp - 0x1c]
[1] 0x00401bd7: mov dword ptr [ebp - 0xc], eax
[1] 0x00401bda: xor edi, 0x6c65746e
[1] 0x00401be0: mov eax, dword ptr [ebp - 0x18]
[1] 0x00401be3: xor eax, 0x49656e69
[1] 0x00401be8: mov dword ptr [ebp - 8], eax
[1] 0x00401beb: mov eax, dword ptr [ebp - 0x20]
[1] 0x00401bee: xor eax, 0x756e6547
[1] 0x00401bf3: mov dword ptr [ebp - 4], eax
[1] 0x00401bf6: xor eax, eax
[1] 0x00401bf8: inc eax
[1] 0x00401bf9: push ebx
[1] 0x00401bfa: cpuid 
[1] 0x00401bfc: mov esi, ebx
[1] 0x00401bfe: pop ebx
[1] 0x00401bff: lea ebx, [ebp - 0x24]
[1] 0x00401c02: mov dword ptr [ebx], eax
[1] 0x00401c04: mov eax, dword ptr [ebp - 4]
[1] 0x00401c07: mov dword ptr [ebx + 4], esi
[1] 0x00401c0a: or eax, edi
[1] 0x00401c0c: or eax, dword ptr [ebp - 8]
[1] 0x00401c0f: mov dword ptr [ebx + 8], ecx
[1] 0x00401c12: mov dword ptr [ebx + 0xc], edx
[1] 0x00401c15: jne 0x45
[1] 0x00401c5a: mov edi, dword ptr [0x403378]
[1] 0x00401c60: cmp dword ptr [ebp - 0xc], 7
[1] 0x00401c64: mov eax, dword ptr [ebp - 0x1c]
[1] 0x00401c67: mov dword ptr [ebp - 4], eax
[1] 0x00401c6a: jl 0x34
[1] 0x00401c9e: mov ebx, dword ptr [ebp - 0x10]
[1] 0x00401ca1: pop edi
[1] 0x00401ca2: pop esi
[1] 0x00401ca3: test eax, 0x100000
[1] 0x00401ca8: je 0x68
[1] 0x00401caa: or dword ptr [0x403010], 4
[1] 0x00401cb1: mov dword ptr [0x403374], 2
[1] 0x00401cbb: test eax, 0x8000000
[1] 0x00401cc0: je 0x50
[1] 0x00401d10: xor eax, eax
[1] 0x00401d12: pop ebx
[1] 0x00401d13: mov esp, ebp
[1] 0x00401d15: pop ebp
[1] 0x00401d16: ret 
[1] 0x004015e5: call 0x2a0
[1] 0x00401885: mov al, 1
[1] 0x00401887: ret 
[1] 0x004015ea: test al, al
[1] 0x004015ec: jne 6
[1] 0x004015f2: call 0x293
[1] 0x00401885: mov al, 1
[1] 0x00401887: ret 
[1] 0x004015f7: test al, al
[1] 0x004015f9: jne 0xc
[1] 0x00401605: mov al, 1
[1] 0x00401607: pop ebp
[1] 0x00401608: ret 
[1] 0x004012c8: pop ecx
[1] 0x004012c9: test al, al
[1] 0x004012cb: je 0x14c
[1] 0x004012d1: xor bl, bl
[1] 0x004012d3: mov byte ptr [ebp - 0x19], bl
[1] 0x004012d6: and dword ptr [ebp - 4], 0
[1] 0x004012da: call 0x2c4
[1] 0x0040159e: push esi
[1] 0x0040159f: call 0x778
[1] 0x00401d17: xor eax, eax
[1] 0x00401d19: cmp dword ptr [0x403014], eax
[1] 0x00401d1f: setne al
[1] 0x00401d22: ret 
[1] 0x004015a4: test eax, eax
[1] 0x004015a6: je 0x22
[1] 0x004015a8: mov eax, dword ptr fs:[0x18]
[1] 0x004015ae: mov esi, 0x403354
[1] 0x004015b3: mov edx, dword ptr [eax + 4]
[1] 0x004015b6: jmp 6
[1] 0x004015bc: xor eax, eax
[1] 0x004015be: mov ecx, edx
[1] 0x004015c0: lock cmpxchg dword ptr [esi], ecx
[1] 0x004015c4: test eax, eax
[1] 0x004015c6: jne 0xfffffff2
[1] 0x004015c8: xor al, al
[1] 0x004015ca: pop esi
[1] 0x004015cb: ret 
[1] 0x004012df: mov byte ptr [ebp - 0x24], al
[1] 0x004012e2: mov eax, dword ptr [0x403350]
[1] 0x004012e7: xor ecx, ecx
[1] 0x004012e9: inc ecx
[1] 0x004012ea: cmp eax, ecx
[1] 0x004012ec: je 0x12b
[1] 0x004012f2: test eax, eax
[1] 0x004012f4: jne 0x4b
[1] 0x004012f6: mov dword ptr [0x403350], ecx
[1] 0x004012fc: push 0x4020e4
[1] 0x00401301: push 0x4020d8
[1] 0x00401306: call 0xa59
[1] 0x00401d5f: jmp dword ptr [0x402084]
[1] 0x213af570: F _initterm_e(PVFV = 0x4020d8, PVFV = 0x4020e4) = 0x0
[1] 0x0040130b: pop ecx
[1] 0x0040130c: pop ecx
[1] 0x0040130d: test eax, eax
[1] 0x0040130f: je 0x13
[1] 0x00401322: push 0x4020d4
[1] 0x00401327: push 0x4020cc
[1] 0x0040132c: call 0xa2d
[1] 0x00401d59: jmp dword ptr [0x402088]
[1] 0x213af970: F _initterm(PVPV = 0x4020cc, PVPV = 0x4020d4) = 0x0
[1] 0x00401331: pop ecx
[1] 0x00401332: pop ecx
[1] 0x00401333: mov dword ptr [0x403350], 2
[1] 0x0040133d: jmp 7
[1] 0x00401344: push dword ptr [ebp - 0x24]
[1] 0x00401347: call 0x3f6
[1] 0x0040173d: push ebp
[1] 0x0040173e: mov ebp, esp
[1] 0x00401740: call 0x5d7
[1] 0x00401d17: xor eax, eax
[1] 0x00401d19: cmp dword ptr [0x403014], eax
[1] 0x00401d1f: setne al
[1] 0x00401d22: ret 
[1] 0x00401745: test eax, eax
[1] 0x00401747: je 0x11
[1] 0x00401749: cmp byte ptr [ebp + 8], 0
[1] 0x0040174d: jne 0xb
[1] 0x0040174f: xor eax, eax
[1] 0x00401751: mov ecx, 0x403354
[1] 0x00401756: xchg dword ptr [ecx], eax
[1] 0x00401758: pop ebp
[1] 0x00401759: ret 
[1] 0x0040134c: pop ecx
[1] 0x0040134d: call 0x58c
[1] 0x004018d9: mov eax, 0x403390
[1] 0x004018de: ret 
[1] 0x00401352: mov esi, eax
[1] 0x00401354: xor edi, edi
[1] 0x00401356: cmp dword ptr [esi], edi
[1] 0x00401358: je 0x1d
[1] 0x00401375: call 0x56a
[1] 0x004018df: mov eax, 0x40338c
[1] 0x004018e4: ret 
[1] 0x0040137a: mov esi, eax
[1] 0x0040137c: cmp dword ptr [esi], edi
[1] 0x0040137e: je 0x15
[1] 0x00401393: call 0x9e4
[1] 0x00401d77: jmp dword ptr [0x40209c]
[1] 0x213be980: F __p___argv() = 0x7ffe000a
[1] 0x00401398: mov edi, dword ptr [eax]
[1] 0x0040139a: call 0x9d7
[1] 0x00401d71: jmp dword ptr [0x402068]
[1] 0x213b96f0: F __p___argc() = 0x7ffe0000
[1] 0x0040139f: mov esi, eax
[1] 0x004013a1: call 0x9b2
[1] 0x00401d53: jmp dword ptr [0x4020ac]
[1] 0x213bec50: F _get_initial_narrow_environment() = 0x7ffe0000
[1] 0x004013a6: push eax
[1] 0x004013a7: push edi
[1] 0x004013a8: push dword ptr [esi]
[1] 0x004013aa: call 0xfffffc56
[1] 0x00401000: push ebp
[1] 0x00401001: mov ebp, esp
[1] 0x00401003: and esp, 0xfffffff8
[1] 0x00401006: sub esp, 0x7c
[1] 0x00401009: mov eax, dword ptr [0x403000]
[1] 0x0040100e: xor eax, esp
[1] 0x00401010: mov dword ptr [esp + 0x78], eax
[1] 0x00401014: push ebx
[1] 0x00401015: push esi
[1] 0x00401016: mov esi, dword ptr [ebp + 0xc]
[1] 0x00401019: push edi
[1] 0x0040101a: push 0x80000000
[1] 0x0040101f: push 0x402108
[1] 0x00401024: call 0x18c
[1] 0x004011b0: push ebp
[1] 0x004011b1: mov ebp, esp
[1] 0x004011b3: and esp, 0xfffffff8
[1] 0x004011b6: push ecx
[1] 0x004011b7: push esi
[1] 0x004011b8: mov esi, dword ptr [ebp + 8]
[1] 0x004011bb: push 1
[1] 0x004011bd: call dword ptr [0x4020c0]
[1] 0x213ac0a0: P __acrt_iob_func() = 0x5d2cedd3
[1] 0x213ac0a2: push ebp
[1] 0x213ac0a3: mov ebp, esp
[1] 0x213ac0a5: imul eax, dword ptr [ebp + 8], 0x38
[1] 0x213ac0a9: add eax, 0x214862d0
[1] 0x213ac0ae: pop ebp
[1] 0x213ac0af: ret 
[1] 0x004011c3: add esp, 4
[1] 0x004011c6: lea ecx, [ebp + 0xc]
[1] 0x004011c9: push ecx
[1] 0x004011ca: push 0
[1] 0x004011cc: push esi
[1] 0x004011cd: push eax
[1] 0x004011ce: call 0xffffffd2
[1] 0x004011a0: mov eax, 0x403380
[1] 0x004011a5: ret 
[1] 0x004011d3: push dword ptr [eax + 4]
[1] 0x004011d6: push dword ptr [eax]
[1] 0x004011d8: call dword ptr [0x4020b4]
[1] 0x213bb710: F __stdio_common_vfprintf(stream = 0x0, format = 'GENERIC_READ = 0x%llx\n', p0 = 0x80000000) = 0x403380
[1] 0x004011de: add esp, 0x18
[1] 0x004011e1: pop esi
[1] 0x004011e2: mov esp, ebp
[1] 0x004011e4: pop ebp
[1] 0x004011e5: ret 
[1] 0x00401029: push 0x40000000
[1] 0x0040102e: push 0x402120
[1] 0x00401033: call 0x17d
[1] 0x004011b0: push ebp
[1] 0x004011b1: mov ebp, esp
[1] 0x004011b3: and esp, 0xfffffff8
[1] 0x004011b6: push ecx
[1] 0x004011b7: push esi
[1] 0x004011b8: mov esi, dword ptr [ebp + 8]
[1] 0x004011bb: push 1
[1] 0x004011bd: call dword ptr [0x4020c0]
[1] 0x213ac0a0: P __acrt_iob_func() = 0x403380
[1] 0x213ac0a2: push ebp
[1] 0x213ac0a3: mov ebp, esp
[1] 0x213ac0a5: imul eax, dword ptr [ebp + 8], 0x38
[1] 0x213ac0a9: add eax, 0x214862d0
[1] 0x213ac0ae: pop ebp
[1] 0x213ac0af: ret 
[1] 0x004011c3: add esp, 4
[1] 0x004011c6: lea ecx, [ebp + 0xc]
[1] 0x004011c9: push ecx
[1] 0x004011ca: push 0
[1] 0x004011cc: push esi
[1] 0x004011cd: push eax
[1] 0x004011ce: call 0xffffffd2
[1] 0x004011a0: mov eax, 0x403380
[1] 0x004011a5: ret 
[1] 0x004011d3: push dword ptr [eax + 4]
[1] 0x004011d6: push dword ptr [eax]
[1] 0x004011d8: call dword ptr [0x4020b4]
[1] 0x213bb710: F __stdio_common_vfprintf(stream = 0x0, format = 'GENERIC_WRITE = 0x%llx\n', p0 = 0x40000000) = 0x403380
[1] 0x004011de: add esp, 0x18
[1] 0x004011e1: pop esi
[1] 0x004011e2: mov esp, ebp
[1] 0x004011e4: pop ebp
[1] 0x004011e5: ret 
[1] 0x00401038: push -1
[1] 0x0040103a: push 0x402138
[1] 0x0040103f: call 0x171
[1] 0x004011b0: push ebp
[1] 0x004011b1: mov ebp, esp
[1] 0x004011b3: and esp, 0xfffffff8
[1] 0x004011b6: push ecx
[1] 0x004011b7: push esi
[1] 0x004011b8: mov esi, dword ptr [ebp + 8]
[1] 0x004011bb: push 1
[1] 0x004011bd: call dword ptr [0x4020c0]
[1] 0x213ac0a0: P __acrt_iob_func() = 0x403380
[1] 0x213ac0a2: push ebp
[1] 0x213ac0a3: mov ebp, esp
[1] 0x213ac0a5: imul eax, dword ptr [ebp + 8], 0x38
[1] 0x213ac0a9: add eax, 0x214862d0
[1] 0x213ac0ae: pop ebp
[1] 0x213ac0af: ret 
[1] 0x004011c3: add esp, 4
[1] 0x004011c6: lea ecx, [ebp + 0xc]
[1] 0x004011c9: push ecx
[1] 0x004011ca: push 0
[1] 0x004011cc: push esi
[1] 0x004011cd: push eax
[1] 0x004011ce: call 0xffffffd2
[1] 0x004011a0: mov eax, 0x403380
[1] 0x004011a5: ret 
[1] 0x004011d3: push dword ptr [eax + 4]
[1] 0x004011d6: push dword ptr [eax]
[1] 0x004011d8: call dword ptr [0x4020b4]
[1] 0x213bb710: F __stdio_common_vfprintf(stream = 0x0, format = 'INVALID_HANDLE = 0x%llx\n', p0 = 0xffffffff) = 0x403380
[1] 0x004011de: add esp, 0x18
[1] 0x004011e1: pop esi
[1] 0x004011e2: mov esp, ebp
[1] 0x004011e4: pop ebp
[1] 0x004011e5: ret 
[1] 0x00401044: mov eax, dword ptr [ebp + 8]
[1] 0x00401047: add esp, 0x18
[1] 0x0040104a: cmp eax, 2
[1] 0x0040104d: jne 0xc
[1] 0x00401059: cmp eax, 3
[1] 0x0040105c: jne 0x12
[1] 0x0040106e: push 2
[1] 0x00401070: push 0x402174
[1] 0x00401075: call 0x13b
[1] 0x004011b0: push ebp
[1] 0x004011b1: mov ebp, esp
[1] 0x004011b3: and esp, 0xfffffff8
[1] 0x004011b6: push ecx
[1] 0x004011b7: push esi
[1] 0x004011b8: mov esi, dword ptr [ebp + 8]
[1] 0x004011bb: push 1
[1] 0x004011bd: call dword ptr [0x4020c0]
[1] 0x213ac0a0: P __acrt_iob_func() = 0x1
[1] 0x213ac0a2: push ebp
[1] 0x213ac0a3: mov ebp, esp
[1] 0x213ac0a5: imul eax, dword ptr [ebp + 8], 0x38
[1] 0x213ac0a9: add eax, 0x214862d0
[1] 0x213ac0ae: pop ebp
[1] 0x213ac0af: ret 
[1] 0x004011c3: add esp, 4
[1] 0x004011c6: lea ecx, [ebp + 0xc]
[1] 0x004011c9: push ecx
[1] 0x004011ca: push 0
[1] 0x004011cc: push esi
[1] 0x004011cd: push eax
[1] 0x004011ce: call 0xffffffd2
[1] 0x004011a0: mov eax, 0x403380
[1] 0x004011a5: ret 
[1] 0x004011d3: push dword ptr [eax + 4]
[1] 0x004011d6: push dword ptr [eax]
[1] 0x004011d8: call dword ptr [0x4020b4]
[1] 0x213bb710: F __stdio_common_vfprintf(stream = 0x0, format = 'CREATE_ALWAYS = 0x%x\n', p0 = 0x2) = 0x403380
[1] 0x004011de: add esp, 0x18
[1] 0x004011e1: pop esi
[1] 0x004011e2: mov esp, ebp
[1] 0x004011e4: pop ebp
[1] 0x004011e5: ret 
[1] 0x0040107a: push 0x80
[1] 0x0040107f: push 0x40218c
[1] 0x00401084: call 0x12c
[1] 0x004011b0: push ebp
[1] 0x004011b1: mov ebp, esp
[1] 0x004011b3: and esp, 0xfffffff8
[1] 0x004011b6: push ecx
[1] 0x004011b7: push esi
[1] 0x004011b8: mov esi, dword ptr [ebp + 8]
[1] 0x004011bb: push 1
[1] 0x004011bd: call dword ptr [0x4020c0]
[1] 0x213ac0a0: P __acrt_iob_func() = 0x403380
[1] 0x213ac0a2: push ebp
[1] 0x213ac0a3: mov ebp, esp
[1] 0x213ac0a5: imul eax, dword ptr [ebp + 8], 0x38
[1] 0x213ac0a9: add eax, 0x214862d0
[1] 0x213ac0ae: pop ebp
[1] 0x213ac0af: ret 
[1] 0x004011c3: add esp, 4
[1] 0x004011c6: lea ecx, [ebp + 0xc]
[1] 0x004011c9: push ecx
[1] 0x004011ca: push 0
[1] 0x004011cc: push esi
[1] 0x004011cd: push eax
[1] 0x004011ce: call 0xffffffd2
[1] 0x004011a0: mov eax, 0x403380
[1] 0x004011a5: ret 
[1] 0x004011d3: push dword ptr [eax + 4]
[1] 0x004011d6: push dword ptr [eax]
[1] 0x004011d8: call dword ptr [0x4020b4]
[1] 0x213bb710: F __stdio_common_vfprintf(stream = 0x0, format = 'FILE_ATTRIBUTE_NORMAL = 0x%x\n', p0 = 0x80) = 0x403380
[1] 0x004011de: add esp, 0x18
[1] 0x004011e1: pop esi
[1] 0x004011e2: mov esp, ebp
[1] 0x004011e4: pop ebp
[1] 0x004011e5: ret 
[1] 0x00401089: push 0
[1] 0x0040108b: push 0x4021ac
[1] 0x00401090: call 0x120
[1] 0x004011b0: push ebp
[1] 0x004011b1: mov ebp, esp
[1] 0x004011b3: and esp, 0xfffffff8
[1] 0x004011b6: push ecx
[1] 0x004011b7: push esi
[1] 0x004011b8: mov esi, dword ptr [ebp + 8]
[1] 0x004011bb: push 1
[1] 0x004011bd: call dword ptr [0x4020c0]
[1] 0x213ac0a0: P __acrt_iob_func() = 0x403380
[1] 0x213ac0a2: push ebp
[1] 0x213ac0a3: mov ebp, esp
[1] 0x213ac0a5: imul eax, dword ptr [ebp + 8], 0x38
[1] 0x213ac0a9: add eax, 0x214862d0
[1] 0x213ac0ae: pop ebp
[1] 0x213ac0af: ret 
[1] 0x004011c3: add esp, 4
[1] 0x004011c6: lea ecx, [ebp + 0xc]
[1] 0x004011c9: push ecx
[1] 0x004011ca: push 0
[1] 0x004011cc: push esi
[1] 0x004011cd: push eax
[1] 0x004011ce: call 0xffffffd2
[1] 0x004011a0: mov eax, 0x403380
[1] 0x004011a5: ret 
[1] 0x004011d3: push dword ptr [eax + 4]
[1] 0x004011d6: push dword ptr [eax]
[1] 0x004011d8: call dword ptr [0x4020b4]
[1] 0x213bb710: F __stdio_common_vfprintf(stream = 0x0, format = 'ERROR_SUCCESS = 0x%x\n', p0 = 0x0) = 0x403380
[1] 0x004011de: add esp, 0x18
[1] 0x004011e1: pop esi
[1] 0x004011e2: mov esp, ebp
[1] 0x004011e4: pop ebp
[1] 0x004011e5: ret 
[1] 0x00401095: add esp, 0x18
[1] 0x00401098: push 0
[1] 0x0040109a: push 0x80
[1] 0x0040109f: push 2
[1] 0x004010a1: push 0
[1] 0x004010a3: push 0
[1] 0x004010a5: push 0xc0000000
[1] 0x004010aa: push 0x4021c4
[1] 0x004010af: call dword ptr [0x402000]
[1] 0x21913b80: F CreateFileA(lpFileName = 'malfile.exe', dwDesiredAccess = 0xc0000000, dwShareMode = 0x0, lpSecurityAttributes = 0x0, dwCreationDisposition = 0x2, dwFlagsAndAttributes = 0x80, hTemplateFile = 0x0) = 0xa00007b6
[1] 0x004010b5: mov dword ptr [esp + 0x10], eax
[1] 0x004010b9: test eax, eax
[1] 0x004010bb: jne 0x17
[1] 0x004010d2: mov ebx, dword ptr [0x402004]
[1] 0x004010d8: push 3
[1] 0x004010da: push 2
[1] 0x004010dc: push 0
[1] 0x004010de: push 0
[1] 0x004010e0: call ebx
[1] 0x2196bfbe: F VerSetConditionMask() = 0xa00007b6
[1] 0x004010e2: mov esi, edx
[1] 0x004010e4: mov edi, eax
[1] 0x004010e6: push esi
[1] 0x004010e7: push edi
[1] 0x004010e8: push 0x4021f0
[1] 0x004010ed: call 0xc3
[1] 0x004011b0: push ebp
[1] 0x004011b1: mov ebp, esp
[1] 0x004011b3: and esp, 0xfffffff8
[1] 0x004011b6: push ecx
[1] 0x004011b7: push esi
[1] 0x004011b8: mov esi, dword ptr [ebp + 8]
[1] 0x004011bb: push 1
[1] 0x004011bd: call dword ptr [0x4020c0]
[1] 0x213ac0a0: P __acrt_iob_func() = 0xa00007b6
[1] 0x213ac0a2: push ebp
[1] 0x213ac0a3: mov ebp, esp
[1] 0x213ac0a5: imul eax, dword ptr [ebp + 8], 0x38
[1] 0x213ac0a9: add eax, 0x214862d0
[1] 0x213ac0ae: pop ebp
[1] 0x213ac0af: ret 
[1] 0x004011c3: add esp, 4
[1] 0x004011c6: lea ecx, [ebp + 0xc]
[1] 0x004011c9: push ecx
[1] 0x004011ca: push 0
[1] 0x004011cc: push esi
[1] 0x004011cd: push eax
[1] 0x004011ce: call 0xffffffd2
[1] 0x004011a0: mov eax, 0x403380
[1] 0x004011a5: ret 
[1] 0x004011d3: push dword ptr [eax + 4]
[1] 0x004011d6: push dword ptr [eax]
[1] 0x004011d8: call dword ptr [0x4020b4]
[1] 0x213bb710: F __stdio_common_vfprintf(stream = 0x0, format = 'out = 0x%x\n', p0 = 0xa00007b6) = 0x403380
[1] 0x004011de: add esp, 0x18
[1] 0x004011e1: pop esi
[1] 0x004011e2: mov esp, ebp
[1] 0x004011e4: pop ebp
[1] 0x004011e5: ret 
[1] 0x004010f2: add esp, 0xc
[1] 0x004010f5: push 3
[1] 0x004010f7: push 1
[1] 0x004010f9: push esi
[1] 0x004010fa: push edi
[1] 0x004010fb: call ebx
[1] 0x2196bfbe: F VerSetConditionMask() = 0x403380
[1] 0x004010fd: mov esi, edx
[1] 0x004010ff: mov edi, eax
[1] 0x00401101: push esi
[1] 0x00401102: push edi
[1] 0x00401103: push 0x4021f0
[1] 0x00401108: call 0xa8
[1] 0x004011b0: push ebp
[1] 0x004011b1: mov ebp, esp
[1] 0x004011b3: and esp, 0xfffffff8
[1] 0x004011b6: push ecx
[1] 0x004011b7: push esi
[1] 0x004011b8: mov esi, dword ptr [ebp + 8]
[1] 0x004011bb: push 1
[1] 0x004011bd: call dword ptr [0x4020c0]
[1] 0x213ac0a0: P __acrt_iob_func() = 0x403380
[1] 0x213ac0a2: push ebp
[1] 0x213ac0a3: mov ebp, esp
[1] 0x213ac0a5: imul eax, dword ptr [ebp + 8], 0x38
[1] 0x213ac0a9: add eax, 0x214862d0
[1] 0x213ac0ae: pop ebp
[1] 0x213ac0af: ret 
[1] 0x004011c3: add esp, 4
[1] 0x004011c6: lea ecx, [ebp + 0xc]
[1] 0x004011c9: push ecx
[1] 0x004011ca: push 0
[1] 0x004011cc: push esi
[1] 0x004011cd: push eax
[1] 0x004011ce: call 0xffffffd2
[1] 0x004011a0: mov eax, 0x403380
[1] 0x004011a5: ret 
[1] 0x004011d3: push dword ptr [eax + 4]
[1] 0x004011d6: push dword ptr [eax]
[1] 0x004011d8: call dword ptr [0x4020b4]
[1] 0x213bb710: F __stdio_common_vfprintf(stream = 0x0, format = 'out = 0x%x\n', p0 = 0x403380) = 0x403380
[1] 0x004011de: add esp, 0x18
[1] 0x004011e1: pop esi
[1] 0x004011e2: mov esp, ebp
[1] 0x004011e4: pop ebp
[1] 0x004011e5: ret 
[1] 0x0040110d: add esp, 0xc
[1] 0x00401110: push 3
[1] 0x00401112: push 0x20
[1] 0x00401114: push esi
[1] 0x00401115: push edi
[1] 0x00401116: call ebx
[1] 0x2196bfbe: F VerSetConditionMask() = 0x403380
[1] 0x00401118: push edx
[1] 0x00401119: push eax
[1] 0x0040111a: push 0x4021f0
[1] 0x0040111f: call 0x91
[1] 0x004011b0: push ebp
[1] 0x004011b1: mov ebp, esp
[1] 0x004011b3: and esp, 0xfffffff8
[1] 0x004011b6: push ecx
[1] 0x004011b7: push esi
[1] 0x004011b8: mov esi, dword ptr [ebp + 8]
[1] 0x004011bb: push 1
[1] 0x004011bd: call dword ptr [0x4020c0]
[1] 0x213ac0a0: P __acrt_iob_func() = 0x403380
[1] 0x213ac0a2: push ebp
[1] 0x213ac0a3: mov ebp, esp
[1] 0x213ac0a5: imul eax, dword ptr [ebp + 8], 0x38
[1] 0x213ac0a9: add eax, 0x214862d0
[1] 0x213ac0ae: pop ebp
[1] 0x213ac0af: ret 
[1] 0x004011c3: add esp, 4
[1] 0x004011c6: lea ecx, [ebp + 0xc]
[1] 0x004011c9: push ecx
[1] 0x004011ca: push 0
[1] 0x004011cc: push esi
[1] 0x004011cd: push eax
[1] 0x004011ce: call 0xffffffd2
[1] 0x004011a0: mov eax, 0x403380
[1] 0x004011a5: ret 
[1] 0x004011d3: push dword ptr [eax + 4]
[1] 0x004011d6: push dword ptr [eax]
[1] 0x004011d8: call dword ptr [0x4020b4]
[1] 0x213bb710: F __stdio_common_vfprintf(stream = 0x0, format = 'out = 0x%x\n', p0 = 0x403380) = 0x403380
[1] 0x004011de: add esp, 0x18
[1] 0x004011e1: pop esi
[1] 0x004011e2: mov esp, ebp
[1] 0x004011e4: pop ebp
[1] 0x004011e5: ret 
[1] 0x00401124: mov eax, dword ptr [0x402204]
[1] 0x00401129: add esp, 0xc
[1] 0x0040112c: movq xmm0, qword ptr [0x4021fc]
[1] 0x00401134: mov dword ptr [esp + 0x20], eax
[1] 0x00401138: lea eax, [esp + 0x24]
[1] 0x0040113c: movq qword ptr [esp + 0x18], xmm0
[1] 0x00401142: push 0x58
[1] 0x00401144: push 0
[1] 0x00401146: push eax
[1] 0x00401147: call 0xbdc
[1] 0x00401d23: jmp dword ptr [0x402040]
[1] 0x21bc0780: P memset(dest = 0xb7feff1c, char = 0x0, count = 0x58) = 0xb7feff1c
[1] 0x21bc0784: movzx eax, byte ptr [esp + 8]
[1] 0x21bc0789: mov edx, edi
[1] 0x21bc078b: mov edi, dword ptr [esp + 4]
[1] 0x21bc078f: test ecx, ecx
[1] 0x21bc0791: je 0x142
[1] 0x21bc0797: imul eax, eax, 0x1010101
[1] 0x21bc079d: cmp ecx, 0x20
[1] 0x21bc07a0: jle 0xe5
[1] 0x21bc07a6: cmp ecx, 0x80
[1] 0x21bc07ac: jl 0x91
[1] 0x21bc083d: bt dword ptr [0x21bc3020], 1
[1] 0x21bc0845: jae 0x40
[1] 0x21bc0885: test ecx, 3
[1] 0x21bc088b: je 0x10
[1] 0x21bc089b: test ecx, 4
[1] 0x21bc08a1: je 0xa
[1] 0x21bc08ab: test ecx, 0xfffffff8
[1] 0x21bc08b1: je 0x22
[1] 0x21bc08b3: lea esp, [esp]
[1] 0x21bc08ba: lea ebx, [ebx]
[1] 0x21bc08c0: mov dword ptr [edi], eax
[1] 0x21bc08c2: mov dword ptr [edi + 4], eax
[1] 0x21bc08c5: add edi, 8
[1] 0x21bc08c8: sub ecx, 8
[1] 0x21bc08cb: test ecx, 0xfffffff8
[1] 0x21bc08d1: jne 0xffffffef
[1] 0x21bc08c0: mov dword ptr [edi], eax
[1] 0x21bc08c2: mov dword ptr [edi + 4], eax
[1] 0x21bc08c5: add edi, 8
[1] 0x21bc08c8: sub ecx, 8
[1] 0x21bc08cb: test ecx, 0xfffffff8
[1] 0x21bc08d1: jne 0xffffffef
[1] 0x21bc08c0: mov dword ptr [edi], eax
[1] 0x21bc08c2: mov dword ptr [edi + 4], eax
[1] 0x21bc08c5: add edi, 8
[1] 0x21bc08c8: sub ecx, 8
[1] 0x21bc08cb: test ecx, 0xfffffff8
[1] 0x21bc08d1: jne 0xffffffef
[1] 0x21bc08c0: mov dword ptr [edi], eax
[1] 0x21bc08c2: mov dword ptr [edi + 4], eax
[1] 0x21bc08c5: add edi, 8
[1] 0x21bc08c8: sub ecx, 8
[1] 0x21bc08cb: test ecx, 0xfffffff8
[1] 0x21bc08d1: jne 0xffffffef
[1] 0x21bc08c0: mov dword ptr [edi], eax
[1] 0x21bc08c2: mov dword ptr [edi + 4], eax
[1] 0x21bc08c5: add edi, 8
[1] 0x21bc08c8: sub ecx, 8
[1] 0x21bc08cb: test ecx, 0xfffffff8
[1] 0x21bc08d1: jne 0xffffffef
[1] 0x21bc08c0: mov dword ptr [edi], eax
[1] 0x21bc08c2: mov dword ptr [edi + 4], eax
[1] 0x21bc08c5: add edi, 8
[1] 0x21bc08c8: sub ecx, 8
[1] 0x21bc08cb: test ecx, 0xfffffff8
[1] 0x21bc08d1: jne 0xffffffef
[1] 0x21bc08c0: mov dword ptr [edi], eax
[1] 0x21bc08c2: mov dword ptr [edi + 4], eax
[1] 0x21bc08c5: add edi, 8
[1] 0x21bc08c8: sub ecx, 8
[1] 0x21bc08cb: test ecx, 0xfffffff8
[1] 0x21bc08d1: jne 0xffffffef
[1] 0x21bc08c0: mov dword ptr [edi], eax
[1] 0x21bc08c2: mov dword ptr [edi + 4], eax
[1] 0x21bc08c5: add edi, 8
[1] 0x21bc08c8: sub ecx, 8
[1] 0x21bc08cb: test ecx, 0xfffffff8
[1] 0x21bc08d1: jne 0xffffffef
[1] 0x21bc08c0: mov dword ptr [edi], eax
[1] 0x21bc08c2: mov dword ptr [edi + 4], eax
[1] 0x21bc08c5: add edi, 8
[1] 0x21bc08c8: sub ecx, 8
[1] 0x21bc08cb: test ecx, 0xfffffff8
[1] 0x21bc08d1: jne 0xffffffef
[1] 0x21bc08c0: mov dword ptr [edi], eax
[1] 0x21bc08c2: mov dword ptr [edi + 4], eax
[1] 0x21bc08c5: add edi, 8
[1] 0x21bc08c8: sub ecx, 8
[1] 0x21bc08cb: test ecx, 0xfffffff8
[1] 0x21bc08d1: jne 0xffffffef
[1] 0x21bc08c0: mov dword ptr [edi], eax
[1] 0x21bc08c2: mov dword ptr [edi + 4], eax
[1] 0x21bc08c5: add edi, 8
[1] 0x21bc08c8: sub ecx, 8
[1] 0x21bc08cb: test ecx, 0xfffffff8
[1] 0x21bc08d1: jne 0xffffffef
[1] 0x21bc08d3: mov eax, dword ptr [esp + 4]
[1] 0x21bc08d7: mov edi, edx
[1] 0x21bc08d9: ret 
[1] 0x0040114c: lea eax, [esp + 0x24]
[1] 0x00401150: add esp, 0xc
[1] 0x00401153: lea edx, [eax + 1]
[1] 0x00401156: mov cl, byte ptr [eax]
[1] 0x00401158: inc eax
[1] 0x00401159: test cl, cl
[1] 0x0040115b: jne 0xfffffffb
[1] 0x00401156: mov cl, byte ptr [eax]
[1] 0x00401158: inc eax
[1] 0x00401159: test cl, cl
[1] 0x0040115b: jne 0xfffffffb
[1] 0x00401156: mov cl, byte ptr [eax]
[1] 0x00401158: inc eax
[1] 0x00401159: test cl, cl
[1] 0x0040115b: jne 0xfffffffb
[1] 0x00401156: mov cl, byte ptr [eax]
[1] 0x00401158: inc eax
[1] 0x00401159: test cl, cl
[1] 0x0040115b: jne 0xfffffffb
[1] 0x00401156: mov cl, byte ptr [eax]
[1] 0x00401158: inc eax
[1] 0x00401159: test cl, cl
[1] 0x0040115b: jne 0xfffffffb
[1] 0x00401156: mov cl, byte ptr [eax]
[1] 0x00401158: inc eax
[1] 0x00401159: test cl, cl
[1] 0x0040115b: jne 0xfffffffb
[1] 0x00401156: mov cl, byte ptr [eax]
[1] 0x00401158: inc eax
[1] 0x00401159: test cl, cl
[1] 0x0040115b: jne 0xfffffffb
[1] 0x00401156: mov cl, byte ptr [eax]
[1] 0x00401158: inc eax
[1] 0x00401159: test cl, cl
[1] 0x0040115b: jne 0xfffffffb
[1] 0x00401156: mov cl, byte ptr [eax]
[1] 0x00401158: inc eax
[1] 0x00401159: test cl, cl
[1] 0x0040115b: jne 0xfffffffb
[1] 0x00401156: mov cl, byte ptr [eax]
[1] 0x00401158: inc eax
[1] 0x00401159: test cl, cl
[1] 0x0040115b: jne 0xfffffffb
[1] 0x00401156: mov cl, byte ptr [eax]
[1] 0x00401158: inc eax
[1] 0x00401159: test cl, cl
[1] 0x0040115b: jne 0xfffffffb
[1] 0x00401156: mov cl, byte ptr [eax]
[1] 0x00401158: inc eax
[1] 0x00401159: test cl, cl
[1] 0x0040115b: jne 0xfffffffb
[1] 0x0040115d: push 0
[1] 0x0040115f: lea ecx, [esp + 0x18]
[1] 0x00401163: sub eax, edx
[1] 0x00401165: push ecx
[1] 0x00401166: push eax
[1] 0x00401167: lea eax, [esp + 0x24]
[1] 0x0040116b: push eax
[1] 0x0040116c: push dword ptr [esp + 0x20]
[1] 0x00401170: call dword ptr [0x402008]
[1] 0x21914000: F WriteFile(hFile = 0xa00007b6, lpBuffer = 0xb7feff10, nNumberOfBytesToWrite = 0xb, lpNumberOfBytesWritten = 0xb7feff0c, lpOverlapped = 0x0) = 0xb
[1] 0x00401176: test eax, eax
[1] 0x00401178: jne 0xf
[1] 0x00401187: mov ecx, dword ptr [esp + 0x84]
[1] 0x0040118e: xor eax, eax
[1] 0x00401190: pop edi
[1] 0x00401191: pop esi
[1] 0x00401192: pop ebx
[1] 0x00401193: xor ecx, esp
[1] 0x00401195: call 0x51
[1] 0x004011e6: cmp ecx, dword ptr [0x403000]
[1] 0x004011ec: bnd jne 5
[1] 0x004011f1: bnd jmp 0x26e
[1] 0x0040145f: push ebp
[1] 0x00401460: mov ebp, esp
[1] 0x00401462: sub esp, 0x324
[1] 0x00401468: push 0x17
[1] 0x0040146a: call 0x955
[1] 0x00401dbf: jmp dword ptr [0x402024]
[1] 0x2190c500: F IsProcessorFeaturePresent(ProcessorFeature = 0x17) = 0x1
[1] 0x0040146f: test eax, eax
[1] 0x00401471: je 7
[1] 0x00401473: push 2
[1] 0x00401475: pop ecx
[1] 0x00401476: int 0x29
[1] 0x00401478: mov dword ptr [0x403118], eax
[1] 0x0040147d: mov dword ptr [0x403114], ecx
[1] 0x00401483: mov dword ptr [0x403110], edx
[1] 0x00401489: mov dword ptr [0x40310c], ebx
[1] 0x0040148f: mov dword ptr [0x403108], esi
[1] 0x00401495: mov dword ptr [0x403104], edi
[1] 0x0040149b: mov word ptr [0x403130], ss
[1] 0x004014a2: mov word ptr [0x403124], cs
[1] 0x004014a9: mov word ptr [0x403100], ds
[1] 0x004014b0: mov word ptr [0x4030fc], es
[1] 0x004014b7: mov word ptr [0x4030f8], fs
[1] 0x004014be: mov word ptr [0x4030f4], gs
[1] 0x004014c5: pushfd 
[1] 0x004014c6: pop dword ptr [0x403128]
[1] 0x004014cc: mov eax, dword ptr [ebp]
[1] 0x004014cf: mov dword ptr [0x40311c], eax
[1] 0x004014d4: mov eax, dword ptr [ebp + 4]
[1] 0x004014d7: mov dword ptr [0x403120], eax
[1] 0x004014dc: lea eax, [ebp + 8]
[1] 0x004014df: mov dword ptr [0x40312c], eax
[1] 0x004014e4: mov eax, dword ptr [ebp - 0x324]
[1] 0x004014ea: mov dword ptr [0x403068], 0x10001
[1] 0x004014f4: mov eax, dword ptr [0x403120]
[1] 0x004014f9: mov dword ptr [0x403024], eax
[1] 0x004014fe: mov dword ptr [0x403018], 0xc0000409
[1] 0x00401508: mov dword ptr [0x40301c], 1
[1] 0x00401512: mov dword ptr [0x403028], 1
[1] 0x0040151c: push 4
[1] 0x0040151e: pop eax
[1] 0x0040151f: imul eax, eax, 0
[1] 0x00401522: mov dword ptr [eax + 0x40302c], 2
[1] 0x0040152c: push 4
[1] 0x0040152e: pop eax
[1] 0x0040152f: imul eax, eax, 0
[1] 0x00401532: mov ecx, dword ptr [0x403000]
[1] 0x00401538: mov dword ptr [ebp + eax - 8], ecx
[1] 0x0040153c: push 4
[1] 0x0040153e: pop eax
[1] 0x0040153f: shl eax, 0
[1] 0x00401542: mov ecx, dword ptr [0x403004]
[1] 0x00401548: mov dword ptr [ebp + eax - 8], ecx
[1] 0x0040154c: push 0x402100
[1] 0x00401551: call 0xfffffee6
[1] 0x00401437: push ebp
[1] 0x00401438: mov ebp, esp
[1] 0x0040143a: push 0
[1] 0x0040143c: call dword ptr [0x402030]
[1] 0x2190fef0: F SetUnhandledExceptionFilter(lpTopLevelExceptionFilter = 0x0) = 0x4
[1] 0x00401442: push dword ptr [ebp + 8]
[1] 0x00401445: call dword ptr [0x402034]
[1] 0x21927950: F UnhandledExceptionFilter(ExceptionInfo = 0x402100) = 0x1
[1] 0x0040144b: push 0xc0000409
[1] 0x00401450: call dword ptr [0x40202c]
[1] 0x219138c0: P GetCurrentProcess() = 0x1
[1] 0x20122cb0: P GetCurrentProcess() = 0x1
[1] 0x20122cb3: ret 
[1] 0x00401456: push eax
[1] 0x00401457: call dword ptr [0x402028]
[1] 0x21910690: F TerminateProcess(hProcess = 0xffffffff, uExitCode = 0xc0000409) = 0xffffffff
```

## Verbose-Register mode [-vv]
Binee's verbose mode can also print out the registers and parts of the stack along for each instruction.
```
---
eax -->  0xb0010000 = 0x0
ebx -->  0x00000000
ecx -->  0x0040142d
edx -->  0x0040142d
edi -->  0x0040142d
esi -->  0x0040142d
ebp -->  0xb0010000 = 0x0
esp -->  0xb7ff0000 = 0x0
eip -->  0x0040142d
         0xb7ff0028 = 0x0
         0xb7ff0024 = 0x0
         0xb7ff0020 = 0x0
         0xb7ff001c = 0x0
         0xb7ff0018 = 0x0
         0xb7ff0014 = 0x0
         0xb7ff0010 = 0x0
         0xb7ff000c = 0x0
         0xb7ff0008 = 0x0
         0xb7ff0004 = 0x0
esp -->  0xb7ff0000 = 0x0
         0xb7fefffc = 0x0
         0xb7fefff8 = 0x0
         0xb7fefff4 = 0x0
         0xb7fefff0 = 0x0
         0xb7feffec = 0x0
         0xb7feffe8 = 0x0
         0xb7feffe4 = 0x0
         0xb7feffe0 = 0x0
         0xb7feffdc = 0x0
         0xb7feffd8 = 0x0
[1] 0x0040142d: call 0x3f4
---
eax -->  0xb0010000 = 0x0
ebx -->  0x00000000
ecx -->  0x0040142d
edx -->  0x0040142d
edi -->  0x0040142d
esi -->  0x0040142d
ebp -->  0xb0010000 = 0x0
esp -->  0xb7fefffc = 0x401432
eip -->  0x00401821
         0xb7ff0024 = 0x0
         0xb7ff0020 = 0x0
         0xb7ff001c = 0x0
         0xb7ff0018 = 0x0
         0xb7ff0014 = 0x0
         0xb7ff0010 = 0x0
         0xb7ff000c = 0x0
         0xb7ff0008 = 0x0
         0xb7ff0004 = 0x0
         0xb7ff0000 = 0x0
esp -->  0xb7fefffc = 0x401432
         0xb7fefff8 = 0x0
         0xb7fefff4 = 0x0
         0xb7fefff0 = 0x0
         0xb7feffec = 0x0
         0xb7feffe8 = 0x0
         0xb7feffe4 = 0x0
         0xb7feffe0 = 0x0
         0xb7feffdc = 0x0
         0xb7feffd8 = 0x0
         0xb7feffd4 = 0x0
[1] 0x00401821: mov ecx, dword ptr [0x403000]
...
---
eax -->  0xffffffff
ebx -->  0x00000020
ecx -->  0x152c8d18
edx -->  0xb7feff11 = 0x206c6c65
edi -->  0x00403380
esi -->  0xb0000000 = 0x0
ebp -->  0xb7fefbcc = 0xb7fefefc
esp -->  0xb7fefbc0 = 0x40145d
eip -->  0x2196d690
         0xb7fefbe8 = 0x0
         0xb7fefbe4 = 0x0
         0xb7fefbe0 = 0x0
         0xb7fefbdc = 0x0
         0xb7fefbd8 = 0x0
         0xb7fefbd4 = 0x402100
         0xb7fefbd0 = 0x401556
         0xb7fefbcc = 0xb7fefefc
         0xb7fefbc8 = 0xc0000409
         0xb7fefbc4 = 0xffffffff
esp -->  0xb7fefbc0 = 0x40145d
         0xb7fefbbc = 0x0
         0xb7fefbb8 = 0x0
         0xb7fefbb4 = 0x0
         0xb7fefbb0 = 0x0
         0xb7fefbac = 0x0
         0xb7fefba8 = 0x0
         0xb7fefba4 = 0x0
         0xb7fefba0 = 0x0
         0xb7fefb9c = 0x0
         0xb7fefb98 = 0x0
[1] 0x2196d690: F TerminateProcess(hProcess = 0xffffffff, uExitCode = 0xc0000409) = 0xffffffff

```


