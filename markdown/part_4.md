# A trip through the Graphics Pipeline 2011, part 4 | The ryg blog

Source: https://fgiesen.wordpress.com/2011/07/04/a-trip-through-the-graphics-pipeline-2011-part-4/

*This post is part of the series ["A trip through the Graphics Pipeline 2011"](https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/).*

*이 글은 ["A trip through the Graphics Pipeline 2011"](https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/) 시리즈의 일부입니다.*

Welcome back. Last part was about vertex shaders, with some coverage of GPU shader units in general. Mostly, they're just vector processors, but they have access to one resource that doesn't exist in other vector architectures: Texture samplers. They're an integral part of the GPU pipeline and are complicated (and interesting!) enough to warrant their own article, so here goes.

다시 오신 것을 환영합니다. 지난 파트는 vertex shader와 GPU shader unit 전반에 대한 내용이었습니다. 대부분의 경우 shader unit은 단순한 벡터 프로세서에 불과하지만, 다른 벡터 아키텍처에는 존재하지 않는 한 가지 자원에 접근할 수 있습니다. 바로 texture sampler입니다. Texture sampler는 GPU pipeline의 핵심 구성 요소이며, 그 자체로 별도의 글을 쓸 만큼 복잡하고(그리고 흥미롭고!) 합니다. 바로 시작하겠습니다.

### Texture state

Before we start with the actual texturing operations, let's have a look at the API state that drives texturing. In the D3D11 part, this is composed of 3 distinct parts:

실제 texturing 연산으로 들어가기 전에, texturing을 제어하는 API state를 살펴보겠습니다. D3D11에서는 이것이 3가지 독립적인 부분으로 구성됩니다:

1. The sampler state. Filter mode, addressing mode, max anisotropy, stuff like that. This controls how texture sampling is done in a general way.
2. The underlying texture resource. This boils down to a pointer to the raw texture bits in memory. The resource also determines whether it's a single texture or a texture array, what multisample format the texture has (if any), and the physical layout of the texture bits – i.e. at the resource level, it's not yet decided how the values in memory are to be interpreted exactly, but their memory layout is nailed down.
3. The shader resource view (SRV for short). This determines how the texture bits are to be interpreted by the sampler. In D3D10+, the resource view links to the underlying resource, so you never specify the resource explicitly.

1. Sampler state. Filter mode, addressing mode, max anisotropy 등이 여기에 해당합니다. 이는 texture sampling이 일반적으로 어떻게 수행되는지를 제어합니다.
2. 기반 texture resource. 이는 메모리상의 raw texture 비트에 대한 포인터로 귀결됩니다. Resource는 단일 texture인지 texture array인지, texture의 multisample format은 무엇인지(있는 경우), 그리고 texture 비트의 물리적 레이아웃이 무엇인지도 결정합니다. 즉, resource 수준에서는 메모리의 값이 정확히 어떻게 해석되어야 하는지는 아직 결정되지 않지만, 메모리 레이아웃은 확정되어 있습니다.
3. Shader resource view (줄여서 SRV). 이는 texture 비트를 sampler가 어떻게 해석할지를 결정합니다. D3D10+에서 resource view는 기반 resource에 연결되므로, resource를 명시적으로 지정할 필요가 없습니다.

Most of the time, you will create a texture resource with a given format, let's say RGBA, 8 bits per component, and then just create a matching SRV. But you can also create a texture as "8 bits per component, typeless" and then have several different SRVs for the same resource that read the underlying data in different formats, e.g. once as UNORM8\_SRGB (unsigned 8-bit value in sRGB space that gets mapped to float 0..1) and once as UINT8 (unsigned 8-bit integer).

대부분의 경우, 특정 format(예: 컴포넌트당 8비트 RGBA)으로 texture resource를 생성하고 그에 맞는 SRV를 만들면 됩니다. 하지만 texture를 "컴포넌트당 8비트, typeless"로 생성하고, 동일한 resource에 대해 서로 다른 format으로 데이터를 읽는 여러 SRV를 만들 수도 있습니다. 예를 들어 UNORM8\_SRGB(float 0..1로 매핑되는 sRGB 공간의 unsigned 8비트 값)와 UINT8(unsigned 8비트 정수)로 각각 읽는 식으로요.

Creating the extra SRV seems like an annoying extra step at first, but the point is that this allows the API runtime to do all type checking at SRV creation time; if you get a valid SRV back, that means the SRV and resource formats are compatible, and no further type checking needs to be done while that SRV exists. In other words, it's all about API efficiency here.

별도의 SRV를 생성하는 것이 처음에는 번거로운 추가 단계처럼 보일 수 있지만, 핵심은 이를 통해 API runtime이 SRV 생성 시점에 모든 타입 검사를 수행할 수 있다는 점입니다. 유효한 SRV를 돌려받았다면, SRV와 resource format이 호환된다는 의미이며, 이후 해당 SRV가 존재하는 동안에는 더 이상 타입 검사를 수행할 필요가 없습니다. 즉, 이는 전적으로 API 효율성에 관한 문제입니다.

Anyway, at the hardware level, what this boils down to is just a bag of state associated with a texture sampling operation – sampler state, texture/format to use, etc. – that needs to get kept somewhere (see [part 2](https://fgiesen.wordpress.com/2011/07/02/a-trip-through-the-graphics-pipeline-2011-part-2/) for an explanation of various ways to manage state in a pipelined architecture). So again, there's various methods, from "pipeline flush every time any state changes" to "just go completely stateless in the sampler and send the full set along with every texture request", with various options inbetween. It's nothing you need to worry about – this is the kind of thing where HW architects whip up a cost-benefit analysis, simulate a few workloads and then take whichever method comes out ahead – but it's worth repeating: as PC programmer, don't assume the HW adheres to any particular model.

어쨌든, 하드웨어 수준에서 이는 결국 texture sampling 연산에 연관된 state의 묶음(sampler state, 사용할 texture/format 등)을 어딘가에 보관하는 문제로 귀결됩니다(pipelined 아키텍처에서 state를 관리하는 다양한 방법에 대해서는 [part 2](https://fgiesen.wordpress.com/2011/07/02/a-trip-through-the-graphics-pipeline-2011-part-2/)를 참고하세요). 따라서 여기서도 "state가 변경될 때마다 pipeline flush"에서 "sampler를 완전히 stateless로 만들고 모든 texture 요청에 전체 set을 함께 전송"에 이르기까지 다양한 방법이 있으며, 그 사이의 여러 옵션도 존재합니다. 이는 여러분이 걱정할 필요가 없는 부분입니다. HW 아키텍트가 비용-편익 분석을 수행하고 몇 가지 workload를 시뮬레이션한 뒤 가장 유리한 방법을 선택하는 그런 종류의 문제이기 때문입니다. 하지만 한 가지는 반복해서 강조할 가치가 있습니다: PC 프로그래머로서, HW가 특정 모델을 따른다고 가정하지 마십시오.

Don't assume that texture switches are expensive – they might be fully pipelined with stateless texture samplers so they're basically free. But don't assume they're completely free either – maybe they are not fully pipelined or there's a cap on the maximum number of different sets of texture states in the pipeline at any given time. Unless you're on a console with fixed hardware (or you hand-optimize your engine for every generation of graphics HW you're targeting), there's just no way to tell. So when optimizing, do the obvious stuff – sort by material where possible to avoid unnecessary state changes and the like – which certainly saves you some API work at the very least, and then leave it at that. Don't do anything fancy based on any particular model of what the HW is doing, because it can (and will!) change in the blink of an eye between HW generations.

texture 전환이 비싸다고 가정하지 마십시오. stateless texture sampler와 함께 완전히 pipelined되어 사실상 무료일 수도 있습니다. 하지만 완전히 무료라고도 가정하지 마십시오. 완전히 pipelined되지 않았거나, 특정 시점에 pipeline에 존재할 수 있는 서로 다른 texture state 세트의 최대 수에 제한이 있을 수도 있습니다. 고정된 하드웨어를 사용하는 콘솔(혹은 타겟으로 하는 모든 세대의 graphics HW에 맞게 엔진을 직접 최적화하는 경우)이 아닌 이상, 이를 알 방법은 없습니다. 따라서 최적화할 때는 명백한 것들을 하십시오. 가능하면 material 기준으로 정렬하여 불필요한 state 변경을 피하는 등의 작업은 최소한 API 작업을 줄여줍니다. 그리고 거기서 멈추십시오. HW가 무엇을 하고 있는지에 대한 특정 모델을 기반으로 복잡한 작업을 하지 마십시오. 그 모델은 HW 세대 사이에서 순식간에 바뀔 수 있고, 실제로 바뀝니다!

### Anatomy of a texture request

So, how much information do we need to send along with a texture sample request? It depends on the texture type and which kind of sampling instruction we're using. For now, let's assume a 2D texture. What information do we need to send if we want to do a 2D texture sample with, say, up to 4x anisotropic sampling?

그렇다면 texture sample 요청과 함께 얼마나 많은 정보를 보내야 할까요? 이는 texture 유형과 사용하는 sampling 명령의 종류에 따라 다릅니다. 지금은 2D texture를 가정하겠습니다. 예를 들어 최대 4x anisotropic sampling으로 2D texture sample을 수행하려면 어떤 정보를 보내야 할까요?

* The 2D texture coordinates – 2 floats, and sticking with the D3D terminology in this series, I'm going to call them u/v and not s/t.
* The partial derivatives of u and v along the screen "x" direction: ![\frac{\partial u}{\partial x}](https://s0.wp.com/latex.php?latex=%5Cfrac%7B%5Cpartial+u%7D%7B%5Cpartial+x%7D&bg=f9f7f5&fg=444444&s=0&c=20201002), ![\frac{\partial v}{\partial x}](https://s0.wp.com/latex.php?latex=%5Cfrac%7B%5Cpartial+v%7D%7B%5Cpartial+x%7D&bg=f9f7f5&fg=444444&s=0&c=20201002).
* Similarly, we need the partial derivative in the "y" direction too: ![\frac{\partial u}{\partial y}](https://s0.wp.com/latex.php?latex=%5Cfrac%7B%5Cpartial+u%7D%7B%5Cpartial+y%7D&bg=f9f7f5&fg=444444&s=0&c=20201002), ![\frac{\partial v}{\partial y}](https://s0.wp.com/latex.php?latex=%5Cfrac%7B%5Cpartial+v%7D%7B%5Cpartial+y%7D&bg=f9f7f5&fg=444444&s=0&c=20201002).

* 2D texture 좌표 – float 2개. 이 시리즈에서는 D3D 용어를 따라 s/t가 아닌 u/v로 부르겠습니다.
* 화면 "x" 방향에 대한 u와 v의 편미분: ![\frac{\partial u}{\partial x}](https://s0.wp.com/latex.php?latex=%5Cfrac%7B%5Cpartial+u%7D%7B%5Cpartial+x%7D&bg=f9f7f5&fg=444444&s=0&c=20201002), ![\frac{\partial v}{\partial x}](https://s0.wp.com/latex.php?latex=%5Cfrac%7B%5Cpartial+v%7D%7B%5Cpartial+x%7D&bg=f9f7f5&fg=444444&s=0&c=20201002).
* 마찬가지로 "y" 방향의 편미분도 필요합니다: ![\frac{\partial u}{\partial y}](https://s0.wp.com/latex.php?latex=%5Cfrac%7B%5Cpartial+u%7D%7B%5Cpartial+y%7D&bg=f9f7f5&fg=444444&s=0&c=20201002), ![\frac{\partial v}{\partial y}](https://s0.wp.com/latex.php?latex=%5Cfrac%7B%5Cpartial+v%7D%7B%5Cpartial+y%7D&bg=f9f7f5&fg=444444&s=0&c=20201002).

So, that's 6 floats for a fairly pedestrian 2D sampling request (of the `SampleGrad` variety) – probably more than you thought. The 4 gradient values are used both for mipmap selection and to choose the size and shape of the anisotropic filtering kernel. You can also use texture sampling instructions that explicitly specify a mipmap level (in HLSL, that would be `SampleLevel`) – these don't need the gradients, just a single value containing the LOD parameter, but they also can't do anisotropic filtering – the best you'll get is trilinear! Anyway, let's stay with those 6 floats for a while. That sure seems like a lot. Do we really need to send them along with every texture request?

즉, 평범한 2D sampling 요청(`SampleGrad` 종류)에 float 6개가 필요합니다. 생각보다 많죠. 4개의 gradient 값은 mipmap 선택과 anisotropic filtering kernel의 크기 및 형태를 결정하는 데 모두 사용됩니다. mipmap 레벨을 명시적으로 지정하는 texture sampling 명령(HLSL에서는 `SampleLevel`)도 사용할 수 있습니다. 이 경우 gradient는 필요 없고 LOD 파라미터를 담은 단일 값만 필요하지만, anisotropic filtering은 불가능합니다. 최선은 trilinear입니다! 어쨌든 float 6개에 대해 좀 더 살펴보겠습니다. 꽤 많아 보입니다. 모든 texture 요청마다 이것들을 전부 보내야 할까요?

The answer is: depends. In everything but Pixel Shaders, the answer is yes, we really have to (if we want anisotropic filtering that is). In Pixel Shaders, turns out we don't; there's a trick that allows Pixel Shaders to give you gradient instructions (where you can compute some value and then ask the hardware "what is the approximate screen-space gradient of this value?"), and that same trick can be employed by the texture sampler to get all the required partial derivatives just from the coordinates. So for a PS 2D "sample" instruction, you really only need to send the 2 coordinates which imply the rest, provided you're willing to do some more math in the sampler units.

답은 '경우에 따라 다르다'입니다. Pixel Shader를 제외한 모든 경우, anisotropic filtering을 원한다면 그렇습니다, 정말로 보내야 합니다. Pixel Shader에서는 그럴 필요가 없습니다. Pixel Shader에는 gradient 명령을 사용할 수 있는 트릭이 있습니다(어떤 값을 계산한 뒤 하드웨어에 "이 값의 대략적인 screen-space gradient는 무엇인가?"라고 물을 수 있습니다). 그 동일한 트릭을 texture sampler가 활용하면 좌표만으로 필요한 모든 편미분을 구할 수 있습니다. 따라서 PS의 2D "sample" 명령에서는 sampler unit에서 추가적인 연산을 기꺼이 수행한다면, 나머지를 암시하는 좌표 2개만 전송하면 됩니다.

Just for kicks: What's the worst-case number of parameters required for a single texture sample? In the current D3D11 pipeline, it's a `SampleGrad` on a Cubemap array. Let's see the tally:

재미 삼아 살펴보면: 단일 texture sample에 필요한 파라미터의 최악의 경우는 몇 개일까요? 현재 D3D11 pipeline에서는 Cubemap array에 대한 `SampleGrad`입니다. 목록을 확인해 봅시다:

* 3D texture coordinates – u, v, w: 3 floats.
* Cubemap array index: one int (let's just bill that at the same cost as a float here).
* Gradient of (u,v,w) in the screen x and y directions: 6 floats.

* 3D texture 좌표 – u, v, w: float 3개.
* Cubemap array index: int 1개 (여기서는 float과 동일한 비용으로 계산합니다).
* 화면 x 및 y 방향의 (u,v,w) gradient: float 6개.

For a total of 10 values *per pixel sampled* – that's 40 bytes if you actually store it like that. Now, you might decide that you don't need full 32 bits for all of this (it's probably overkill for the array index and gradients), but it's still a lot of data to be sending around.

*샘플링되는 픽셀당* 총 10개의 값으로, 실제로 그렇게 저장하면 40바이트입니다. array index와 gradient에 대해서는 32비트 전체가 불필요할 수도 있지만, 그래도 전송해야 할 데이터가 상당히 많습니다.

In fact, let's check what kind of bandwidth we're talking about here. Let's assume that most of our textures are 2D (with a few cubemaps thrown in), that most of our texture sampling requests come from the Pixel Shader with little to no texture samples in the Vertex Shader, and that the regular `Sample`-type requests are the most frequent, followed by `SampleLevel` (all of this is pretty typical for actual rendering you see in games). That means the average number of 32-bit floats values sent per pixel will be somewhere between 2 (u+v) and 3 (u+v+w / u+v+lod), let's say 2.5, or 10 bytes.

그렇다면 여기서 어느 정도의 bandwidth를 이야기하는지 확인해 봅시다. 대부분의 texture가 2D이고(cubemap도 일부 포함), 대부분의 texture sampling 요청이 Pixel Shader에서 오며(Vertex Shader에서는 거의 없음), 일반 `Sample` 유형 요청이 가장 빈번하고 그 다음이 `SampleLevel`이라고 가정합니다(이는 게임에서 볼 수 있는 실제 렌더링에서 매우 전형적인 상황입니다). 이 경우 픽셀당 전송되는 32비트 float 값의 평균 수는 2(u+v)와 3(u+v+w / u+v+lod) 사이, 즉 약 2.5개, 10바이트가 됩니다.

Assume a medium resolution – say, 1280×720, which is about 0.92 million pixels. How many texture samples does your average game pixel shader have? I'd say at least 3. Let's say we have a modest amount of overdraw, so during the 3D rendering phase, we touch each pixel on the screen roughly twice. And then we finish it off with a few texture-heavy full-screen passes to do post-processing. That probably adds at least another 6 samples per pixel, taking into account that some of that postprocessing will be done at a lower resolution. Add it all up and we have 0.92 \* (3\*2 + 6) = about 11 million texture samples per frame, which at 30 fps is about 330 million a second. At 10 bytes per request, that's 3.3 GB/s *just for texture request payloads*. Lower bound, since there's some extra overhead involved (we'll get to that in a second). Note that I'm \*cough\* erring "a bit" on the low side with all of these numbers :). An actual modern game on a good DX11 card will run in significantly higher resolution, with more complex shaders than I listed, comparable amount of overdraw or even somewhat less (deferred shading/lighting to the rescue!), higher frame rate, and way more complex postprocessing – go ahead, do a quick back-of-the-envelope calculation how much texture request bandwidth a decent-quality SSAO pass in quarter-resolution with bilateral upsampling takes…

중간 해상도, 예를 들어 1280×720(약 92만 픽셀)을 가정하겠습니다. 평균적인 게임 pixel shader에서 texture sample은 몇 번이나 수행될까요? 적어도 3번은 될 것입니다. 약간의 overdraw가 있다고 가정하면, 3D 렌더링 단계에서 화면의 각 픽셀을 대략 두 번 처리합니다. 그런 다음 post-processing을 위해 texture를 많이 사용하는 몇 가지 full-screen pass로 마무리합니다. 일부 후처리가 낮은 해상도에서 수행된다는 점을 감안하면, 픽셀당 최소 6개의 sample이 추가됩니다. 이를 모두 더하면 0.92 \* (3\*2 + 6) = 약 1,100만 texture sample/프레임이 되고, 30fps에서는 초당 약 3억 3천만 번이 됩니다. 요청당 10바이트로 계산하면, *texture 요청 페이로드만으로* 3.3 GB/s가 됩니다. 이는 추가적인 오버헤드가 있으므로 하한선입니다(잠시 후에 다루겠습니다). 제가 이 모든 수치를 \*헛기침\* "약간" 낮게 잡고 있다는 점에 유의하세요 :). 실제 최신 게임은 좋은 DX11 카드에서 훨씬 높은 해상도로 실행되고, 제가 나열한 것보다 훨씬 복잡한 shader를 사용하며, overdraw는 비슷하거나 약간 더 적고(deferred shading/lighting 덕분에!), frame rate는 더 높고, post-processing은 훨씬 더 복잡합니다. bilateral upsampling을 사용하는 quarter-resolution SSAO 패스의 texture 요청 bandwidth를 간단히 계산해 보십시오...

Point being, this whole texture bandwidth thing is not something you can just hand-wave away. The texture samplers aren't part of the shader cores, they're separate units some distance away on the chip, and shuffling multiple gigabytes per second around isn't something that just happens by itself. This is an actual architectural issue – and it's a good thing we don't use `SampleGrad` on Cubemap arrays for everything :)

요점은, 이 모든 texture bandwidth 문제는 그냥 무시할 수 있는 게 아니라는 것입니다. Texture sampler는 shader core의 일부가 아니라 칩 위 어딘가에 있는 별도의 유닛이며, 초당 수 기가바이트를 이리저리 전달하는 것은 저절로 이루어지지 않습니다. 이는 실제 아키텍처적 문제입니다. 그러니 모든 것에 Cubemap array에서 `SampleGrad`를 사용하지 않는 것은 정말 다행입니다 :)

### But who asks for a single texture sample?

The answer is of course: *No one*. Our texture requests are coming from shader units, which we know process somewhere between 16 and 64 pixels / vertices / control points / … at once. So our shaders won't be sending individual texture samples, they'll dispatch a bunch of them at once. This time, I'll use 16 as the number – simply because the 32 I chose last time is non-square, which just seems weird when talking about 2D texture requests. So, 16 texture requests at once – build that texture request payload, add some command fields at the start so the sampler knows what to do, add some more fields so the sampler knows which texture and sampler state to use (again, see the remarks above on state), and send that off to a texture sampler somewhere.

물론 답은 *아무도 없다*입니다. Texture 요청은 shader unit에서 오는데, shader unit은 한 번에 16개에서 64개 사이의 픽셀/버텍스/제어점/...을 처리한다는 것을 우리는 알고 있습니다. 따라서 shader는 개별 texture sample을 전송하는 것이 아니라, 한 번에 여러 개를 묶어서 보냅니다. 이번에는 16을 숫자로 사용하겠습니다. 지난번에 선택한 32는 정사각형이 아니어서, 2D texture 요청을 이야기할 때 이상하게 느껴지기 때문입니다. 즉, 16개의 texture 요청을 한 번에 처리합니다. texture 요청 페이로드를 구성하고, sampler가 무엇을 해야 하는지 알 수 있도록 앞에 command 필드를 추가하고, sampler가 어떤 texture와 sampler state를 사용해야 하는지 알 수 있도록 추가 필드를 더한 다음(다시 한번, 위의 state에 관한 설명을 참고하세요), 이를 어딘가의 texture sampler로 전송합니다.

This will take a while.

이것은 시간이 걸립니다.

No, seriously. Texture samplers have a seriously long pipeline (we'll soon see why); a texture sampling operation takes *way* too long for a shader unit to just sit idle for all that time. Again, say it with me: *throughput*. So what happens is that on a texture sample, a shader unit will just quietly switch to another thread/batch and do some other work, then switch back a while later when the results are there. Works just fine as long as there's enough independent work for the shader units to do!

아니, 진지하게 말하는 겁니다. Texture sampler는 매우 긴 pipeline을 가지고 있습니다(곧 그 이유를 알게 될 것입니다). texture sampling 연산은 shader unit이 그 시간 동안 그냥 대기하기에는 *훨씬* 너무 오래 걸립니다. 다시 한번 같이 말해 봅시다: *throughput*. 그래서 texture sample이 발생하면, shader unit은 조용히 다른 thread/batch로 전환해서 다른 작업을 수행하다가, 결과가 준비되면 나중에 다시 돌아옵니다. shader unit이 처리할 충분한 독립적인 작업이 있는 한 잘 동작합니다!

### And once the texture coordinates arrive…

Well, there's a bunch of computations to be done first: (In here and the following, I'm assuming a simple bilinear sample; trilinear and anisotropic take some more work, see below).

texture 좌표가 도착하면, 먼저 수행해야 할 계산들이 있습니다(여기서와 이후에서는 단순한 bilinear sample을 가정합니다. trilinear와 anisotropic은 추가 작업이 필요한데, 아래를 참고하세요).

* If this is a `Sample` or `SampleBias`-type request, calculate texture coordinate gradients first.
* If no explicit mip level was given, calculate the mip level to be sampled from the gradients and add the LOD bias if specified.
* For each resulting sample position, apply the address modes (wrap / clamp / mirror etc.) to get the right position in the texture to sample from, in normalized [0,1] coordinates.
* If this is a cubemap, we also need to determine which cube face to sample from (based on the absolute values and signs of the u/v/w coordinates), and do a division to project the coordinates onto the unit cube so they are in the [-1,1] interval. We also need to drop one of the 3 coordinates (based on the cube face) and scale/bias the other 2 so they're in the same [0,1] normalized coordinate space we have for regular texture samples.
* Next, take the [0,1] normalized coordinates and convert them into fixed-point pixel coordinates to sample from – we need some fractional bits for the bilinear interpolation.
* Finally, from the integer x/y/z and texture array index, we can now compute the address to read texels from. Hey, at this point, what's a few more multiplies and adds among friends?

* `Sample` 또는 `SampleBias` 유형의 요청이라면, 먼저 texture 좌표 gradient를 계산합니다.
* 명시적인 mip 레벨이 주어지지 않은 경우, gradient로부터 sampling할 mip 레벨을 계산하고 LOD bias가 지정된 경우 이를 더합니다.
* 각 결과 sample 위치에 대해 address mode(wrap / clamp / mirror 등)를 적용하여, 정규화된 [0,1] 좌표에서 texture의 올바른 sampling 위치를 구합니다.
* cubemap이라면 (u/v/w 좌표의 절댓값과 부호를 기반으로) 어느 cube face에서 sampling할지 결정하고, 좌표를 [-1,1] 구간으로 unit cube에 투영하기 위한 나눗셈을 수행해야 합니다. 또한 3개의 좌표 중 하나를 (cube face에 따라) 제거하고 나머지 2개를 스케일/바이어스 조정하여 일반 texture sample과 동일한 [0,1] 정규화 좌표 공간으로 만들어야 합니다.
* 다음으로 [0,1] 정규화 좌표를 sampling할 고정소수점 픽셀 좌표로 변환합니다. bilinear interpolation을 위해 소수 비트가 필요합니다.
* 마지막으로 정수 x/y/z와 texture array index로부터 texel을 읽을 주소를 계산할 수 있습니다. 이 시점에서 몇 번의 곱셈과 덧셈 정도는 아무것도 아니지 않나요?

If you think it sounds bad summed up like that, let me take remind you that this is a simplified view. The above summary doesn't even cover fun issues such as texture borders or sampling cubemap edges/corners. Trust me, it may sound bad now, but if you were to actually write out the code for everything that needs to happen here, you'd be positively horrified. Good thing we have dedicated hardware to do it for us. :) Anyway, we now have a memory address to get data from. And wherever there's memory addresses, there's a cache or two nearby.

이렇게 요약해도 나빠 보인다면, 이것이 단순화된 관점이라는 점을 상기시켜 드리겠습니다. 위의 요약은 texture border나 cubemap 엣지/코너 sampling 같은 흥미로운 문제조차 다루지 않았습니다. 믿으세요, 지금도 나빠 보일 수 있지만, 실제로 여기서 일어나야 하는 모든 것의 코드를 작성한다면 정말 경악하게 될 것입니다. 이를 전담 하드웨어가 처리해 준다는 것은 정말 다행입니다 :). 어쨌든, 이제 데이터를 가져올 메모리 주소가 생겼습니다. 메모리 주소가 있는 곳에는 항상 cache가 하나 이상 있게 마련입니다.

### Texture cache

Everyone seems to be using a two-level texture cache these days. The second-level cache is a completely bog-standard cache that happens to cache memory containing texture data. The first-level cache is not quite as standard, because it's got additional smarts. It's also smaller than you probably expect – on the order of 4-8kb per sampler. Let's cover the size first, because it tends to come as a surprise to most people.

요즘은 모두가 2레벨 texture cache를 사용하는 것 같습니다. 2레벨 cache는 texture 데이터가 담긴 메모리를 캐싱하는 완전히 평범한 cache입니다. 1레벨 cache는 그리 평범하지 않습니다. 추가적인 기능이 있기 때문입니다. 또한 생각보다 훨씬 작습니다. sampler당 4-8KB 수준입니다. 대부분의 사람들에게 놀라움을 주는 경향이 있으니 크기 문제를 먼저 다루겠습니다.

The thing is this: Most texture sampling is done in Pixel Shaders with mip-mapping enabled, and the mip level for sampling is specifically chosen to make the screen pixel:texel ratio roughly 1:1 – that's the whole point. But this means that, unless you happen to hit the exact same location in a texture again and again, each texture sampling operation will miss about 1 texel on average – the actual measured value with bilinear filtering is around 1.25 misses/request (if you track pixels individually). This value stays more or less unchanged for a long time even as you change texture cache size, and then drops dramatically as soon as your texture cache is large enough to contain the whole texture (which usually is between a few hundred kilobytes and several megabytes, totally unrealistic sizes for a L1 cache).

핵심은 이렇습니다: 대부분의 texture sampling은 mip-mapping이 활성화된 Pixel Shader에서 이루어지며, sampling할 mip 레벨은 화면 픽셀:texel 비율이 대략 1:1이 되도록 특별히 선택됩니다. 바로 그것이 핵심입니다. 그런데 이는 texture의 완전히 동일한 위치를 반복해서 hit하지 않는 한, 각 texture sampling 연산이 평균적으로 약 1개의 texel을 miss한다는 것을 의미합니다. bilinear filtering을 사용한 실제 측정값은 약 1.25 miss/요청입니다(픽셀을 개별적으로 추적할 경우). 이 값은 texture cache 크기를 변경해도 오랫동안 거의 변하지 않다가, texture cache가 전체 texture를 담을 수 있을 만큼 커지는 순간(보통 수백 킬로바이트에서 수 메가바이트 사이로, L1 cache로는 완전히 비현실적인 크기) 급격히 떨어집니다.

Point being, *any* texture cache whatsoever is a massive win (since it drops you down from about 4 memory accesses per bilinear sample down to 1.25). But unlike with a CPU or shared memory for shader cores, there's very little gain in going from say 4k of cache to 16k; we're streaming larger texture data through the cache no matter what.

요점은, *어떤* texture cache든 엄청난 이득을 가져온다는 것입니다(bilinear sample당 약 4번의 메모리 접근을 1.25번으로 줄여주기 때문입니다). 하지만 CPU나 shader core용 shared memory와 달리, 예를 들어 4KB에서 16KB로 cache를 늘려도 얻는 이득은 매우 적습니다. 어떻게 하더라도 더 큰 texture 데이터를 cache를 통해 스트리밍하게 됩니다.

Second point: Because of the 1.25 misses/sample average, texture sampler pipelines need to be long enough to sustain a full read from memory per sample without stalling. Let me phrase that differently: texture sampler pipes are long enough to not stall for a memory read *even though it takes 400-800 cycles*. That's one seriously long pipeline right there – and it really is a pipeline in the literal sense, handing data from one pipeline register to the next for a few hundred cycles without any processing until the memory read is completed.

두 번째 요점: 평균 1.25 miss/sample이기 때문에, texture sampler pipeline은 stall 없이 sample당 메모리에서 전체 읽기를 유지할 수 있을 만큼 충분히 길어야 합니다. 달리 표현하면, texture sampler pipe는 *400-800 사이클이 걸리더라도* 메모리 읽기로 인해 stall이 발생하지 않을 만큼 충분히 깁니다. 그것은 정말로 매우 긴 pipeline입니다. 그리고 문자 그대로의 pipeline이기도 합니다. 메모리 읽기가 완료될 때까지 수백 사이클 동안 아무런 처리 없이 한 pipeline 레지스터에서 다음 레지스터로 데이터를 전달합니다.

So, small L1 cache, long pipeline. What about the "additional smarts"? Well, there's compressed texture formats. The ones you see on PC – S3TC aka DXTC aka BC1-3, then BC4 and 5 which were introduced with D3D10 and are just variations on DXT, and finally BC6H and 7 which were introduced with D3D11 – are all block-based methods that encode blocks of 4×4 pixels individually. If you decode them during texture sampling, that means you need to be able to decode up to 4 such blocks (if your 4 bilinear sample points happen to land in the worst-case configuration of straddling 4 blocks) per cycle and get a single pixel from each. That, frankly, just sucks. So instead, the 4×4 blocks are decoded when it's brought into the L1 cache: in the case of BC3 (aka DXT5), you fetch one 128-bit block from texture L2, and then decode that into 16 pixels in the texture cache. And suddenly, instead of having to partially decode up to 4 blocks per sample, you now only need to decode 1.25/(4\*4) = about 0.08 blocks per sample, at least if your texture access patterns are coherent enough to hit the other 15 pixels you decoded alongside the one you actually asked for :). Even if you only end up using part of it before it goes out of L1 again, that's still a massive improvement. Nor is this technique limited to DXT blocks; you can handle most of the differences between the >50 different texture formats required by D3D11 in your cache fill path, which is hit about a third as often as the actual pixel read path – nice. For example, things like UNORM sRGB textures can be handled by converting the sRGB pixels into a 16-bit integer/channel (or 16-bit float/channel, or even 32-bit float if you want) in the texture cache. Filtering then operates on that, properly, in linear space. Mind that this does end up increasing the footprint of texels in the L1 cache, so you might want to increase L1 texture size; not because you need to cache more texels, but because the texels you cache are fatter. As usual, it's a trade-off.

즉, 작은 L1 cache와 긴 pipeline입니다. "추가 기능"은 무엇일까요? 바로 압축된 texture format입니다. PC에서 볼 수 있는 것들은 S3TC(DXTC 또는 BC1-3이라고도 함), D3D10과 함께 도입된 BC4 및 BC5(DXT의 변형), 그리고 D3D11과 함께 도입된 BC6H와 BC7이 있으며, 이 모두는 4×4 픽셀 블록을 개별적으로 인코딩하는 블록 기반 방식입니다. texture sampling 중에 이를 디코딩한다면, 4개의 bilinear sample 포인트가 최악의 경우처럼 4개의 블록에 걸쳐 있을 때, 사이클당 최대 4개의 블록을 디코딩하고 각각에서 단일 픽셀을 가져와야 합니다. 솔직히 말해서, 그것은 최악입니다. 그 대신, 4×4 블록을 L1 cache로 가져올 때 디코딩합니다. BC3(DXT5라고도 함)의 경우, texture L2에서 128비트 블록 하나를 가져와 texture cache에서 16픽셀로 디코딩합니다. 그러면 갑자기 sample당 최대 4개의 블록을 부분적으로 디코딩하는 대신, sample당 1.25/(4\*4) = 약 0.08개의 블록만 디코딩하면 됩니다. 적어도 texture 접근 패턴이 실제로 요청한 픽셀과 함께 디코딩한 나머지 15개의 픽셀을 hit할 만큼 충분히 coherent하다면 말이죠 :). 설령 L1 cache에서 나가기 전에 일부만 사용하더라도, 그것은 여전히 엄청난 개선입니다. 이 기법은 DXT 블록에만 국한되지 않습니다. D3D11에서 요구하는 50개 이상의 다양한 texture format 간의 대부분의 차이를 cache fill 경로에서 처리할 수 있는데, 이는 실제 픽셀 읽기 경로보다 약 3분의 1 정도 덜 hit됩니다. 좋습니다. 예를 들어 UNORM sRGB texture 같은 경우는 texture cache에서 sRGB 픽셀을 16비트 정수/채널(또는 16비트 float/채널, 원한다면 32비트 float도 가능)로 변환하여 처리할 수 있습니다. 그러면 Filtering이 그 값을 기반으로 linear 공간에서 올바르게 동작합니다. 단, 이로 인해 L1 cache에서 texel의 footprint가 증가하므로, L1 texture 크기를 늘리고 싶을 수도 있습니다. 더 많은 texel을 캐싱해야 해서가 아니라, 캐싱하는 texel이 더 크기 때문입니다. 언제나 그렇듯, 트레이드오프입니다.

### Filtering

And at this point, the actual bilinear filtering process is fairly straightforward. Grab 4 samples from the texture cache, use the fractional positions to blend between them. That's a few more of our usual standby, the multiply-accumulate unit. (Actually a lot more – we're doing this for 4 channels at the same time…)

이 시점에서 실제 bilinear filtering 과정은 상당히 간단합니다. texture cache에서 4개의 sample을 가져와 소수 위치를 사용하여 블렌딩합니다. 이는 우리의 익숙한 연산 단위인 multiply-accumulate unit을 몇 번 더 사용하는 것입니다(실제로는 훨씬 더 많습니다. 4개의 채널에 대해 동시에 수행하기 때문이죠...).

Trilinear filtering? Two bilinear samples and another linear interpolation. Just add some more multiply-accumulates to the pile.

Trilinear filtering? bilinear sample 두 번과 선형 보간 한 번입니다. multiply-accumulate를 몇 개 더 추가하면 됩니다.

Anisotropic filtering? Now that actually takes some extra work earlier in the pipe, roughly at the point where we originally computed the mip-level to sample from. What we do is look at the gradients to determine not just the area but also the shape of a screen pixel in texel space; if it's roughly as wide as it is high, we just do a regular bilinear/trilinear sample, but if it's elongated in one direction, we do several samples across that line and blend the results together. This generates several sample positions, so we end up looping through the full bilinear/trilinear pipeline several times, and the actual way the samples are placed and their relative weights are computed is a closely guarded secret for each hardware vendor; they've been hacking at this problem for years, and by now both converged on something pretty damn good at reasonable hardware cost. I'm not gonna speculate what it is they're doing; truth be told, as a graphics programmer, you just don't need to care about the underlying anisotropic filtering algorithm as long as it's not broken and produces either terrible artifacts or terrible slowdowns.

Anisotropic filtering? 이것은 실제로 pipeline 초기에, 대략 mip 레벨을 계산하던 지점에서 추가 작업이 필요합니다. gradient를 살펴보면 texel 공간에서 화면 픽셀의 크기뿐만 아니라 형태도 파악할 수 있습니다. 폭과 높이가 비슷하면 일반 bilinear/trilinear sample을 수행하지만, 한 방향으로 길게 늘어져 있다면 그 선을 따라 여러 번 sampling하고 결과를 블렌딩합니다. 이로 인해 여러 sample 위치가 생성되므로, 전체 bilinear/trilinear pipeline을 여러 번 반복하게 됩니다. sample이 배치되는 방식과 각각의 가중치가 계산되는 방법은 각 하드웨어 벤더의 철저한 영업 비밀입니다. 그들은 수년간 이 문제를 연구해 왔으며, 지금은 합리적인 하드웨어 비용으로 상당히 훌륭한 결과에 수렴했습니다. 그들이 정확히 무엇을 하는지는 추측하지 않겠습니다. 솔직히 graphics 프로그래머로서, anisotropic filtering 알고리즘이 심각한 artifact나 심각한 성능 저하를 일으키지 않는 한 그 내부 동작에 대해 신경 쓸 필요가 없습니다.

Anyway, aside from the setup and the sequencing logic to loop over the required samples, this does not add a significant amount of computation to the pipe. At this point we have enough multiply-accumulate units to compute the weighted sum involved in anisotropic filtering without a lot of extra hardware in the actual filtering stage. :)

어쨌든, 설정과 필요한 sample을 반복하는 시퀀싱 로직을 제외하면, 이것은 pipeline에 상당한 양의 계산을 추가하지 않습니다. 이 시점에서 실제 filtering 단계에 많은 추가 하드웨어 없이도 anisotropic filtering에 관련된 가중 합산을 계산할 수 있는 충분한 multiply-accumulate unit이 있습니다 :)

### Texture returns

And now we're almost at the end of the texture sampler pipe. What's the result of all this? Up to 4 values (r, g, b, a) per texture sample requested. Unlike texture requests where there's significant variation in the size of requests, here the most common case by far is just the shader consuming all 4 values. Mind you, sending 4 floats back is nothing to sneeze at from a bandwidth point of view, and again you might want to shave bits in some case. If your shader is sampling a 32-bit float/channel texture, you'd better return 32-bit floats, but if it's reading a 8-bit UNORM SRGB texture, 32 bit returns are just overkill, and you can save bandwidth by using a smaller format on the return path.

이제 texture sampler pipe의 거의 끝에 왔습니다. 이 모든 것의 결과는 무엇일까요? 요청된 texture sample당 최대 4개의 값(r, g, b, a)입니다. 요청 크기에 상당한 변동이 있는 texture 요청과 달리, 여기서 가장 일반적인 경우는 shader가 4개의 값을 모두 사용하는 것입니다. bandwidth 관점에서 float 4개를 반환하는 것도 무시할 수 없으며, 경우에 따라 비트를 줄이고 싶을 수도 있습니다. shader가 32비트 float/채널 texture를 sampling한다면 32비트 float를 반환하는 것이 맞지만, 8비트 UNORM SRGB texture를 읽고 있다면 32비트 반환은 과잉이므로 반환 경로에서 더 작은 format을 사용하여 bandwidth를 절약할 수 있습니다.

And that's it – the shader unit now has its texture sampling results back and can resume working on the batch you submitted – which concludes this part. See you again in the next installment, when I talk about the work that needs to be done before we can actually start rasterizing primitives. **Update**: And here's a [picture](http://www.farbrausch.de/~fg/gpu/texture_sample.jpg) of the texture sampling pipeline, including an amusing mistake that I've fixed in post like a pro!

이것으로 끝입니다. shader unit은 texture sampling 결과를 받아 제출한 batch 작업을 계속 진행할 수 있습니다. 이것으로 이번 파트를 마칩니다. 다음 편에서는 실제로 primitive rasterization을 시작하기 전에 수행해야 할 작업들에 대해 이야기하겠습니다. **업데이트**: texture sampling pipeline의 [그림](http://www.farbrausch.de/~fg/gpu/texture_sample.jpg)도 있습니다. 프로처럼 사후에 수정한 재미있는 실수도 포함되어 있습니다!

### The usual post-script

This time, no big disclaimers. The numbers I mentioned in the bandwidth example are honestly just made up on the spot since I couldn't be arsed to look up some actual figures for current games :), but other than that, what I describe here should be pretty close to what's on your GPU right now, even though I hand-waved past some of the corner cases in filtering and such (mainly because the details are more nauseating than they are enlightening).

이번에는 큰 면책 조항이 없습니다. bandwidth 예시에서 언급한 수치들은 솔직히 현재 게임의 실제 수치를 찾아볼 엄두가 나지 않아 즉흥적으로 만든 것입니다 :). 그 점을 제외하면, filtering의 일부 엣지 케이스 등을 대충 넘어갔지만(주로 세부 내용이 깨달음보다 혼란스럽기 때문에), 여기서 설명한 내용은 지금 여러분의 GPU에서 실제로 일어나는 것과 꽤 비슷할 것입니다.

As for texture L1 cache containing decompressed texture data, to the best of my knowledge this is accurate for current hardware. Some older HW would keep some formats compressed even in L1 texture cache, but because of the "1.25 misses/sample for a large range of cache sizes" rule, that's not a big win and probably not worth the complexity. I think that stuff's all gone now.

texture L1 cache가 압축 해제된 texture 데이터를 담고 있다는 점에 관해서는, 제가 아는 한 이것이 현재 하드웨어에서 정확합니다. 일부 구형 HW는 L1 texture cache에서도 일부 format을 압축된 채로 유지했지만, "넓은 범위의 cache 크기에서 1.25 miss/sample" 규칙 때문에 그것은 큰 이득이 아니며 복잡성을 감수할 만한 가치가 없을 것입니다. 지금은 그런 방식이 모두 사라진 것 같습니다.

An interesting bit are embedded/power-optimized graphics chips, e.g. PowerVR; I'll not go into these kinds of chips much in this series since my focus here is on the high-performance parts you see in PCs, but I have some notes about them in the comments for previous parts if you're interested. Anyway, the PVR chips have their own texture compression format that's not block-based and very tightly integrated with their filtering hardware, so I would assume that they do keep their textures compressed even in L1 texture cache (actually, I don't know if they even have a second cache level!). It's an interesting method and probably at a fairly sweet spot in terms of useful work done per area and energy consumed. But I think the "depack to L1 cache" method gives higher throughput overall, and as I can't mention often enough, it's all about throughput on high-end PC GPUs :)

흥미로운 점은 임베디드/전력 최적화 graphics 칩(예: PowerVR)입니다. 이 시리즈에서는 PC에서 볼 수 있는 고성능 부품에 초점을 맞추고 있으므로 이런 종류의 칩에 대해서는 자세히 다루지 않겠지만, 관심 있으시다면 이전 파트의 댓글에 관련 내용이 있습니다. 어쨌든, PVR 칩은 블록 기반이 아닌 자체 texture 압축 format을 가지고 있으며 filtering 하드웨어와 매우 긴밀하게 통합되어 있습니다. 따라서 L1 texture cache에서도 texture를 압축된 상태로 유지할 것으로 추정됩니다(사실, 2레벨 cache가 있는지조차 모르겠습니다!). 이는 흥미로운 방식이며, 단위 면적당 수행되는 유용한 작업과 소비 에너지 측면에서 꽤 좋은 균형점에 있을 것입니다. 하지만 "L1 cache에 압축 해제" 방식이 전반적으로 더 높은 throughput을 제공한다고 생각합니다. 아무리 강조해도 지나치지 않지만, 고성능 PC GPU에서는 모든 것이 throughput에 달려 있습니다 :)
