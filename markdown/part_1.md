# A trip through the Graphics Pipeline 2011, part 1 | The ryg blog

Source: https://fgiesen.wordpress.com/2011/07/01/a-trip-through-the-graphics-pipeline-2011-part-1/

*This post is part of the series [“A trip through the Graphics Pipeline 2011”](https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/).*

*이 글은 [“A trip through the Graphics Pipeline 2011”](https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/) 시리즈의 일부입니다.*

It’s been awhile since I posted something here, and I figured I might use this spot to explain some general points about graphics hardware and software as of 2011; you can find functional descriptions of what the graphics stack in your PC does, but usually not the “how” or “why”; I’ll try to fill in the blanks without getting too specific about any particular piece of hardware. I’m going to be mostly talking about DX11-class hardware running D3D9/10/11 on Windows, because that happens to be the (PC) stack I’m most familiar with – not that the API details etc. will matter much past this first part; once we’re actually on the GPU it’s all native commands.

여기에 글을 올린 지 꽤 시간이 지났는데, 이 공간을 활용해 2011년 기준의 graphics hardware와 software에 대한 전반적인 내용을 설명해보고자 합니다. PC의 graphics stack이 무엇을 하는지에 대한 기능적 설명은 찾을 수 있지만, 보통 “어떻게” 또는 “왜”에 대한 설명은 없습니다. 특정 hardware에 너무 치우치지 않으면서 그 빈틈을 채워보겠습니다. 주로 Windows에서 D3D9/10/11을 실행하는 DX11-class hardware에 대해 이야기할 것인데, 이것이 제가 가장 익숙한 (PC) stack이기 때문입니다. API 세부 사항 등은 이 첫 번째 파트 이후에는 그다지 중요하지 않으며, 일단 GPU에 올라가면 모든 것은 native command로 처리됩니다.

### The application

This is your code. These are also your bugs. Really. Yes, the API runtime and the driver have bugs, but this is not one of them. Now go fix it already.

이것은 당신의 코드입니다. 그리고 이것은 당신의 버그이기도 합니다. 정말로요. 물론 API runtime과 driver에도 버그는 있지만, 지금 이 문제는 그게 아닙니다. 이제 가서 고치세요.

### The API runtime

You make your resource creation / state setting / draw calls to the API. The API runtime keeps track of the current state your app has set, validates parameters and does other error and consistency checking, manages user-visible resources, may or may not validate shader code and shader linkage (or at least D3D does, in OpenGL this is handled at the driver level) maybe batches work some more, and then hands it all over to the graphics driver – more precisely, the user-mode driver.

당신은 resource 생성 / state 설정 / draw call을 API에 전달합니다. API runtime은 앱이 설정한 현재 state를 추적하고, 매개변수를 검증하며, 그 외 오류 및 일관성 검사를 수행하고, 사용자에게 보이는 resource를 관리하며, shader 코드와 shader linkage를 검증하기도 합니다 (적어도 D3D는 그렇게 하며, OpenGL에서는 driver 수준에서 처리됩니다). 그런 다음 작업을 일부 더 묶어서 graphics driver, 더 정확히는 user-mode driver에 넘깁니다.

### The user-mode graphics driver (or UMD)

This is where most of the “magic” on the CPU side happens. If your app crashes because of some API call you did, it will usually be in here :). It’s called “nvd3dum.dll” (NVidia) or “atiumd\*.dll” (AMD). As the name suggests, this is user-mode code; it’s running in the same context and address space as your app (and the API runtime) and has no elevated privileges whatsoever. It implements a lower-level API (the DDI) that is called by D3D; this API is fairly similar to the one you’re seeing on the surface, but a bit more explicit about things like memory management and such.

CPU 측면에서 대부분의 “마법”이 일어나는 곳입니다. 어떤 API 호출 때문에 앱이 충돌한다면, 보통 이 안에서 발생합니다 :). NVidia의 경우 “nvd3dum.dll”, AMD의 경우 “atiumd\*.dll”이라고 불립니다. 이름에서 알 수 있듯이, 이것은 user-mode 코드입니다. 앱(및 API runtime)과 동일한 context 및 address space에서 실행되며 어떠한 높은 권한도 가지지 않습니다. D3D가 호출하는 하위 수준 API인 DDI를 구현합니다. 이 API는 표면적으로 보이는 것과 상당히 유사하지만, memory management 등에 대해 좀 더 명시적입니다.

This module is where things like shader compilation happen. D3D passes a pre-validated shader token stream to the UMD – i.e. it’s already checked that the code is valid in the sense of being syntactically correct and obeying D3D constraints (using the right types, not using more textures/samplers than available, not exceeding the number of available constant buffers, stuff like that). This is compiled from HLSL code and usually has quite a number of high-level optimizations (various loop optimizations, dead-code elimination, constant propagation, predicating ifs etc.) applied to it – this is good news since it means the driver benefits from all these relatively costly optimizations that have been performed at compile time. However, it also has a bunch of lower-level optimizations (such as register allocation and loop unrolling) applied that drivers would rather do themselves; long story short, this usually just gets immediately turned into a intermediate representation (IR) and then compiled some more; shader hardware is close enough to D3D bytecode that compilation doesn’t need to work wonders to give good results (and the HLSL compiler having done some of the high-yield and high-cost optimizations already definitely helps), but there’s still lots of low-level details (such as HW resource limits and scheduling constraints) that D3D neither knows nor cares about, so this is not a trivial process.

이 모듈은 shader compilation과 같은 작업이 이루어지는 곳입니다. D3D는 사전 검증된 shader token stream을 UMD에 전달합니다. 즉, 코드가 구문적으로 올바르고 D3D 제약 조건(올바른 타입 사용, 사용 가능한 것보다 많은 texture/sampler 미사용, 사용 가능한 constant buffer 수 초과 금지 등)을 준수한다는 점에서 이미 유효성이 검사된 상태입니다. 이것은 HLSL 코드로부터 컴파일되며, 보통 다양한 루프 최적화, dead-code elimination, constant propagation, if문 predication 등의 고수준 최적화가 많이 적용되어 있습니다. 이는 컴파일 시점에 수행된 상대적으로 비용이 큰 최적화들로부터 driver가 이득을 얻는다는 의미에서 좋은 소식입니다. 그러나 register allocation이나 loop unrolling 같은 저수준 최적화들은 driver가 직접 수행하고 싶어하는 것들이기도 합니다. 요약하자면, 이것은 보통 즉시 intermediate representation(IR)으로 변환된 뒤 추가로 컴파일됩니다. shader hardware는 D3D bytecode와 충분히 가깝기 때문에 컴파일이 놀라운 성능을 발휘하지 않아도 좋은 결과를 낼 수 있습니다(HLSL 컴파일러가 이미 고효율·고비용 최적화 일부를 수행해 준 덕분이기도 합니다). 그러나 D3D가 알지도, 신경 쓰지도 않는 HW resource 제한이나 scheduling 제약 같은 저수준 세부 사항들이 여전히 많이 남아 있으므로, 이 과정은 결코 사소하지 않습니다.

And of course, if your app is a well-known game, programmers at NV/AMD have probably looked at your shaders and wrote hand-optimized replacements for their hardware – though they better produce the same results lest there be a scandal :). These shaders get detected and substituted by the UMD too. You’re welcome.

물론, 당신의 앱이 잘 알려진 게임이라면, NV/AMD의 프로그래머들이 이미 당신의 shader를 살펴보고 자사 hardware에 맞게 수작업으로 최적화된 대체 버전을 작성했을 가능성이 높습니다. 물론 스캔들이 나지 않으려면 동일한 결과를 내야 합니다 :). 이러한 shader는 UMD에 의해 감지되어 교체됩니다. 천만에요.

More fun: Some of the API state may actually end up being compiled into the shader – to give an example, relatively exotic (or at least infrequently used) features such as texture borders are probably not implemented in the texture sampler, but emulated with extra code in the shader (or just not supported at all). This means that there’s sometimes multiple versions of the same shader floating around, for different combinations of API states.

더 흥미로운 점: 일부 API state는 실제로 shader 안에 컴파일되어 포함될 수도 있습니다. 예를 들어, texture border처럼 비교적 독특한(혹은 적어도 자주 사용되지 않는) 기능들은 texture sampler에 구현되어 있지 않고, shader 안의 추가 코드로 에뮬레이션되거나 아예 지원되지 않을 수 있습니다. 이 때문에 API state의 다양한 조합에 따라 동일한 shader의 여러 버전이 존재하기도 합니다.

Incidentally, this is also the reason why you’ll often see a delay the first time you use a new shader or resource; a lot of the creation/compilation work is deferred by the driver and only executed when it’s actually necessary (you wouldn’t believe how much unused crap some apps create!). Graphics programmers know the other side of the story – if you want to make sure something is actually created (as opposed to just having memory reserved), you need to issue a dummy draw call that uses it to “warm it up”. Ugly and annoying, but this has been the case since I first started using 3D hardware in 1999 – meaning, it’s pretty much a fact of life by this point, so get used to it. :)

덧붙여, 이것이 바로 새로운 shader나 resource를 처음 사용할 때 종종 지연이 발생하는 이유이기도 합니다. 생성/컴파일 작업의 상당 부분이 driver에 의해 지연되다가 실제로 필요할 때에야 실행됩니다 (일부 앱이 얼마나 많은 쓸모없는 것들을 생성하는지 믿기 어려울 정도입니다!). Graphics 프로그래머들은 그 반대 상황도 잘 압니다. 무언가가 실제로 생성되었는지(단순히 메모리만 예약된 것이 아니라) 확인하려면, 해당 resource를 사용하는 더미 draw call을 발행하여 “워밍업”해야 합니다. 보기 좋지 않고 귀찮은 일이지만, 1999년에 처음 3D hardware를 사용하기 시작한 이래로 이래왔습니다. 즉, 이미 삶의 한 부분이 되었으니 익숙해지시기 바랍니다. :)

Anyway, moving on. The UMD also gets to deal with fun stuff like all the D3D9 “legacy” shader versions and the fixed function pipeline – yes, all of that will get faithfully passed through by D3D. The 3.0 shader profile ain’t that bad (it’s quite reasonable in fact), but 2.0 is crufty and the various 1.x shader versions are seriously whack – remember 1.3 pixel shaders? Or, for that matter, the fixed-function vertex pipeline with vertex lighting and such? Yeah, support for all that’s still there in D3D and the guts of every modern graphics driver, though of course they just translate it to newer shader versions by now (and have been doing so for quite some time).

어쨌든, 계속 진행하겠습니다. UMD는 D3D9의 “레거시” shader 버전과 fixed function pipeline 같은 흥미로운 것들도 처리해야 합니다. 네, 그 모든 것이 D3D를 통해 충실히 전달됩니다. shader profile 3.0은 그리 나쁘지 않습니다(사실 꽤 합리적입니다). 하지만 2.0은 낡았고, 다양한 1.x shader 버전들은 정말 엉망입니다. 1.3 pixel shader가 기억나시나요? 아니면 vertex lighting이 있는 fixed-function vertex pipeline은요? 네, 그 모든 것에 대한 지원이 D3D와 모든 현대 graphics driver의 내부에 여전히 존재합니다. 물론 지금은 그것들을 새로운 shader 버전으로 변환하는 방식으로 처리하고 있지만요(꽤 오래전부터 그렇게 해왔습니다).

Then there’s things like memory management. The UMD will get things like texture creation commands and need to provide space for them. Actually, the UMD just suballocates some larger memory blocks it gets from the KMD (kernel-mode driver); actually mapping and unmapping pages (and managing which part of video memory the UMD can see, and conversely which parts of system memory the GPU may access) is a kernel-mode privilege and can’t be done by the UMD.

그리고 memory management 같은 것도 있습니다. UMD는 texture 생성 명령 같은 것을 받아 그것을 위한 공간을 제공해야 합니다. 실제로 UMD는 KMD(kernel-mode driver)로부터 받은 더 큰 메모리 블록을 서브할당할 뿐입니다. 페이지를 실제로 매핑하고 언매핑하는 것(그리고 UMD가 볼 수 있는 video memory의 어느 부분을 관리하고, 반대로 GPU가 접근할 수 있는 system memory의 어느 부분을 관리하는 것)은 kernel-mode 권한이 필요한 작업으로 UMD가 할 수 없습니다.

But the UMD can do things like [swizzling textures](https://fgiesen.wordpress.com/2011/01/17/texture-tiling-and-swizzling/) (unless the GPU can do this in hardware, usually using 2D blitting units not the real 3D pipeline) and schedule transfers between system memory and (mapped) video memory and the like. Most importantly, it can also write command buffers (or “DMA buffers” – I’ll be using these two names interchangeably) once the KMD has allocated them and handed them over. A command buffer contains, well, commands :). All your state-changing and drawing operations will be converted by the UMD into commands that the hardware understands. As will a lot of things you don’t trigger manually – such as uploading textures and shaders to video memory.

하지만 UMD는 [texture swizzling](https://fgiesen.wordpress.com/2011/01/17/texture-tiling-and-swizzling/) 같은 작업을 수행할 수 있습니다(GPU가 hardware에서 이것을 처리할 수 없는 경우, 보통 실제 3D pipeline이 아닌 2D blitting unit을 사용합니다). 또한 system memory와 (매핑된) video memory 간의 전송을 스케줄링하는 작업도 수행합니다. 가장 중요한 것은, KMD가 할당하고 넘겨준 command buffer(또는 “DMA buffer” – 이 두 용어를 같은 의미로 사용하겠습니다)를 작성할 수 있다는 점입니다. command buffer에는, 뭐, 명령들이 담겨 있습니다 :). 당신의 모든 state 변경 및 드로잉 작업은 UMD에 의해 hardware가 이해할 수 있는 명령으로 변환됩니다. 수동으로 트리거하지 않는 많은 것들, 예를 들어 texture와 shader를 video memory에 업로드하는 것도 마찬가지입니다.

In general, drivers will try to put as much of the actual processing into the UMD as possible; the UMD is user-mode code, so anything that runs in it doesn’t need any costly kernel-mode transitions, it can freely allocate memory, farm work out to multiple threads, and so on – it’s just a regular DLL (even though it’s loaded by the API, not directly by your app). This has advantages for driver development too – if the UMD crashes, the app crashes with it, but not the whole system; it can just be replaced while the system is running (it’s just a DLL!); it can be debugged with a regular debugger; and so on. So it’s not only efficient, it’s also convenient.

일반적으로 driver는 실제 처리 작업을 최대한 UMD에 넣으려고 합니다. UMD는 user-mode 코드이므로, 그 안에서 실행되는 모든 것은 비용이 큰 kernel-mode 전환이 필요 없고, 자유롭게 메모리를 할당하거나 여러 스레드에 작업을 분산할 수 있습니다. 이것은 그저 일반 DLL에 불과합니다(앱이 직접 로드하는 것이 아니라 API가 로드하지만요). driver 개발 측면에서도 장점이 있습니다. UMD가 충돌하면 앱도 함께 충돌하지만, 시스템 전체가 다운되지는 않습니다. 시스템이 실행 중인 상태에서도 교체할 수 있고(그냥 DLL이니까요!), 일반 디버거로 디버깅할 수 있습니다. 따라서 효율적일 뿐만 아니라 편리하기도 합니다.

But there’s a big elephant in the room that I haven’t mentioned yet.

하지만 아직 언급하지 않은 중요한 문제가 있습니다.

### Did I say “user-mode driver”? I meant “user-mode drivers”.

As said, the UMD is just a DLL. Okay, one that happens to have the blessing of D3D and a direct pipe to the KMD, but it’s still a regular DLL, and in runs in the address space of its calling process.

앞서 말했듯이, UMD는 그저 DLL에 불과합니다. D3D의 승인을 받고 KMD와 직접 연결된 특별한 DLL이긴 하지만, 여전히 일반적인 DLL이며 호출한 프로세스의 address space에서 실행됩니다.

But we’re using multi-tasking OSes nowadays. In fact, we have been for some time.

하지만 오늘날 우리는 멀티태스킹 OS를 사용하고 있습니다. 사실, 꽤 오래전부터 그래왔습니다.

This “GPU” thing I keep talking about? That’s a shared resource. There’s only one that drives your main display (even if you use SLI/Crossfire). Yet we have multiple apps that try to access it (and pretend they’re the only ones doing it). This doesn’t just work automatically; back in The Olden Days, the solution was to only give 3D to one app at a time, and while that app was active, all others wouldn’t have access. But that doesn’t really cut it if you’re trying to have your windowing system use the GPU for rendering. Which is why you need some component that arbitrates access to the GPU and allocates time-slices and such.

제가 계속 이야기하는 “GPU”라는 것은 공유 resource입니다. 메인 디스플레이를 구동하는 것은 하나뿐입니다(SLI/Crossfire를 사용하더라도). 그러나 여러 앱이 GPU에 접근하려 하며, 마치 자신만 그 resource를 사용하는 것처럼 동작합니다. 이것이 자동으로 해결되지는 않습니다. 예전 방식은 한 번에 하나의 앱에만 3D 접근 권한을 주고, 그 앱이 활성화된 동안에는 다른 앱들이 접근할 수 없었습니다. 하지만 windowing system이 렌더링을 위해 GPU를 사용해야 하는 경우에는 이 방법이 통하지 않습니다. 그래서 GPU 접근을 중재하고 time-slice를 할당하는 구성 요소가 필요합니다.

### Enter the scheduler.

This is a system component – note the “the” is somewhat misleading; I’m talking about the graphics scheduler here, not the CPU or IO schedulers. This does exactly what you think it does – it arbitrates access to the 3D pipeline by time-slicing it between different apps that want to use it. A context switch incurs, at the very least, some state switching on the GPU (which generates extra commands for the command buffer) and possibly also swapping some resources in and out of video memory. And of course only one process gets to actually submit commands to the 3D pipe at any given time.

이것은 시스템 구성 요소입니다. “the”라는 표현이 다소 오해를 유발할 수 있는데, 여기서는 CPU나 IO 스케줄러가 아닌 graphics 스케줄러를 말하는 것입니다. 이것은 당신이 생각하는 그대로의 역할을 합니다. 즉, 3D pipeline을 사용하려는 여러 앱 사이에서 time-slicing을 통해 접근을 중재합니다. context switch는 최소한 GPU에서의 일부 state 전환(command buffer에 추가 명령을 생성)을 수반하며, 경우에 따라 일부 resource를 video memory 안팎으로 스왑하기도 합니다. 물론 어느 한 시점에서 3D pipe에 실제로 명령을 제출할 수 있는 프로세스는 하나뿐입니다.

You’ll often find console programmers complaining about the fairly high-level, hands-off nature of PC 3D APIs, and the performance cost this incurs. But the thing is that 3D APIs/drivers on PC really have a more complex problem to solve than console games – they really do need to keep track of the full current state for example, since someone may pull the metaphorical rug from under them at any moment! They also work around broken apps and try to fix performance problems behind their backs; this is a rather annoying practice that no-one’s happy with, certainly including the driver authors themselves, but the fact is that the business perspective wins here; people expect stuff that runs to continue running (and doing so smoothly). You just won’t win any friends by yelling “BUT IT’S WRONG!” at the app and then sulking and going through an ultra-slow path.

콘솔 프로그래머들이 PC 3D API의 비교적 고수준이고 직접 제어가 어려운 특성, 그리고 그로 인한 성능 비용에 대해 불평하는 것을 종종 볼 수 있습니다. 하지만 실제로 PC의 3D API/driver는 콘솔 게임보다 더 복잡한 문제를 해결해야 합니다. 예를 들어, 누군가가 언제든지 비유적으로 발 밑의 양탄자를 잡아당길 수 있기 때문에 현재 전체 state를 항상 추적해야 합니다! 또한 문제 있는 앱들을 우회하고 몰래 성능 문제를 해결하려 합니다. 이는 driver 작성자들 자신을 포함해 누구도 좋아하지 않는 꽤 불편한 관행이지만, 사실 비즈니스 관점이 우선시됩니다. 사람들은 실행되던 것이 계속 실행되기를(그것도 부드럽게) 기대합니다. 앱에 “그건 틀렸어!”라고 소리치고 삐진 채 극도로 느린 경로로 가는 방식으로는 누구의 호감도 얻을 수 없습니다.

Anyway, on with the pipeline. Next stop: Kernel mode!

어쨌든, pipeline을 계속 살펴봅시다. 다음 목적지: Kernel mode!

### The kernel-mode driver (KMD)

This is the part that actually deals with the hardware. There may be multiple UMD instances running at any one time, but there’s only ever one KMD, and if that crashes, then boom you’re dead – used to be “blue screen” dead, but by now Windows actually knows how to kill a crashed driver and reload it (progress!). As long as it happens to be just a crash and not some kernel memory corruption at least – if that happens, all bets are off.

이것은 실제로 hardware를 처리하는 부분입니다. 어느 시점에서든 여러 UMD 인스턴스가 실행 중일 수 있지만, KMD는 항상 하나뿐입니다. 만약 KMD가 충돌하면 즉사입니다. 예전에는 “블루스크린”으로 끝났지만, 이제 Windows는 충돌한 driver를 종료하고 다시 로드하는 방법을 알고 있습니다(발전이죠!). 물론 단순한 충돌이 아니라 kernel 메모리 손상이 발생했다면, 그때는 어떤 보장도 없습니다.

The KMD deals with all the things that are just there once. There’s only one GPU memory, even though there’s multiple apps fighting over it. Someone needs to call the shots and actually allocate (and map) physical memory. Similarly, someone must initialize the GPU at startup, set display modes (and get mode information from displays), manage the hardware mouse cursor (yes, there’s HW handling for this, and yes, you really only get one! :), program the HW watchdog timer so the GPU gets reset if it stays unresponsive for a certain time, respond to interrupts, and so on. This is what the KMD does.

KMD는 시스템에 하나밖에 없는 모든 것들을 처리합니다. 여러 앱이 서로 차지하려 하더라도 GPU 메모리는 하나뿐입니다. 누군가가 실제로 물리적 메모리를 할당(및 매핑)하는 결정을 내려야 합니다. 마찬가지로, 시작 시 GPU를 초기화하고, 디스플레이 모드를 설정하며(디스플레이로부터 모드 정보를 가져오고), hardware 마우스 커서를 관리하고(네, 이것도 HW에서 처리합니다. 그리고 정말로 하나뿐입니다! :)), GPU가 일정 시간 동안 응답이 없을 때 재설정되도록 HW watchdog 타이머를 프로그래밍하고, 인터럽트에 응답하는 등의 작업을 해야 합니다. 이것이 KMD가 하는 일입니다.

There’s also this whole content protection/DRM bit about setting up a protected/DRM’ed path between a video player and the GPU so no the actual precious decoded video pixels aren’t visible to any dirty user-mode code that might do awful forbidden things like dump them to disk (…whatever). The KMD has some involvement in that too.

또한 video player와 GPU 사이에 보호된/DRM이 적용된 경로를 설정하는 content protection/DRM 관련 작업도 있습니다. 이는 소중하게 디코딩된 video pixel이 디스크에 덤프하는 것과 같은 끔찍하고 금지된 일을 할 수 있는 더러운 user-mode 코드에 노출되지 않도록 하기 위함입니다(…뭐, 그런 것들이요). KMD는 이 부분에도 일부 관여합니다.

Most importantly for us, the KMD manages the *actual* command buffer. You know, the one that the hardware actually consumes. The command buffers that the UMD produces aren’t the real deal – as a matter of fact, they’re just random slices of GPU-addressable memory. What actually happens with them is that the UMD finishes them, submits them to the scheduler, which then waits until that process is up and then passes the UMD command buffer on to the KMD. The KMD then writes a call to command buffer into the main command buffer, and depending on whether the GPU command processor can read from main memory or not, it may also need to DMA it to video memory first. The main command buffer is usually a (quite small) [ring buffer](https://fgiesen.wordpress.com/2010/12/14/ring-buffers-and-queues/) – the only thing that ever gets written there is system/initialization commands and calls to the “real”, meaty 3D command buffers.

우리에게 가장 중요한 것은, KMD가 *실제* command buffer를 관리한다는 점입니다. hardware가 실제로 소비하는 그 command buffer 말입니다. UMD가 생성하는 command buffer는 진짜가 아닙니다. 사실, 그것들은 GPU가 주소 지정 가능한 메모리의 임의의 조각에 불과합니다. 실제로 일어나는 일은 UMD가 command buffer를 완성한 후 스케줄러에 제출하면, 스케줄러는 해당 프로세스의 차례가 될 때까지 기다렸다가 UMD의 command buffer를 KMD에 전달합니다. 그러면 KMD는 메인 command buffer에 해당 command buffer에 대한 호출을 기록합니다. GPU command processor가 메인 메모리에서 읽을 수 있는지 여부에 따라, 먼저 DMA를 통해 video memory로 전송해야 할 수도 있습니다. 메인 command buffer는 보통 (매우 작은) [ring buffer](https://fgiesen.wordpress.com/2010/12/14/ring-buffers-and-queues/)입니다. 여기에는 시스템/초기화 명령과 “진짜” 실질적인 3D command buffer에 대한 호출만 기록됩니다.

But this is still just a buffer in memory right now. Its position is known to the graphics card – there’s usually a read pointer, which is where the GPU is in the main command buffer, and a write pointer, which is how far the KMD has written the buffer yet (or more precisely, how far it has *told* the GPU it has written yet). These are hardware registers, and they are memory-mapped – the KMD updates them periodically (usually whenever it submits a new chunk of work)…

하지만 지금 이것은 여전히 메모리상의 buffer일 뿐입니다. 그 위치는 graphics card에 알려져 있습니다. 보통 read pointer(GPU가 메인 command buffer에서 현재 어디까지 읽었는지)와 write pointer(KMD가 buffer를 어디까지 작성했는지, 더 정확히는 어디까지 작성했다고 GPU에 *알렸는지*)가 있습니다. 이것들은 hardware register이며 memory-mapped 방식으로 되어 있습니다. KMD는 이를 주기적으로 업데이트합니다(보통 새 작업 묶음을 제출할 때마다)…

### The bus

…but of course that write doesn’t go directly to the graphics card (at least unless it’s integrated on the CPU die!), since it needs to go through the bus first – usually PCI Express these days. DMA transfers etc. take the same route. This doesn’t take very long, but it’s yet another stage in our journey. Until finally…

…물론 그 쓰기 동작이 graphics card로 직접 전달되지는 않습니다(적어도 CPU die에 통합된 경우가 아니라면요!). 먼저 버스를 통과해야 하기 때문입니다. 요즘은 보통 PCI Express를 통합니다. DMA 전송 등도 같은 경로를 거칩니다. 그리 오래 걸리지는 않지만, 이것도 우리의 여정에서 또 하나의 단계입니다. 그리고 마침내…

### The command processor!

This is the frontend of the GPU – the part that actually reads the commands the KMD writes. I’ll continue from here in the next installment, since this post is long enough already :)

이것은 GPU의 프론트엔드입니다. KMD가 작성한 명령을 실제로 읽는 부분입니다. 이 글이 이미 충분히 길어졌으므로, 다음 편에서 여기서부터 이어가겠습니다 :)

### Small aside: OpenGL

OpenGL is fairly similar to what I just described, except there’s not as sharp a distinction between the API and UMD layer. And unlike D3D, the (GLSL) shader compilation is not handled by the API at all, it’s all done by the driver. An unfortunate side effect is that there are as many GLSL frontends as there are 3D hardware vendors, all of them basically implementing the same spec, but with their own bugs and idiosyncrasies. Not fun. And it also means that the drivers have to do all the optimizations themselves whenever they get to see the shaders – including expensive optimizations. The D3D bytecode format is really a cleaner solution for this problem – there’s only one compiler (so no slightly incompatible dialects between different vendors!) and it allows for some costlier data-flow analysis than you would normally do.

OpenGL은 제가 방금 설명한 것과 상당히 유사하지만, API와 UMD 레이어 사이의 구분이 그만큼 뚜렷하지 않습니다. 그리고 D3D와 달리, (GLSL) shader compilation은 API에서 전혀 처리되지 않고 모두 driver가 담당합니다. 불행한 부작용은 3D hardware 벤더 수만큼 많은 GLSL 프론트엔드가 존재한다는 것입니다. 이들은 모두 기본적으로 동일한 spec을 구현하지만, 각자의 버그와 특이성을 가지고 있습니다. 유쾌하지 않은 일이죠. 또한 이것은 driver가 shader를 볼 때마다 비용이 큰 최적화를 포함한 모든 최적화를 스스로 수행해야 함을 의미합니다. D3D bytecode 형식은 이 문제에 대해 훨씬 깔끔한 해결책입니다. 컴파일러가 하나뿐이므로(벤더 간의 미묘하게 호환되지 않는 방언이 없습니다!) 일반적으로 수행하는 것보다 더 비용이 큰 data-flow 분석도 가능합니다.

### Omissions and simplifcations

This is just an overview; there’s tons of subtleties that I glossed over. For example, there’s not just one scheduler, there’s multiple implementations (the driver can choose); there’s the whole issue of how synchronization between CPU and GPU is handled that I didn’t explain at all so far. And so on. And I might have forgotten something important – if so, please tell me and I’ll fix it! But now, bye and hopefully see you next time.

이것은 단순한 개요이며, 제가 대충 넘어간 수많은 세부 사항들이 있습니다. 예를 들어, 스케줄러는 하나가 아니라 여러 구현이 있습니다(driver가 선택할 수 있습니다). CPU와 GPU 간의 동기화가 어떻게 처리되는지에 대한 문제도 아직 전혀 설명하지 않았습니다. 기타 등등. 중요한 것을 빠뜨렸을 수도 있습니다. 그렇다면 알려주시면 수정하겠습니다! 이제 마치겠습니다. 다음 번에 다시 만나요.