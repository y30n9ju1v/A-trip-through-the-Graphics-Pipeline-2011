# A trip through the Graphics Pipeline 2011, part 2 | The ryg blog

Source: https://fgiesen.wordpress.com/2011/07/02/a-trip-through-the-graphics-pipeline-2011-part-2/

*This post is part of the series ["A trip through the Graphics Pipeline 2011"](https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/).*

*이 글은 ["A trip through the Graphics Pipeline 2011"](https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/) 시리즈의 일부입니다.*

### Not so fast.

### 잠깐, 그렇게 빠르지 않습니다.

In the previous part I explained the various stages that your 3D rendering commands go through on a PC before they actually get handed off to the GPU; short version: it's more than you think. I then finished by name-dropping the command processor and how it actually finally does something with the command buffer we meticulously prepared. Well, how can I say this – I lied to you. We'll indeed be meeting the command processor for the first time in this installment, but remember, all this command buffer stuff goes through memory – either system memory accessed via PCI Express, or local video memory. We're going through the pipeline in order, so before we get to the command processor, let's talk memory for a second.

이전 파트에서는 3D 렌더링 명령이 PC에서 GPU로 실제로 전달되기까지 거치는 여러 단계들을 설명했습니다. 요약하자면, 생각보다 훨씬 복잡한 과정입니다. 그리고 글을 마무리하면서 command processor를 언급하며, 우리가 정성스럽게 준비한 command buffer로 마침내 무언가를 실제로 처리한다고 했습니다. 그런데, 어떻게 말해야 할까요 — 사실 거짓말을 했습니다. 이번 파트에서 command processor를 처음으로 만나게 되는 것은 사실이지만, command buffer와 관련된 모든 것은 결국 메모리를 통해 전달된다는 점을 기억해야 합니다 — PCI Express를 통해 접근하는 시스템 메모리이거나 로컬 비디오 메모리입니다. pipeline 순서대로 진행하고 있으므로, command processor에 도달하기 전에 잠시 메모리에 대해 이야기해 보겠습니다.

### The memory subsystem

### 메모리 서브시스템

GPUs don't have your regular memory subsystem – it's different from what you see in general-purpose CPUs or other hardware, because it's designed for very different usage patterns. There's two fundamental ways in which a GPU's memory subsystem differs from what you see in a regular machine:

GPU는 일반적인 메모리 서브시스템을 갖고 있지 않습니다 — 범용 CPU나 다른 하드웨어에서 볼 수 있는 것과는 다릅니다. 매우 상이한 사용 패턴을 위해 설계되었기 때문입니다. GPU의 메모리 서브시스템이 일반적인 시스템과 근본적으로 다른 두 가지 측면이 있습니다:

The first is that GPU memory subsystems are *fast*. Seriously fast. A Core i7 2600K will hit maybe 19 GB/s memory bandwidth – on a good day. With tail wind. Downhill. A GeForce GTX 480, on the other hand, has a total memory bandwidth of close to 180 GB/s – nearly an order of magnitude difference! Whoa.

첫 번째는 GPU 메모리 서브시스템이 *빠르다*는 것입니다. 정말로 빠릅니다. Core i7 2600K는 최상의 조건에서 약 19 GB/s의 메모리 대역폭을 달성할 수 있습니다. 반면 GeForce GTX 480의 경우 총 메모리 대역폭이 180 GB/s에 근접합니다 — 거의 한 자릿수(10배)의 차이입니다! 놀랍습니다.

The second is that GPU memory subsystems are *slow*. Seriously slow. A cache miss to main memory on a Nehalem (first-generation Core i7) takes about 140 cycles if you multiply the [memory latency as given by AnandTech](http://www.anandtech.com/show/2542/5) by the clock rate. The GeForce GTX 480 I mentioned previously has a [memory access latency of 400-800 clocks](http://www.stanford.edu/dept/ICME/docs/seminars/Rennich-2011-04-25.pdf). So let's just say that, measured in cycles, the GeForce GTX 480 has a bit more than 4x the average memory latency of a Core i7. Except that Core i7 I just mentioned is clocked at 2.93GHz, whereas GTX 480 shader clock is 1.4 GHz – that's it, another 2x right there. Woops – again, nearly an order of magnitude difference! Wait, something funny is going on here. My common sense is tingling. This must be one of those trade-offs I keep hearing about in the news!

두 번째는 GPU 메모리 서브시스템이 *느리다*는 것입니다. 정말로 느립니다. Nehalem(1세대 Core i7)에서 메인 메모리에 대한 cache miss는 [AnandTech이 제공하는 메모리 지연 시간](http://www.anandtech.com/show/2542/5)에 클럭 속도를 곱하면 약 140 사이클이 걸립니다. 앞서 언급한 GeForce GTX 480은 [메모리 접근 지연 시간이 400~800 클럭](http://www.stanford.edu/dept/ICME/docs/seminars/Rennich-2011-04-25.pdf)에 달합니다. 사이클 단위로 측정하면, GeForce GTX 480의 평균 메모리 지연 시간은 Core i7의 약 4배를 살짝 넘습니다. 그런데 앞서 언급한 Core i7은 2.93GHz로 동작하는 반면, GTX 480의 shader 클럭은 1.4 GHz입니다 — 이것만으로도 추가적인 2배 차이가 납니다. 이런 — 다시 한번 거의 한 자릿수(10배)의 차이입니다! 잠깐, 뭔가 이상하게 돌아가고 있습니다. 직감이 뭔가를 감지하고 있습니다. 이것이 바로 뉴스에서 자주 듣던 그 trade-off인가 봅니다!

Yep – GPUs get a massive increase in bandwidth, but they pay for it with a massive increase in latency (and, it turns out, a sizable hit in power draw too, but that's beyond the scope of this article). This is part of a general pattern – GPUs are all about throughput over latency; don't wait for results that aren't there yet, do something else instead!

맞습니다 — GPU는 대역폭에서 엄청난 이점을 얻는 대신, 그 대가로 엄청난 지연 시간을 감수합니다(그리고 전력 소비에도 상당한 영향이 있지만, 이는 이 글의 범위를 벗어납니다). 이것은 일반적인 패턴의 일부입니다 — GPU는 latency보다 throughput을 우선시합니다. 아직 결과가 나오지 않았다면 기다리지 말고, 다른 작업을 먼저 수행하세요!

That's almost all you need to know about GPU memory, except for one general DRAM tidbit that will be important later on: DRAM chips are organized as a 2D grid – both logically and physically. There's (horizontal) row lines and (vertical) column lines. At each intersection between such lines is a transistor and a capacitor; if at this point you want to know how to actually build memory from these ingredients, [Wikipedia is your friend](http://en.wikipedia.org/wiki/DRAM#Operation_principle). Anyway, the salient point here is that the address of a location in DRAM is split into a row address and a column address, and DRAM reads/writes internally always end up accessing all columns in the given row at the same time. What this means is that it's much cheaper to access a swath of memory that maps to exactly one DRAM row than it is to access the same amount of memory spread across multiple rows. Right now this may seem like just a random bit of DRAM trivia, but this will become important later on; in other words, pay attention: this will be on the exam. But to tie this up with the figures in the previous paragraphs, just let me note that you can't reach those peak memory bandwidth figures above by just reading a few bytes all over memory; if you want to saturate memory bandwidth, you better do it one full DRAM row at a time.

이것이 GPU 메모리에 대해 알아야 할 거의 전부입니다. 단, 나중에 중요해질 DRAM에 관한 일반적인 내용이 하나 더 있습니다. DRAM 칩은 논리적으로도, 물리적으로도 2D 격자 형태로 구성되어 있습니다. (수평) row 라인과 (수직) column 라인이 있으며, 각 교차점에는 트랜지스터와 커패시터가 존재합니다. 이 구성 요소들로 실제로 메모리를 어떻게 만드는지 알고 싶다면 [Wikipedia를 참고하세요](http://en.wikipedia.org/wiki/DRAM#Operation_principle). 핵심은 DRAM의 주소가 row 주소와 column 주소로 나뉘며, DRAM 읽기/쓰기는 내부적으로 항상 해당 row의 모든 column에 동시에 접근한다는 것입니다. 이는 하나의 DRAM row에 해당하는 메모리 영역에 접근하는 것이 동일한 양의 메모리가 여러 row에 분산되어 있을 때보다 훨씬 저렴하다는 의미입니다. 지금은 그냥 DRAM 관련 잡지식처럼 보일 수 있지만, 나중에 중요하게 다뤄질 내용입니다. 다시 말해, 주의를 기울이세요: 이건 시험에 나올 겁니다. 앞의 수치와 연결 짓자면, 메모리 여기저기서 몇 바이트씩 읽는 것으로는 앞서 언급한 최대 메모리 대역폭을 달성할 수 없습니다. 메모리 대역폭을 최대로 활용하고 싶다면, 한 번에 DRAM row 하나씩 처리하는 방식으로 접근해야 합니다.

### The PCIe host interface

### PCIe 호스트 인터페이스

From a graphics programmer standpoint, this piece of hardware isn't super-interesting. Actually, the same probably goes for a GPU hardware architect too. The thing is, you still start caring about it once it's so slow that it's a bottleneck. So what you do is get good people on it to do it properly, to make sure that doesn't happen. Other than that, well, this gives the CPU read/write access to video memory and a bunch of GPU registers, the GPU read/write access to (a portion of) main memory, and everyone a headache because the latency for all these transactions is even worse than memory latency because the signals have to go out of the chip, into the slot, travel a bit across the mainboard then get to someplace in the CPU about a week later (or that's how it feels compared to the CPU/GPU speeds anyway). The bandwidth is decent though – up to about 8GB/s (theoretical) peak aggregate bandwidth across the 16-lane PCIe 2.0 connections that most GPUs use right now, so between half and a third of the aggregate CPU memory bandwidth; that's a usable ratio. And unlike earlier standards like AGP, this is a symmetrical point-to-point link – that bandwidth goes both directions; AGP had a fast channel from the CPU to the GPU, but not the other way round.

그래픽스 프로그래머의 관점에서 이 하드웨어는 그다지 흥미롭지 않습니다. GPU 하드웨어 아키텍트에게도 마찬가지일 것입니다. 다만, 이것이 너무 느려서 병목 지점이 되면 비로소 신경 쓰게 됩니다. 그래서 하는 일은 유능한 인력을 투입해 이 부분을 제대로 설계하여 그런 상황이 발생하지 않도록 하는 것입니다. 그 외에 이 인터페이스는 CPU에게 비디오 메모리와 다수의 GPU 레지스터에 대한 읽기/쓰기 접근을 제공하고, GPU에게는 (일부) 메인 메모리에 대한 읽기/쓰기 접근을 제공합니다. 그리고 모든 사람에게 두통을 안겨주는데, 이 모든 트랜잭션의 지연 시간이 일반 메모리 지연보다도 훨씬 나쁘기 때문입니다. 신호가 칩을 나가 슬롯으로 들어가고, 메인보드를 가로질러 CPU의 어딘가에 도달하는 데 약 일주일이 걸리는 것처럼 느껴집니다(CPU/GPU의 속도 기준으로 보면 실제로 그렇게 느껴집니다). 그래도 대역폭 자체는 나쁘지 않습니다 — 현재 대부분의 GPU가 사용하는 16-lane PCIe 2.0 연결에서 이론적 최대 총 대역폭은 약 8GB/s로, CPU 메모리 대역폭의 절반에서 3분의 1 수준입니다. 사용 가능한 비율입니다. 또한 AGP 같은 이전 표준과 달리, 이는 대칭적 point-to-point 링크로, 대역폭이 양방향으로 동일하게 제공됩니다. AGP는 CPU에서 GPU 방향의 빠른 채널만 있었고, 반대 방향은 그렇지 않았습니다.

### Some final memory bits and pieces

### 메모리에 관한 마지막 이야기들

Honestly, we're *very very* close to actually seeing 3D commands now! So close you can almost taste them. But there's one more thing we need to get out of the way first. Because now we have two kinds of memory – (local) video memory and mapped system memory. One is about a day's worth of travel to the north, the other is a week's journey to the south along the PCI Express highway. Which road do we pick?

솔직히 말하면, 이제 실제 3D 명령들을 보는 것이 *매우 매우* 가까워졌습니다! 거의 손에 닿을 것 같습니다. 하지만 그 전에 한 가지 더 짚고 넘어가야 할 것이 있습니다. 이제 우리에게는 두 종류의 메모리가 있기 때문입니다 — (로컬) 비디오 메모리와 매핑된 시스템 메모리. 하나는 북쪽으로 하루 정도 걸리는 거리에 있고, 다른 하나는 PCI Express 고속도로를 따라 남쪽으로 일주일이 걸리는 거리에 있습니다. 어느 길을 선택해야 할까요?

The easiest solution: Just add an extra address line that tells you which way to go. This is simple, works just fine and has been done plenty of times. Or maybe you're on a unified memory architecture, like some game consoles (but not PCs). In that case, there's no choice; there's just *the memory*, which is where you go, period. If you want something fancier, you add a MMU (memory management unit), which gives you a fully virtualized address space and allows you to pull nice tricks like having frequently accessed parts of a texture in video memory (where they're fast), some other parts in system memory, and most of it not mapped at all – to be conjured up from thing air, or, more usually, by a magic disk read that will only take about 50 years or so – and by the way, this is not hyperbole; if you stay with the "memory access = 1 day" metaphor, that's really how long a single HD read takes. A quite fast one at that. Disks suck. But I digress.

가장 쉬운 해결책은 어느 방향으로 갈지를 알려주는 추가 주소 라인을 하나 더 두는 것입니다. 단순하고 잘 동작하며, 여러 차례 사용되어 온 방법입니다. 또는 일부 게임 콘솔처럼(PC는 아니지만) 통합 메모리 아키텍처를 사용하고 있을 수도 있습니다. 이 경우에는 선택의 여지가 없습니다. 그냥 *메모리*가 있고, 그곳으로 가면 됩니다. 끝입니다. 더 정교한 방법을 원한다면 MMU(memory management unit)를 추가할 수 있는데, 이를 통해 완전히 가상화된 주소 공간을 확보하고 다음과 같은 멋진 트릭을 쓸 수 있습니다. 자주 접근하는 texture의 일부는 빠른 비디오 메모리에, 다른 일부는 시스템 메모리에, 그리고 나머지 대부분은 아예 매핑하지 않은 채로 두다가 필요할 때 마법처럼 — 보통은 마법 같은 디스크 읽기로 — 불러오는 것입니다. 그 읽기는 약 50년 정도밖에 걸리지 않습니다. 과장이 아닙니다. "메모리 접근 = 하루"라는 비유를 유지한다면, 디스크 한 번 읽는 데 실제로 그 정도가 걸립니다. 꽤 빠른 디스크 기준으로도요. 디스크는 정말 느립니다. 그런데 이야기가 옆으로 샜네요.

So, MMU. It also allows you to defragment your video memory address space without having to actually copy stuff around when you start running out of video memory. Nice thing, that. And it makes it much easier to have multiple processes share the same GPU. It's definitely allowed to have one, but I'm not actually sure if it's a requirement or not, even though it's certainly really nice to have (anyone care to help me out here? I'll update the article if I get clarification on this, but tbh right now I just can't be arsed to look it up). Anyway, a MMU/virtual memory is not really something you can just add on the side (not in an architecture with caches and memory consistency concerns anyway), but it really isn't specific to any particular stage – I have to mention it somewhere, so I just put it here.

그러니, MMU로 돌아와서, MMU는 비디오 메모리가 부족해지기 시작할 때 실제로 데이터를 복사하지 않고도 비디오 메모리 주소 공간을 디프래그멘테이션할 수 있게 해줍니다. 꽤 유용한 기능입니다. 또한 여러 프로세스가 동일한 GPU를 공유하기 훨씬 쉬워집니다. MMU를 갖추는 것은 분명히 허용되지만, 필수 요건인지는 확실하지 않습니다. 분명히 있으면 좋은 기능이긴 하지만요(여기서 도움을 주실 분 계신가요? 명확한 정보를 얻으면 이 글을 업데이트하겠습니다. 솔직히 지금은 직접 찾아볼 마음이 없습니다). 어쨌든, MMU/가상 메모리는 그냥 곁다리로 추가할 수 있는 것이 아닙니다(cache와 메모리 일관성 문제가 있는 아키텍처에서는 더더욱 그렇습니다). 그리고 특정 파이프라인 단계에만 해당하는 것이 아니라 — 어딘가에서 언급해야 해서 여기에 넣었습니다.

There's also a DMA engine that can copy memory around without having to involve any of our precious 3D hardware/shader cores. Usually, this can at least copy between system memory and video memory (in both directions). It often can also copy from video memory to video memory (and if you have to do any VRAM defragmenting, this is a useful thing to have). It usually can't do system memory to system memory copies, because this is a GPU, not a memory copying unit – do your system memory copies on the CPU where they don't have to pass through PCIe in both directions!

또한 소중한 3D 하드웨어/shader 코어를 개입시키지 않고도 메모리를 복사할 수 있는 DMA 엔진이 있습니다. 일반적으로 이 엔진은 최소한 시스템 메모리와 비디오 메모리 사이의 복사를(양방향으로) 수행할 수 있습니다. 비디오 메모리에서 비디오 메모리로의 복사도 가능한 경우가 많습니다(VRAM 디프래그멘테이션이 필요할 때 유용합니다). 보통 시스템 메모리에서 시스템 메모리로의 복사는 지원하지 않는데, 이 장치는 GPU이지 메모리 복사 유닛이 아니기 때문입니다 — 시스템 메모리 복사는 PCIe를 양방향으로 통과할 필요가 없는 CPU에서 수행하세요!

**Update**: I've drawn a [picture](http://www.farbrausch.de/~fg/gpu/gpu_memory.jpg) (link since this layout is too narrow to put big diagrams in the text). This also shows some more details – by now your GPU has multiple memory controllers, each of which controls multiple memory banks, with a fat hub in the front. Whatever it takes to get that bandwidth. :)

**업데이트**: [그림](http://www.farbrausch.de/~fg/gpu/gpu_memory.jpg)을 그렸습니다(본문에 큰 다이어그램을 넣기에는 레이아웃이 너무 좁아서 링크로 대신합니다). 이 그림에는 몇 가지 세부 정보도 포함되어 있습니다 — 이제 GPU에는 여러 개의 memory controller가 있고, 각 controller는 여러 memory bank를 제어하며, 앞단에 큰 허브가 있습니다. 그 대역폭을 얻기 위해 필요한 것은 무엇이든 하는 것입니다. :)

Okay, checklist. We have a command buffer prepared on the CPU. We have the PCIe host interface, so the CPU can actually tell us about this, and write its address to some register. We have the logic to turn that address into a load that will actually return data – if it's from system memory it goes through PCIe, if we decide we'd rather have the command buffer in video memory, the KMD can set up a DMA transfer so neither the CPU nor the shader cores on the GPU need to actively worry about it. And then we can get the data from our copy in video memory through the memory subsystem. All paths accounted for, we're set and finally ready to look at some commands!

자, 체크리스트를 확인해 봅시다. CPU에서 준비한 command buffer가 있습니다. PCIe 호스트 인터페이스가 있어서 CPU가 이를 GPU에 알리고 해당 주소를 레지스터에 쓸 수 있습니다. 그 주소를 실제로 데이터를 반환하는 로드 명령으로 변환하는 로직도 있습니다 — 시스템 메모리에서 오는 경우 PCIe를 통해 처리되고, command buffer를 비디오 메모리에 두기로 결정했다면 KMD가 DMA 전송을 설정하여 CPU도 GPU의 shader 코어도 이를 능동적으로 신경 쓸 필요가 없게 합니다. 그런 다음 비디오 메모리에 복사된 데이터를 메모리 서브시스템을 통해 가져올 수 있습니다. 모든 경로를 확인했습니다. 이제 준비가 되었고 마침내 명령들을 살펴볼 차례입니다!

### At long last, the command processor!

### 드디어, command processor!

Our discussion of the command processor starts, as so many things do these days, with a single word:

command processor에 대한 논의는 요즘 많은 것들이 그러하듯, 한 단어로 시작됩니다:

"Buffering…"

"버퍼링 중…"

As mentioned above, both of our memory paths leading up to here are high-bandwidth but also high-latency. For most later bits in the GPU pipeline, the method of choice to work around this is to run lots of independent threads. But in this case, we only have a single command processor that needs to chew through our command buffer in order (since this command buffer contains things such as state changes and rendering commands that need to be executed in the right sequence). So we do the next best thing: Add a large enough buffer and prefetch far enough ahead to avoid hiccups.

앞서 언급했듯이, 지금까지의 두 메모리 경로는 모두 고대역폭이지만 동시에 고지연 특성을 지닙니다. GPU pipeline의 이후 단계 대부분에서 이를 극복하는 방법은 많은 독립 thread를 실행하는 것입니다. 그러나 이 경우에는 command buffer를 순서대로 처리해야 하는 단일 command processor만 있습니다(이 command buffer에는 올바른 순서로 실행되어야 하는 상태 변경 및 렌더링 명령 같은 것들이 포함되어 있기 때문입니다). 그래서 차선책을 사용합니다. 충분히 큰 버퍼를 추가하고 끊김 현상을 방지하기 위해 충분히 앞서 prefetch하는 것입니다.

From that buffer, it goes to the actual command processing front end, which is basically a state machine that knows how to parse commands (with a hardware-specific format). Some commands deal with 2D rendering operations – unless there's a separate command processor for 2D stuff and the 3D frontend never even sees it. Either way, there's still dedicated 2D hardware hidden on modern GPUs, just as there's a VGA chip somewhere on that die that still supports text mode, 4-bit/pixel bit-plane modes, smooth scrolling and all that stuff. Good luck finding any of that on the die without a microscope. Anyway, that stuff exists, but henceforth I shall not mention it again. :) Then there's commands that actually hand some primitives to the 3D/shader pipe, woo-hoo! I'll take about them in upcoming parts. There's also commands that go to the 3D/shader pipe but never render anything, for various reasons (and in various pipeline configurations); these are up even later.

그 버퍼에서 데이터는 실제 command 처리 프론트 엔드로 전달됩니다. 이는 기본적으로 (하드웨어 특정 형식의) 명령을 파싱하는 방법을 아는 상태 기계입니다. 일부 명령은 2D 렌더링 작업을 처리합니다 — 2D 전용 별도의 command processor가 있어 3D 프론트 엔드가 이를 전혀 보지 못하는 경우가 아니라면요. 어느 쪽이든, 현대 GPU에는 여전히 전용 2D 하드웨어가 숨어 있습니다. 마치 해당 다이 어딘가에 텍스트 모드, 4비트/픽셀 비트 플레인 모드, 부드러운 스크롤링 등을 여전히 지원하는 VGA 칩이 있는 것처럼요. 현미경 없이는 그것을 다이에서 찾는 건 행운을 빌어야 합니다. 어쨌든, 그런 것들은 존재하지만, 앞으로는 다시 언급하지 않겠습니다. :) 그런 다음 실제로 3D/shader pipe에 primitives를 전달하는 명령들이 있습니다, 만세! 이에 대해서는 다음 파트에서 다루겠습니다. 또한 다양한 이유로(그리고 다양한 pipeline 구성에서) 3D/shader pipe로 가지만 아무것도 렌더링하지 않는 명령들도 있습니다. 이것들은 더 나중에 다룹니다.

Then there's commands that change state. As a programmer, you think of them as just changing a variable, and that's basically what happens. But a GPU is a massively parallel computer, and you can't just change a global variable in a parallel system and hope that everything works out OK – if you can't guarantee that everything will work by virtue of some invariant you're enforcing, there's a bug and you will hit it eventually. There's several popular methods, and basically all chips use different methods for different types of state.

그 다음으로는 상태를 변경하는 명령들이 있습니다. 프로그래머 입장에서는 단순히 변수 하나를 바꾸는 것으로 생각하기 쉽고, 기본적으로 그런 일이 일어나는 것은 맞습니다. 하지만 GPU는 대규모 병렬 컴퓨터입니다. 병렬 시스템에서 전역 변수를 그냥 변경하고 모든 것이 잘 될 것이라고 기대할 수는 없습니다 — 어떤 불변 조건을 통해 모든 것이 올바르게 동작함을 보장할 수 없다면, 버그가 생기고 결국 그 버그에 부딪히게 됩니다. 여러 가지 방법이 있으며, 기본적으로 모든 칩은 상태 유형에 따라 다른 방법을 사용합니다.

* Whenever you change a state, you require that all pending work that might refer to that state be finished (i.e. basically a partial pipeline flush). Historically, this is how graphics chips handled most state changes – it's simple and not that costly if you have a low number of batches, few triangles and a short pipeline. Alas, batch and triangle counts have gone up and pipelines have gotten long, so the cost for this type of approach has shot up. It's still alive and kicking for stuff that's either changed infrequently (a dozen partial pipeline flushes aren't that big a deal over the course of a whole frame) or just too expensive/difficult to implement with more specific schemes though.

* 상태를 변경할 때마다, 해당 상태를 참조할 수 있는 보류 중인 모든 작업이 완료되도록 요구합니다(즉, 기본적으로 부분적인 pipeline flush). 역사적으로 그래픽 칩은 대부분의 상태 변경을 이 방식으로 처리했습니다 — 배치 수가 적고, 삼각형이 적으며, pipeline이 짧다면 단순하고 비용이 그리 크지 않습니다. 하지만 배치 및 삼각형 수가 증가하고 pipeline이 길어지면서 이 접근 방식의 비용이 급격히 올라갔습니다. 그럼에도 불구하고, 변경 빈도가 낮은 것(프레임 전체 동안 수십 번의 부분 pipeline flush는 큰 문제가 아닙니다)이나 더 구체적인 방식으로 구현하기에 너무 비싸거나 어려운 것에 대해서는 여전히 이 방법이 사용됩니다.

* You can make hardware units completely stateless. Just pass the state change command through up to the stage that cares about it; then have that stage append the current state to everything it sends downstream, every cycle. It's not stored anywhere – but it's always around, so if some pipeline stage wants to look at a few bits in the state it can, because they're passed in (and then passed on to the next stage). If your state happens to be just a few bits, this is fairly cheap and practical. If it happens to be the full set of active textures along with texture sampling state, not so much.

* 하드웨어 유닛을 완전히 stateless하게 만들 수 있습니다. 상태 변경 명령을 해당 상태에 관심 있는 단계까지 통과시킨 다음, 그 단계가 매 사이클마다 하류로 전송하는 모든 것에 현재 상태를 덧붙이도록 합니다. 어디에도 저장되지 않지만 항상 존재하므로, 어떤 pipeline 단계가 상태의 몇 비트를 확인하고 싶다면 입력으로 전달되기 때문에 가능합니다(그리고 다음 단계로 전달됩니다). 상태가 단 몇 비트라면 이것은 비교적 저렴하고 실용적입니다. 그러나 활성 텍스처의 전체 세트와 texture sampling 상태까지 포함한다면, 그다지 실용적이지 않습니다.

* Sometimes storing just one copy of the state and having to flush every time that stage changes serializes things too much, but things would really be fine if you had two copies (or maybe four?) so your state-setting frontend could get a bit ahead. Say you have enough registers ("slots") to store two versions of every state, and some active job references slot 0. You can safely modify slot 1 without stopping that job, or otherwise interfering with it at all. Now you don't need to send the whole state around through the pipeline – only a single bit per command that selects whether to use slot 0 or 1. Of course, if both slot 0 and 1 are busy by the time a state change command is encountered, you still have to wait, but you can get one step ahead. The same technique works with more than two slots.

* 때로는 상태의 복사본을 하나만 저장하고 해당 단계가 변경될 때마다 flush해야 하는 방식이 직렬화를 너무 심하게 만들지만, 두 개(또는 네 개?)의 복사본이 있다면 상태 설정 프론트엔드가 약간 앞서갈 수 있어 실제로 문제없이 동작할 수 있습니다. 모든 상태의 두 버전을 저장할 수 있는 충분한 레지스터("슬롯")가 있고 어떤 활성 작업이 슬롯 0을 참조한다고 가정해 봅시다. 해당 작업을 멈추거나 간섭하지 않고도 슬롯 1을 안전하게 수정할 수 있습니다. 이제 전체 상태를 pipeline을 통해 전달할 필요가 없습니다 — 슬롯 0 또는 1을 사용할지 선택하는 명령당 단일 비트만 있으면 됩니다. 물론 상태 변경 명령을 만났을 때 슬롯 0과 1 모두 사용 중이면 여전히 기다려야 하지만, 한 단계 앞서갈 수 있습니다. 동일한 기법이 두 개 이상의 슬롯에서도 작동합니다.

* For some things like sampler or ~~texture~~ Shader Resource View state, you could be setting very large numbers of them at the same time, but chances are you aren't. You don't want to reserve state space for 2\*128 active textures just because you're keeping track of 2 in-flight state sets so you might need it. For such cases, you can use a kind of register renaming scheme – have a pool of 128 physical texture descriptors. If someone actually needs 128 textures in one shader, then state changes are gonna be slow. (Tough break). But in the more likely case of an app using less than 20 textures, you have quite some headroom to keep multiple versions around.

* sampler나 ~~texture~~ Shader Resource View 상태 같은 것들의 경우, 동시에 매우 많은 수를 설정할 수도 있지만 실제로 그럴 가능성은 낮습니다. 진행 중인 상태 세트를 2개 추적하고 있다고 해서 2\*128개의 활성 텍스처를 위한 상태 공간을 예약하고 싶지는 않을 것입니다. 이런 경우 일종의 register renaming 방식을 사용할 수 있습니다 — 128개의 물리적 texture descriptor 풀을 갖추는 것입니다. 누군가 실제로 하나의 shader에서 128개의 텍스처가 필요하다면 상태 변경이 느려질 것입니다. (불운이지요). 하지만 앱이 20개 미만의 텍스처를 사용하는 더 일반적인 경우에는 여러 버전을 유지할 충분한 여유 공간이 있습니다.

This is not meant to be a comprehensive list – but the main point is that something that looks as simple as changing a variable in your app (and even in the UMD/KMD and the command buffer for that matter!) might actually need a nontrivial amount of supporting hardware behind it just to prevent it from slowing things down.

이것이 포괄적인 목록을 의도한 것은 아닙니다 — 하지만 핵심은 앱에서(심지어 UMD/KMD나 command buffer에서도!) 단순히 변수를 바꾸는 것처럼 보이는 작업이, 실제로는 속도 저하를 방지하기 위해 상당한 양의 지원 하드웨어를 필요로 할 수 있다는 것입니다.

### Synchronization

### 동기화

Finally, the last family of commands deals with CPU/GPU and GPU/GPU synchronization.

마지막으로, 명령의 마지막 계열은 CPU/GPU 및 GPU/GPU 동기화를 다룹니다.

Generally, all of these have the form "if event X happens, do Y". I'll deal with the "do Y" part first – there's two sensible options for what Y can be here: it can be a push-model notification where the GPU yells at the CPU to do something *right now* ("Oi! CPU! I'm entering the vertical blanking interval on display 0 right now, so if you want to flip buffers without tearing, this would be the time to do it!"), or it can be a pull-model thing where the GPU just memorizes that something happened and the CPU can later ask about it ("Say, GPU, what was the most recent command buffer fragment you started processing?" – "Let me check… sequence id 303."). The former is typically implemented using interrupts and only used for infrequent and high-priority events because interrupts are fairly expensive. All you need for the latter is some CPU-visible GPU registers and a way to write values into them from the command buffer once a certain event happens.

일반적으로 이것들은 모두 "이벤트 X가 발생하면 Y를 수행한다"는 형태를 가집니다. "Y를 수행한다" 부분을 먼저 다루겠습니다 — Y가 될 수 있는 합리적인 두 가지 옵션이 있습니다. 하나는 GPU가 CPU에게 *지금 당장* 무언가를 하도록 소리치는 push-model 알림입니다("야! CPU! 나 지금 디스플레이 0의 수직 블랭킹 구간에 들어가고 있어. 화면 찢김 없이 버퍼를 교체하고 싶다면 지금이 바로 그 순간이야!"). 다른 하나는 GPU가 무언가가 발생했다는 것을 기억해 두고 나중에 CPU가 이를 확인할 수 있는 pull-model 방식입니다("GPU야, 가장 최근에 처리를 시작한 command buffer 조각이 뭐야?" — "확인해 볼게요… 시퀀스 id 303입니다"). 전자는 일반적으로 인터럽트를 사용하여 구현되며, 인터럽트 비용이 꽤 높기 때문에 자주 발생하지 않는 고우선순위 이벤트에만 사용됩니다. 후자에는 CPU가 볼 수 있는 GPU 레지스터 몇 개와 특정 이벤트가 발생했을 때 command buffer에서 그 레지스터에 값을 쓰는 방법만 있으면 됩니다.

Say you have 16 such registers. Then you could assign `currentCommandBufferSeqId` to register 0. You assign a sequence number to every command buffer you submit to the GPU (this is in the KMD), and then at the start of each command buffer, you add a "If you get to this point in the command buffer, write to register 0". And voila, now we know which command buffer the GPU is currently chewing on! And we know that the command processor finishes commands strictly in sequence, so if the first command in command buffer 303 was executed, that means all command buffers up to and including sequence id 302 are finished and can now be reclaimed by the KMD, freed, modified, or turned into a cheesy amusement park.

16개의 그런 레지스터가 있다고 가정해 봅시다. 그러면 `currentCommandBufferSeqId`를 레지스터 0에 할당할 수 있습니다. GPU에 제출하는 모든 command buffer에 시퀀스 번호를 할당하고(이는 KMD에서 처리합니다), 각 command buffer의 시작 부분에 "command buffer의 이 지점에 도달하면 레지스터 0에 기록하라"는 명령을 추가합니다. 그러면 어떤 command buffer를 GPU가 현재 처리 중인지 알 수 있습니다! 그리고 command processor가 명령을 엄격히 순서대로 완료한다는 것을 알고 있으므로, command buffer 303의 첫 번째 명령이 실행되었다면, 시퀀스 id 302까지의 모든 command buffer가 완료된 것이고, KMD가 회수하거나 해제하거나 수정하거나 조악한 놀이공원으로 바꿀 수 있습니다.

We also now have an example of what X could be: "if you get here" – perhaps the simplest example, but already useful. Other examples are "if all shaders have finished all texture reads coming from batches before this point in the command buffer" (this marks safe points to reclaim texture/render target memory), "if rendering to all active render targets/UAVs has completed" (this marks points at which you can actually safely use them as textures), "if all operations up to this point are fully completed", and so on.

이제 X가 무엇일 수 있는지에 대한 예도 생겼습니다: "이 지점에 도달하면" — 아마도 가장 단순한 예이지만, 이미 유용합니다. 다른 예로는 "command buffer의 이 지점 이전 배치에서 발생한 모든 texture 읽기를 모든 shader가 완료하면" (이는 texture/render target 메모리를 회수하기 안전한 지점을 표시합니다), "모든 활성 render target/UAV에 대한 렌더링이 완료되면" (이는 실제로 그것들을 텍스처로 안전하게 사용할 수 있는 지점을 표시합니다), "이 지점까지 모든 작업이 완전히 완료되면" 등이 있습니다.

Such operations are usually called "fences", by the way. There's different methods of picking the values you write into the status registers, but as far as I am concerned, the only sane way to do it is to use a sequential counter for this (probably stealing some of the bits for other information). Yeah, I'm really just dropping that one piece of random information without any rationale whatsoever here, because I think you should know. I might elaborate on it in a later blog post (though not in this series) :).

그런데 이러한 연산들은 보통 "fence"라고 불립니다. 상태 레지스터에 쓰는 값을 선택하는 다양한 방법이 있지만, 제 생각에 유일하게 합리적인 방법은 이를 위해 순차 카운터를 사용하는 것입니다(아마도 일부 비트를 다른 정보를 위해 활용하면서). 아무런 근거 없이 무작위 정보를 하나 던지고 있는 것 같지만, 여러분이 알아야 한다고 생각합니다. 나중에 블로그 포스트에서(이 시리즈는 아니지만) 자세히 설명할 수도 있습니다 :).

So, we got one half of it – we can now report status back from the GPU to the CPU, which allows us to do sane memory management in our drivers (notably, we can now find out when it's safe to actually reclaim memory used for vertex buffers, command buffers, textures and other resources). But that's not all of it – there's a puzzle piece missing. What if we need to synchronize purely on the GPU side, for example? Let's go back to the render target example. We can't use that as a texture until the rendering is actually finished (and some other steps have taken place – more details on that once I get to the texturing units). The solution is a "wait"-style instruction: "Wait until register M contains value N". This can either be a compare for equality, or less-than (note you need to deal with wraparounds here!), or more fancy stuff – I'm just going with equals for simplicity. This allows us to do the render target sync before we submit a batch. It also allows us to build a full GPU flush operation: "Set register 0 to ++seqId if all pending jobs finished" / "Wait until register 0 contains seqId". Done and done. GPU/GPU synchronization: solved – and until the introduction of DX11 with Compute Shaders that have another type of more fine-grained synchronization, this was usually the *only* synchronization mechanism you had on the GPU side. For regular rendering, you simply don't need more.

이제 절반을 얻었습니다 — GPU에서 CPU로 상태를 보고할 수 있게 되었으며, 이를 통해 드라이버에서 합리적인 메모리 관리를 할 수 있습니다(특히, vertex buffer, command buffer, 텍스처 및 기타 리소스에 사용된 메모리를 실제로 회수하기 안전한 시점을 알 수 있습니다). 하지만 그것이 전부가 아닙니다 — 퍼즐 조각이 하나 빠져 있습니다. 예를 들어 순수하게 GPU 측에서만 동기화해야 하는 경우는 어떨까요? render target 예시로 돌아가 봅시다. 렌더링이 실제로 완료될 때까지(그리고 다른 몇 가지 단계가 진행될 때까지 — texturing 유닛을 다룰 때 더 자세히 설명하겠습니다) 그것을 텍스처로 사용할 수 없습니다. 해결책은 "wait" 스타일의 명령입니다: "레지스터 M이 값 N을 포함할 때까지 기다려라". 이것은 등가 비교, 미만 비교(여기서 wrap-around를 처리해야 합니다!), 또는 더 복잡한 것일 수 있습니다 — 단순함을 위해 등가만 사용하겠습니다. 이를 통해 배치를 제출하기 전에 render target 동기화를 수행할 수 있습니다. 또한 전체 GPU flush 작업을 구성할 수 있습니다: "보류 중인 모든 작업이 완료되면 레지스터 0을 ++seqId로 설정" / "레지스터 0이 seqId를 포함할 때까지 기다려라". 완료. GPU/GPU 동기화: 해결 — 그리고 더 세밀한 동기화를 지원하는 Compute Shader가 포함된 DX11이 도입되기 전까지, 이것이 GPU 측에서 사용할 수 있는 유일한 동기화 메커니즘이었습니다. 일반 렌더링의 경우 그 이상은 필요하지 않습니다.

By the way, if you can write these registers from the CPU side, you can use this the other way too – submit a partial command buffer including a wait for a particular value, and then change the register from the CPU instead of the GPU. This kind of thing can be used to implement D3D11-style multithreaded rendering where you can submit a batch that references vertex/index buffers that are still locked on the CPU side (probably being written to by another thread). You simply stuff the wait just in front of the actual render call, and then the CPU can change the contents of the register once the vertex/index buffers are actually unlocked. If the GPU never got that far in the command buffer, the wait is now a no-op; if it did, it spend some (command processor) time spinning until the data was actually there. Pretty nifty, no? Actually, you can implement this kind of thing even without CPU-writeable status registers if you can modify the command buffer after you submit it, as long as there's a command buffer "jump" instruction. The details are left to the interested reader :)

그런데, CPU 측에서 이 레지스터들에 쓸 수 있다면, 반대 방향으로도 활용할 수 있습니다 — 특정 값을 기다리는 명령을 포함한 부분적 command buffer를 제출한 다음, GPU 대신 CPU에서 레지스터를 변경하는 것입니다. 이런 방식은 D3D11 스타일의 멀티스레드 렌더링을 구현하는 데 사용될 수 있습니다. CPU 측에서 아직 잠겨 있는(아마도 다른 스레드가 쓰고 있는) vertex/index buffer를 참조하는 배치를 제출할 수 있는 방식입니다. 실제 렌더 호출 바로 앞에 wait 명령을 넣고, vertex/index buffer가 실제로 잠금 해제되면 CPU가 레지스터 내용을 변경합니다. GPU가 command buffer의 그 지점까지 아직 도달하지 않았다면 wait은 no-op이 됩니다. 이미 도달했다면 데이터가 실제로 준비될 때까지 (command processor) 시간을 들여 스핀합니다. 꽤 깔끔하지 않나요? 사실, command buffer "jump" 명령어가 있다면, CPU가 쓸 수 있는 상태 레지스터 없이도, 제출 후 command buffer를 수정할 수 있다면 이런 종류의 것을 구현할 수 있습니다. 세부 사항은 관심 있는 독자에게 남겨 두겠습니다 :)

Of course, you don't necessarily need the set register/wait register model; for GPU/GPU synchronization, you can just as simply have a "rendertarget barrier" instruction that makes sure a rendertarget is safe to use, and a "flush everything" command. But I like the set register-style model more because it kills two birds (back-reporting of in-use resources to the CPU, and GPU self-synchronization) with one well-designed stone.

물론, set register/wait register 모델이 반드시 필요한 것은 아닙니다. GPU/GPU 동기화의 경우 render target이 안전하게 사용 가능함을 보장하는 "rendertarget barrier" 명령과 "flush everything" 명령만으로도 충분히 단순하게 처리할 수 있습니다. 하지만 저는 set register 스타일의 모델을 더 선호합니다. 잘 설계된 하나의 메커니즘으로 두 가지 목표(사용 중인 리소스를 CPU에 다시 보고하는 것과 GPU 자체 동기화)를 동시에 달성하기 때문입니다.

**Update:** Here, I've drawn [a diagram](http://www.farbrausch.de/~fg/gpu/command_processor.jpg) for you. It got a bit convoluted so I'm going to lower the amount of detail in the future. The basic idea is this: The command processor has a FIFO in front, then the command decode logic, execution is handled by various blocks that communicate with the 2D unit, 3D front-end (regular 3D rendering) or shader units directly (compute shaders), then there's a block that deals with sync/wait commands (which has the publicly visible registers I talked about), and one unit that handles command buffer jumps/calls (which changes the current fetch address that goes to the FIFO). And all of the units we dispatch work to need to send us back completion events so we know when e.g. textures aren't being used anymore and their memory can be reclaimed.

**업데이트:** 여기 [다이어그램](http://www.farbrausch.de/~fg/gpu/command_processor.jpg)을 그려 두었습니다. 조금 복잡해져서 앞으로는 세부 사항을 줄일 예정입니다. 기본 아이디어는 이렇습니다: command processor 앞단에 FIFO가 있고, 그 다음으로 command decode 로직이 있습니다. 실행은 2D 유닛, 3D 프론트 엔드(일반 3D 렌더링) 또는 shader 유닛(compute shader)과 직접 통신하는 다양한 블록들이 처리합니다. 그런 다음 sync/wait 명령을 처리하는 블록(앞서 언급한 공개적으로 볼 수 있는 레지스터를 가진)이 있고, command buffer jump/call을 처리하는 유닛(FIFO로 가는 현재 fetch 주소를 변경)이 있습니다. 그리고 작업을 디스패치하는 모든 유닛은 예를 들어 텍스처가 더 이상 사용되지 않아 메모리를 회수할 수 있는 시점을 알 수 있도록 완료 이벤트를 다시 보내야 합니다.

### Closing remarks

### 마무리

Next step down is the first one doing any actual rendering work. Finally, only 3 parts into my series on GPUs, we actually start looking at some vertex data! (No, no triangles being rasterized yet. That will take some more time).

다음 단계는 실제 렌더링 작업을 처음으로 수행하는 단계입니다. 드디어, GPU에 대한 시리즈의 3번째 파트에 와서야, 실제로 일부 vertex 데이터를 살펴보기 시작합니다! (아직 삼각형 래스터화는 없습니다. 그것은 좀 더 시간이 걸릴 것입니다).

Actually, at this stage, there's already a fork in the pipeline; if we're running compute shaders, the next step would already be … running compute shaders. But we aren't, because compute shaders are a topic for later parts! Regular rendering pipeline first.

사실, 이 단계에서 이미 pipeline에 분기가 있습니다. compute shader를 실행하고 있다면 다음 단계는 이미 … compute shader 실행이 될 것입니다. 하지만 우리는 그렇지 않습니다. compute shader는 나중 파트의 주제이기 때문입니다! 먼저 일반 렌더링 pipeline을 다룹니다.

Small disclaimer: Again, I'm giving you the broad strokes here, going into details where it's necessary (or interesting), but trust me, there's a lot of stuff that I dropped for convenience (and ease of understanding). That said, I don't think I left out anything really important. And of course I might've gotten some things wrong. If you find any bugs, tell me!

간단한 면책 사항: 다시 말씀드리지만, 여기서는 큰 그림을 제시하고 필요하거나(또는 흥미로운) 곳에서만 세부 사항으로 들어갑니다. 하지만 편의를 위해(그리고 이해를 쉽게 하기 위해) 많은 것을 생략했습니다. 그럼에도 불구하고 정말 중요한 것은 빠트리지 않았다고 생각합니다. 물론 일부 내용이 잘못되었을 수도 있습니다. 오류를 발견하시면 알려주세요!

Until the next part…

다음 파트에서 만나요…
