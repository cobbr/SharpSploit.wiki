**NOTE: This design page is a work-in-progress. This notice will be removed when the design is finalized.**

# Process Injection Library

In an effort to provide tool developers with a modular platform for building tools, we are adding a process injection library into SharpSploit. This project arose out of frustration with many open-source C2 Frameworks that rely on hard-coded, noisy injection techniques. When that functionality is blocked by AV, the operator of the tool has no way to adapt short of rewriting their toolset. By providing a modular, object-oriented platform tool designers should be able to mix-and-match techniques; hopefully even expose such choices to the operator so that they may choose how their tool works at runtime. Rather than merging the complete library at once, we have provided this design as a reference for people wishing to expand on the library. We will build it iteratively, adding new allocation and injection techniques over time. Techniques that we wish to add are listed below, but feel free to submit PRs beyond our suggestions.

From a tool designer's perspective they should be able to call `Injector.Inject(AllocationType alloc, InjectionType technique, PayloadType payload`). Each of those Type classes are base classes. We implement subclasses for each of them that provide the appropriate logic. The Inject function uses the specified allocation technique to make the payload available to the target process, then calls the InjectionType subclass's `ExecutePayload(Process proc, PayloadType payload)` function to run the payload. Each InjectionType subclass implements functionality for different subclasses of PayloadType. If the injection technique doesn't support a particular payload type, it returns a `PayloadTypeNotSupported` exception. If it does, then it will run the payload, using whatever options were specified when the InjectionType object was instantiated.

## SharpSploit.Execution.Injection

### Base Classes
* `InjectionType`: Base class for injection techniques.
* `AllocationType`: Base class for allocation techniques.
* `PayloadType`: Base class for types of payloads.
* `VariantType`: Base class for variants of injection techniques.

#### Injection Types
SharpSploit uses the [Strategy](https://en.wikipedia.org/wiki/Strategy_pattern) design pattern for specifying the injection algorithm. Each `InjectionType` class implements the `Inject(PayloadType payload, VariantType variant, Process process)` method. For each type of payload supported, they implement a version of the method specifying that PayloadType in the function prototype. The `VariantType` objects also follow this pattern, where they implement the `Inject(PayloadType payload, Process process)` method for each type of payload that they support.

* `RemoteThreadInject`: Creates a new thread in the target process. 
* `APCInject`: Queues an Asynchronous Procedure Call (APC) on a thread in the target process.
* `ThreadHijackInject`: Hijacks a thread in the target process to execute your payload. Uses the Suspend, Inject, Resume (SIR) method to restore the process to its original state after injection.

#### Allocation Types
* `SectionMapAlloc`: Provide the payload to the target process by creating a Section, mapping it to the current process, writing the payload to the locally mapped view, unmapping it, then mapping the section to the target.
* `VirtualMemAlloc`: Provide the payload to the target process through the classes `VirtualAllocEx` + `WriteProcessMemory` allocation technique. Allocate virtual memory in the target process, and then write the payload directly to the newly available memory. 

#### Payload Types
* `PICPayload`: Position-Independent-Code (shellcode) that may be executed directly without the use of any loader or runtime.
* `ReflectiveDLLPayload`: A DLL designed to be injected reflectively according to Stephen Fewer's Reflective DLL Injection technique. The unmanaged DLL must export the `ReflectiveLoader` function.

#### Exceptions
* `PayloadTypeNotSupportedException`: Returned when an `InjectionType` or `VariantType` does not support a particular `PayloadType`. 
 
## Submission Guidelines

In general, every class/technique should provide as many options as possible. If you are asking yourself, "Should I hardcode this, or provide it as an option to the user?" then you should probably just go with the latter.

AllocationType subclasses should ALWAYS expose an option that allows the user to choose the permissions of the memory containing the payload. Hint, there are already values in `Execution.Win32.WinNT` for each permission (read, write, execute, etc.)

Each InjectionType is essentially a technique relying on a specific set/sequence of API calls that allows code to be executed in arbitrary processes. They should implement at least three variants. Each variant is rated for Reliability and OpSec. One that is High Reliability, Low Opsec; one that is Medium on both; and one that is Low Reliability, High Opsec. Ideally, they should also provide modularity for each _variant._ We should also develop a way to "mark" each variant with a rating for OpSec & Reliability.

When implementing a new PayloadType subclass, be sure to also update/add appropriate InjectionType subclasses with functionality to inject those payloads! Don't add a `ReflectiveDLL` payload type without any code for injecting Reflective DLLs. ;-) 

The three techniques that we wish to provide at minimum are:
1) Remote Thread Creation
2) APC Injection
3) Thread Hijacking (Suspend, Inject, Resume)

Feel free to add more injection techniques. :-)

# Remote Thread Creation:
1) Create a thread in the target process using `NtCreateThreadEx` and a start address of your payload.
2) Create a suspended thread in the target process using `NtCreateThreadEx` with a start address of `RtlExitUserThread`. Queue APC on the thread. Resume the thread. The shellcode should execute. Less covert than normal APC injection because a remote thread is created, but less suspicious than normal remote thread creation because the created thread has a legitimate start address.
3) Create a suspended thread in the target process using `NtCreateThreadEx` and a valid start address, such as `RtlUserThreadStart`. Hijack it using `NtSetThreadContext` to execute your payload in memory of the remote process.


# APC Injection:
1) Attempt to find alertable threads using AtomBombing. Inject into a random alertable thread in the target process if there are multiple. Default Option.
2) Attempt to find alertable threads using context analysis. Inject into a random alertable thread.
3) Queue APC on all threads in the target process. Highly reliable, but not OpSec friendly.

May replace option 2 with: Queue APC on a random thread without performing an detection for an alertable state. Not reliable, but very quiet. 

Refer to Modexp's blog post [Windows Process Injection: Asynchronous Procedure Call (APC)](https://modexp.wordpress.com/2019/08/27/process-injection-apc/) as a reference.

# Thread Hijacking:
Have options for what event to resume the hijacked thread on. Either use a timer, dynamically add some PIC to the payload to run it in a new thread using CreateThread, or dynamically add some PIC to the payload to use some sort of Windows event/mutex.

1) Hijack a random thread in the target process using `NtSetThreadContext`. After the event is triggered, restore the original context and resume it. Moderately safe and reliable.
2) Only hijack suspended threads in the target process. If there are multiple suspended threads, choose a random one. If there are no suspended threads, do nothing. After the event is triggered, restore the original context and resume it. OpSec safe, but not reliable.
3) Suspend all threads. Pick a random one, and hijack it. After the event is triggered, restore the original context and resume it. This is not as OpSec safe, but is reliable for execution.

# Progress:

The initial class design will be merged soon. After that, we can track subclasses that contributors choose to add.