# A trip through the Graphics Pipeline 2011, part 3 | The ryg blog

Source: https://fgiesen.wordpress.com/2011/07/03/a-trip-through-the-graphics-pipeline-2011-part-3/

*This post is part of the series ["A trip through the Graphics Pipeline 2011"](https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/).*

이 글은 ["A trip through the Graphics Pipeline 2011"](https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/) 시리즈의 일부입니다.

At this point, we've sent draw calls down from our app all the way through various driver layers and the command processor; now, *finally* we're actually going to do some graphics processing on it! In this part, I'll look at the vertex pipeline. But before we start…

이 시점에서 우리는 앱에서 draw call을 각종 드라이버 레이어와 command processor를 거쳐 내려보냈습니다. 이제 *드디어* 실제 그래픽 처리를 수행하게 됩니다! 이번 파트에서는 vertex pipeline을 살펴보겠습니다. 하지만 시작 전에…

### Have some Alphabet Soup!

### 약어 모음집!

We're now in the 3D pipeline proper, which in turn consists of several stages, each of which does one particular job. I'm gonna give names to all the stages I'll talk about – mostly sticking with the "official" D3D10/11 names for consistency – plus the corresponding acronyms. We'll see all of these eventually on our grand tour, but it'll take a while (and several more parts) until we see most of them – seriously, I made a small outline of the ground I want to cover, and this series will keep me busy for at least 2 weeks! Anyway, here goes, together with a one-sentence summary of what each stage does.

이제 3D pipeline 본체에 진입했습니다. 이 pipeline은 각각 고유한 역할을 수행하는 여러 단계(stage)로 구성됩니다. 이후 설명할 모든 단계에 이름을 붙일 것인데, 일관성을 위해 주로 D3D10/11의 "공식" 명칭과 해당 약어를 사용하겠습니다. 이 grand tour를 통해 결국 모든 단계를 살펴보게 되겠지만, 대부분을 다루기까지는 상당한 시간(그리고 여러 파트)이 걸릴 것입니다. 실제로 다루고자 하는 내용의 개요를 잡아보니 이 시리즈는 최소 2주는 걸릴 것 같습니다! 어쨌든, 각 단계가 무엇을 하는지 한 문장 요약과 함께 시작하겠습니다.

* `IA` — Input Assembler. Reads index and vertex data.
* `VS` — Vertex shader. Gets input vertex data, writes out processed vertex data for the next stage.
* `PA` — Primitive Assembly. Reads the vertices that make up a primitive and passes them on.
* `HS` — Hull shader; accepts patch primitives, writes transformed (or not) patch control points, inputs for the domain shader, plus some extra data that drives tessellation.
* `TS` — Tessellator stage. Creates vertices and connectivity for tessellated lines or triangles.
* `DS` — Domain shader; takes shaded control points, extra data from HS and tessellated positions from TS and turns them into vertices again.
* `GS` — Geometry shader; inputs primitives, optionally with adjacency information, then outputs different primitives. Also the primary hub for…
* `SO` — Stream-out. Writes GS output (i.e. transformed primitives) to a buffer in memory.
* `RS` — Rasterizer. Rasterizes primitives.
* `PS` — Pixel shader. Gets interpolated vertex data, outputs pixel colors. Can also write to UAVs (unordered access views).
* `OM` — Output merger. Gets shaded pixels from PS, does alpha blending and writes them back to the backbuffer.
* `CS` — Compute shader. In its own pipeline all by itself. Only input is constant buffers+thread ID; can write to buffers and UAVs.

* `IA` — Input Assembler. index와 vertex 데이터를 읽습니다.
* `VS` — Vertex shader. 입력 vertex 데이터를 받아 처리된 vertex 데이터를 다음 단계로 출력합니다.
* `PA` — Primitive Assembly. primitive를 구성하는 vertex들을 읽어 다음으로 전달합니다.
* `HS` — Hull shader. patch primitive를 입력받아 변환된(또는 변환되지 않은) patch control point, domain shader의 입력, 그리고 tessellation을 구동하는 추가 데이터를 출력합니다.
* `TS` — Tessellator stage. 테셀레이션된 선 또는 삼각형에 대한 vertex와 연결 정보를 생성합니다.
* `DS` — Domain shader. HS의 shaded control point 및 추가 데이터와 TS의 테셀레이션된 위치를 받아 다시 vertex로 변환합니다.
* `GS` — Geometry shader. primitive를 입력받고(선택적으로 인접 정보 포함), 다른 primitive를 출력합니다. 또한 다음의 주요 허브 역할을 합니다…
* `SO` — Stream-out. GS의 출력(즉, 변환된 primitive)을 메모리의 버퍼에 씁니다.
* `RS` — Rasterizer. primitive를 래스터화합니다.
* `PS` — Pixel shader. 보간된 vertex 데이터를 받아 픽셀 색상을 출력합니다. UAV(unordered access view)에도 쓸 수 있습니다.
* `OM` — Output merger. PS에서 shaded 픽셀을 받아 alpha blending을 수행하고 backbuffer에 다시 씁니다.
* `CS` — Compute shader. 독립된 자체 pipeline에서 동작합니다. 입력은 constant buffer와 thread ID뿐이며, buffer와 UAV에 쓸 수 있습니다.

And now that that's out of the way, here's a list of the various data paths I'll be talking about, in order: (I'll leave out the IA, PA, RS and OM stages in here, since for our purposes they don't actually do anything *to* the data, they just rearrange/reorder it – i.e. they're essentially glue)

이제 앞으로 다룰 다양한 데이터 경로를 순서대로 나열합니다. (IA, PA, RS, OM 단계는 여기서 제외했습니다. 이 단계들은 데이터를 *변환*하는 것이 아니라 단순히 재배열/재정렬하는 역할만 하기 때문입니다. 즉, 이들은 본질적으로 접착제(glue) 역할을 합니다.)

1. VS→PS: Ye Olde Programmable Pipeline. In D3D9, this was all you got. Still the most important path for regular rendering by far. I'll go through this from beginning to end then double back to the fancier paths once I'm done.
2. VS→GS→PS: Geometry Shading (new with D3D10).
3. VS→HS→TS→DS→PS, VS→HS→TS→DS→GS→PS: Tessellation (new in D3D11).
4. VS→SO, VS→GS→SO, VS→HS→TS→DS→GS→SO: Stream-out (with and without tessellation).
5. CS: Compute. New in D3D11.

1. VS→PS: 고전적인 Programmable Pipeline. D3D9에서는 이것이 전부였습니다. 여전히 일반적인 렌더링에서 가장 중요한 경로입니다. 이 경로를 처음부터 끝까지 살펴본 후, 더 복잡한 경로들을 다루겠습니다.
2. VS→GS→PS: Geometry Shading (D3D10에서 새로 도입).
3. VS→HS→TS→DS→PS, VS→HS→TS→DS→GS→PS: Tessellation (D3D11에서 새로 도입).
4. VS→SO, VS→GS→SO, VS→HS→TS→DS→GS→SO: Stream-out (테셀레이션 유무 모두 포함).
5. CS: Compute. D3D11에서 새로 도입.

And now that you know what's coming up, let's get started on vertex shaders!

앞으로 다룰 내용을 파악했으니, 이제 vertex shader로 시작해봅시다!

### Input Assembler stage

### Input Assembler 단계

The very first thing that happens here is loading indices from the index buffer – if it's an indexed batch. If not, just pretend it was an identity index buffer (0 1 2 3 4 …) and use that as index instead. If there is an index buffer, its contents are read from memory at this point – not directly though, the IA usually has a data cache to exploit locality of index/vertex buffer access. Also note that index buffer reads (in fact, all resource accesses in D3D10+) are bounds checked; if you reference elements outside the original index buffer (for example, issue a `DrawIndexed` with `IndexCount == 6` from a 5-index buffer) all out-of-bounds reads return zero. Which (in this particular case) is completely useless, but well-defined. Similarly, you can issue a `DrawIndexed` with a `NULL` index buffer set – this behaves the same way as if you had an index buffer of size zero set, i.e. all reads are out-of-bounds and hence return zero. With D3D10+, you have to work some more to get into the realm of undefined behavior. :)

가장 먼저 일어나는 일은 index buffer에서 index를 로드하는 것입니다. 단, 이는 indexed batch인 경우에만 해당됩니다. 그렇지 않은 경우에는 항등 index buffer(0 1 2 3 4 …)가 있다고 가정하고 그것을 index로 사용합니다. index buffer가 있다면 이 시점에서 메모리에서 내용을 읽습니다. 단, 직접 읽는 것이 아니라 IA는 일반적으로 index/vertex buffer 접근의 지역성(locality)을 활용하기 위한 데이터 캐시를 갖추고 있습니다. 또한, index buffer 읽기(사실 D3D10+의 모든 리소스 접근)는 경계 검사(bounds check)가 수행됩니다. 원본 index buffer 범위 밖의 요소를 참조하는 경우(예: 5개 index의 buffer에서 `IndexCount == 6`으로 `DrawIndexed`를 호출하는 경우), 범위 밖의 모든 읽기는 0을 반환합니다. 이는 (이 특정 경우에는) 완전히 쓸모없지만, 잘 정의된 동작입니다. 마찬가지로, `NULL` index buffer로 `DrawIndexed`를 호출할 수도 있는데, 이는 크기가 0인 index buffer를 설정한 것과 동일하게 동작합니다. 즉, 모든 읽기가 범위를 벗어나므로 0을 반환합니다. D3D10+에서는 undefined behavior의 영역에 들어서려면 더 많은 노력이 필요합니다. :)

Once we have the index, we have all we need to read both per-vertex and per-instance data (the current instance ID is just another counter, fairly straightforward, at this stage anyway) from the input vertex streams. This is fairly straightforward – we have a declaration of the data layout; just read it from the cache/memory and unpack it into the float format that our shader cores want for input. However, this read isn't done immediately; the hardware is running a cache of shaded vertices, so that if one vertex is referenced by multiple triangles (and in a fully regular closed triangle mesh, each vertex will be referenced by about 6 tris!) it doesn't need to be shaded every time – we just reference the shaded data that's already there!

index를 얻으면 입력 vertex stream에서 per-vertex 및 per-instance 데이터(현재 instance ID는 이 단계에서는 단순한 카운터에 불과합니다)를 읽는 데 필요한 모든 것이 갖춰집니다. 이는 비교적 단순합니다. 데이터 레이아웃 선언이 있으므로 캐시/메모리에서 읽어와 shader core가 입력으로 원하는 float 형식으로 압축 해제(unpack)하면 됩니다. 그러나 이 읽기는 즉시 이루어지지 않습니다. 하드웨어는 shaded vertex의 캐시를 유지하고 있어, 하나의 vertex가 여러 삼각형에서 참조되는 경우(완전히 규칙적인 폐쇄형 삼각형 메시에서는 각 vertex가 약 6개의 삼각형에서 참조됩니다!), 매번 shading할 필요 없이 이미 shading된 데이터를 참조하면 됩니다!

### Vertex Caching and Shading

### Vertex Caching과 Shading

*Note*: The contents of this section are, in part, guesswork. They're based on public comments made by people "in the know" about current GPUs, but that only gives me the "what", not the "why", so there's some extrapolation here. Also, I'm simply guessing some of the details here. That said, I'm not talking completely out of my ass here – I'm confident that what I'm describing here is both reasonable and works (in the general sense), I just can't guarantee that it's actually that way in real HW or that I didn't miss any tricky details. :)

*참고*: 이 섹션의 내용은 일부 추측에 기반합니다. 현재 GPU에 대해 잘 아는 사람들의 공개적인 발언에 근거하고 있지만, 그것은 "무엇"을 알려줄 뿐 "왜"는 알려주지 않기 때문에 일부 추론이 포함되어 있습니다. 또한 일부 세부 사항은 순전히 추측입니다. 그렇다고 해서 완전히 근거 없는 이야기를 하는 것은 아닙니다. 여기서 설명하는 내용이 합리적이고 (일반적인 의미에서) 작동한다고 확신하지만, 실제 하드웨어에서 정확히 그렇다거나 세부적인 함정을 놓치지 않았다고는 보장할 수 없습니다. :)

Anyway. For a long time (up to and including the shader model 3.0 generation of GPUs), vertex and pixel shaders were implemented with different units that had different performance trade-offs, and vertex caches were a fairly simple affair: usually just a FIFO for a small number (think one or two dozen) of vertices, with enough space for a worst-case number of output attributes, using the vertex index as a tag. As said, fairly straightforward stuff.

어쨌든, 오랫동안(shader model 3.0 세대 GPU까지 포함하여) vertex shader와 pixel shader는 서로 다른 성능 trade-off를 가진 별도의 유닛으로 구현되었고, vertex cache는 상당히 단순한 구조였습니다. 일반적으로 소수(수십 개 정도)의 vertex를 위한 FIFO였으며, 최악의 경우 출력 attribute 수에 충분한 공간을 갖추고 vertex index를 태그로 사용했습니다. 말했듯이, 꽤 단순한 구조였습니다.

And then unified shaders happened. If you unify two types of shaders that used to be different, the design is necessarily going to be a compromise. So on the one hand, you have vertex shaders, which (at that time) touched maybe up to 1 million vertices a frame in normal use. On the other hand you had pixel shaders, which at 1920×1200 need to touch *at least* 2.3 million pixels a frame *just to fill the whole screen once* – and a lot more if you want to render anything interesting. So guess which of the two units ended up pulling the short straw?

그러다 unified shader가 등장했습니다. 기존에 다르던 두 종류의 shader를 통합하면 설계는 필연적으로 타협의 산물이 됩니다. 한편으로는 vertex shader가 있는데, (당시) 일반적인 사용에서 프레임당 최대 약 100만 개의 vertex를 처리했습니다. 다른 한편으로는 pixel shader가 있는데, 1920×1200 해상도에서 *화면 전체를 단 한 번 채우기만 해도* 프레임당 *최소* 230만 개의 픽셀을 처리해야 했습니다. 흥미로운 장면을 렌더링하려면 훨씬 더 많아집니다. 그러면 두 유닛 중 어느 쪽이 양보하게 되었는지 짐작이 가시나요?

Okay, so here's the deal: instead of the vertex shader units of old that shaded more or less one vertex at a time, you now have a huge beast of a unified shader unit that's designed for maximum throughput, not latency, and hence wants large batches of work (How large? Right now, the magic number seems to be between 16 and 64 vertices shaded in one batch).

자, 상황은 이렇습니다. 과거처럼 한 번에 하나의 vertex를 shading하던 vertex shader 유닛 대신, 이제는 지연(latency)이 아닌 최대 처리량(throughput)을 위해 설계된 거대한 unified shader 유닛이 생겼습니다. 따라서 대규모 작업 배치(batch)를 원합니다. (얼마나 크냐고요? 현재 magic number는 한 번에 16~64개의 vertex를 shading하는 것 같습니다.)

So you need between 16-64 vertex cache misses until you can dispatch one vertex shading load, if you don't want to shade inefficiently. But the whole FIFO thing doesn't really play ball with this idea of batching up vertex cache misses and shading them in one go. The problem is this: if you shade a whole batch of vertices at once, that means you can only actually start assembling triangles once all those vertices have finished shading. At which point you've just added a whole batch (let's just say 32 here and in the following) of vertices to the end of the FIFO, which means 32 old vertices now fell out – but each of these 32 vertices might've been a vertex cache hit for one of the triangles in the current batch we're trying to assemble! Uh oh, that doesn't work. Clearly, we can't actually count the 32 oldest verts in the FIFO as vertex cache hits, because by the time we want to reference them they'll be gone! Also, how big do we want to make this FIFO? If we're shading 32 verts in a batch, it needs to be at least 32 entries large, but since we can't use the 32 oldest entries (since we'll be shifting them out), that means we'll effectively start with an empty FIFO on every batch. So, make it bigger, say 64 entries? That's pretty big. And note that every vertex cache lookup involves comparing the tag (vertex index) against all tags in the FIFO – this is fully parallel, but it also a power hog; we're effectively implementing a fully associative cache here. Also, what do we do between dispatching a shading load of 32 vertices and receiving results – just wait? This shading will take a few hundred cycles, waiting seems like a stupid idea! Maybe have two shading loads in flight, in parallel? But now our FIFO needs to be at least 64 entries long, and we can't count the last 64 entries as vertex cache hits, since they'll be shifted out by the time we receive results. Also, one FIFO vs. lots of shader cores? [Amdahl's law](http://en.wikipedia.org/wiki/Amdahl%27s_law) still holds – putting one strictly serial component in a pipeline that's otherwise completely parallel is a surefire way to make it the bottleneck.

비효율적인 shading을 피하려면 하나의 vertex shading load를 디스패치하기 위해 16~64번의 vertex cache miss가 필요합니다. 그런데 FIFO 방식은 vertex cache miss를 모아 한꺼번에 shading하는 이 batch 아이디어와 잘 맞지 않습니다. 문제는 이렇습니다. 한 번에 전체 batch의 vertex를 shading한다면, 모든 vertex의 shading이 완료된 후에야 삼각형 조립을 시작할 수 있습니다. 그 시점에서 FIFO의 끝에 batch 전체(여기서는 32개로 가정)의 vertex가 추가되면, 기존의 vertex 32개가 밀려납니다. 그런데 이 32개의 vertex 각각이 현재 조립하려는 batch의 삼각형 중 하나에 대한 vertex cache hit였을 수 있습니다! 이는 작동하지 않습니다. FIFO에서 가장 오래된 32개의 vertex를 vertex cache hit로 볼 수 없습니다. 참조하려는 시점에는 이미 없어지기 때문입니다! 또한 FIFO를 얼마나 크게 만들어야 할까요? 32개의 vertex를 batch로 shading한다면 최소 32개 항목이 필요하지만, 가장 오래된 32개 항목을 사용할 수 없으므로(밀려나기 때문에) 사실상 매 batch마다 빈 FIFO로 시작하는 것과 같습니다. 그렇다면 더 크게, 예를 들어 64개로 만들면 될까요? 꽤 큽니다. 그리고 모든 vertex cache 조회는 태그(vertex index)를 FIFO의 모든 태그와 비교해야 합니다. 이는 완전히 병렬로 수행되지만 전력을 많이 소모합니다. 사실상 완전 연관 캐시(fully associative cache)를 구현하는 것입니다. 또한, 32개의 vertex shading load를 디스패치한 후 결과를 받기 전까지 어떻게 할까요? 그냥 기다릴까요? shading은 수백 사이클이 걸리는데 기다리는 것은 어리석은 생각입니다! 두 개의 shading load를 동시에 처리할 수도 있지만, 그러면 FIFO는 최소 64개 항목이 필요하고, 결과를 받을 때쯤이면 마지막 64개 항목이 밀려나기 때문에 이를 vertex cache hit로 볼 수 없습니다. 또한, 하나의 FIFO 대 다수의 shader core? [Amdahl의 법칙](http://en.wikipedia.org/wiki/Amdahl%27s_law)은 여전히 유효합니다. 완전히 병렬로 동작하는 pipeline에 순차적인 구성 요소 하나를 넣으면 반드시 병목이 됩니다.

This whole FIFO thing really doesn't adapt well to this environment, so, well, just throw it out. Back to the drawing board. What do we actually want to do? Get a decently-sized batch of vertices to shade, and not shade vertices (much) more often than necessary.

이 FIFO 방식 전체가 이 환경에 적합하지 않으므로 그냥 버립니다. 원점으로 돌아갑니다. 우리가 실제로 원하는 것은 무엇일까요? 적당한 크기의 vertex batch를 shading하고, 필요 이상으로 vertex를 (자주) shading하지 않는 것입니다.

So, well, keep it simple: Reserve enough buffer space for 32 vertices (=1 batch), and similarly cache tag space for 32 entries. Start with an empty "cache", i.e. all entries invalid. For every primitive in the index buffer, do a lookup on all the indices; if it's a hit in the cache, fine. If it's a miss, allocate a slot in the current batch and add the new index to the cache tag array. Once we don't have enough space left to add a new primitive anymore, dispatch the whole batch for vertex shading, save the cache tag array (i.e. the 32 indices of the vertices we just shaded), and start setting up the next batch, again from an empty cache – ensuring that the batches are completely independent.

간단하게 유지합시다. 32개의 vertex(= 1 batch)를 위한 충분한 버퍼 공간을 예약하고, 마찬가지로 32개 항목의 cache tag 공간을 예약합니다. 빈 "cache"(즉, 모든 항목이 무효)로 시작합니다. index buffer의 모든 primitive에 대해 모든 index를 조회합니다. cache hit이면 그대로 사용합니다. miss이면 현재 batch에 슬롯을 할당하고 새 index를 cache tag 배열에 추가합니다. 새 primitive를 추가할 공간이 더 이상 없으면 전체 batch를 vertex shading에 디스패치하고, cache tag 배열(방금 shading한 vertex의 32개 index)을 저장한 후, 다시 빈 cache에서 다음 batch 설정을 시작합니다. 이렇게 하면 batch가 완전히 독립적임을 보장할 수 있습니다.

Each batch will keep a shader unit busy for some while (probably at least a few hundred cycles!). But that's no problem, because we got plenty of them – just pick a different unit to execute each batch! Presto parallelism. We'll eventually get the results back. At which point we can use the saved cache tags and the original index buffer data to assemble primitives to be sent down the pipeline (this is what "primitive assembly" does, which I'll cover in the later part).

각 batch는 shader 유닛을 꽤 오랫동안(아마도 최소 수백 사이클!) 바쁘게 유지할 것입니다. 하지만 문제없습니다. 유닛이 많이 있으므로 각 batch를 실행할 다른 유닛을 선택하면 됩니다! 병렬성을 손쉽게 얻을 수 있습니다. 결국 결과를 돌려받을 것입니다. 그 시점에 저장된 cache tag와 원본 index buffer 데이터를 사용해 pipeline 아래로 보낼 primitive를 조립할 수 있습니다(이것이 "primitive assembly"가 하는 일로, 이후 파트에서 다루겠습니다).

By the way, when I say "get the results back", what does that mean? Where do they end up? There's two major choices: 1. specialized buffers or 2. some general cache/scratchpad memory. It used to be 1), with a fixed organization designed around vertex data (with space for 16 float4 vectors of attributes per vertex and so on), but lately GPUs seem to be moving towards 2), i.e. "just memory". It's more flexible, and has the distinct advantage that you can use this memory for other shader stages, whereas things like specialized vertex caches are fairly useless for the pixel shading or compute pipeline, to give just one example.

그런데 "결과를 돌려받는다"는 것은 무슨 의미일까요? 결과는 어디에 저장될까요? 크게 두 가지 선택이 있습니다. 1. 특화된 버퍼, 또는 2. 범용 캐시/스크래치패드 메모리. 과거에는 1)이었으며, vertex 데이터 중심의 고정된 구조로 이루어졌습니다(vertex당 16개의 float4 벡터 attribute 공간 등). 하지만 최근 GPU는 2), 즉 "그냥 메모리" 방향으로 이동하는 것 같습니다. 이 방식이 더 유연하고, 다른 shader 단계에서도 이 메모리를 활용할 수 있다는 뚜렷한 장점이 있습니다. 반면 특화된 vertex cache 같은 것은 pixel shading이나 compute pipeline에는 거의 쓸모가 없습니다.

**Update**: And here's a [picture](http://www.farbrausch.de/~fg/gpu/vertex_shade.jpg) of the vertex shading dataflow as described so far.

**업데이트**: 지금까지 설명한 vertex shading 데이터 흐름을 [그림](http://www.farbrausch.de/~fg/gpu/vertex_shade.jpg)으로 확인할 수 있습니다.

### Shader Unit internals

### Shader Unit 내부 구조

Short versions: It's pretty much what you'd expect from looking at disassembled HLSL compiler output (`fxc /dumpbin` is your friend!). Guess what, it's just processors that are *really good* at running that kind of code, and the way that kind of thing is done in hardware is building something that eats something fairly close to shader bytecode, in spirit anyway. And unlike the stuff that I've been talking about so far, it's fairly well documented too – if you're interested, just check out conference presentations from AMD and NVidia or read the documentation for the CUDA/Stream SDKs.

간단히 말하면, HLSL 컴파일러 출력을 디스어셈블한 것을 보면 예상할 수 있는 그대로입니다(`fxc /dumpbin`이 도움이 됩니다!). 결국, 이런 종류의 코드를 *매우 잘* 실행하는 프로세서일 뿐이며, 하드웨어에서는 shader bytecode에 상당히 가까운 것을 처리하는 구조로 구현됩니다. 또한 지금까지 다룬 내용과 달리 이 부분은 잘 문서화되어 있습니다. 관심이 있다면 AMD와 NVidia의 컨퍼런스 발표를 확인하거나 CUDA/Stream SDK 문서를 읽어보세요.

Anyway, here's the executive summary: fast ALU mostly built around a FMAC (Floating Multiply-ACcumulate) unit, some HW support for (at least) reciprocal, reciprocal square root, log2, exp2, sin, cos, optimized for high throughput and high density not low latency, running a high number of threads to cover said latency, fairly small number of registers per thread (since you're running so many of them!), very good at executing straight-line code, bad at branches (especially if they're not coherent).

핵심 요약: FMAC(Floating Multiply-ACcumulate) 유닛을 중심으로 구성된 빠른 ALU, 역수(reciprocal), 역제곱근(reciprocal square root), log2, exp2, sin, cos에 대한 하드웨어 지원, 낮은 지연(latency)이 아닌 높은 throughput과 고밀도에 최적화, 지연을 감추기 위해 다수의 thread를 실행, thread당 레지스터 수는 비교적 적음(워낙 많은 thread가 실행되기 때문에!), 직선형 코드(straight-line code) 실행에 매우 뛰어나고, 분기(branch)에는 취약(특히 비일관적인 분기인 경우).

All that is common to pretty much all implementations. There's some differences, too; AMD hardware used to stick directly with the 4-wide SIMD implied by the HLSL/GLSL and shader bytecode (even though they seem to be moving away from that lately), while NVidia decided to rather turn the 4-way SIMD into scalar instructions a while back. Again though, all that's on the Web already!

이것은 거의 모든 구현에 공통적입니다. 물론 차이점도 있습니다. AMD 하드웨어는 HLSL/GLSL 및 shader bytecode에서 암시하는 4-wide SIMD를 그대로 고수해왔지만(최근에는 벗어나는 것 같습니다), NVidia는 오래전에 4-way SIMD를 스칼라 명령어로 전환하기로 결정했습니다. 다만, 이 내용은 이미 웹에 많이 나와 있습니다!

What's interesting to note though is the *differences* between the various shader stages. The short version is that really are rather few of them; for example, all the arithmetic and logic instructions are exactly the same across all stages. Some constructs (like derivative instructions and interpolated attributes in pixel shaders) only exist in some stages; but mostly, the differences are just what kind (and format) of data are passed in and out.

그러나 주목할 만한 흥미로운 점은 다양한 shader 단계 간의 *차이점*입니다. 요약하면, 사실 차이가 별로 없습니다. 예를 들어, 모든 산술 및 논리 명령어는 모든 단계에서 동일합니다. 일부 구조(예: pixel shader의 미분(derivative) 명령어 및 보간된 attribute)는 특정 단계에만 존재하지만, 대부분의 차이는 단지 어떤 종류(및 형식)의 데이터가 입력/출력되는지에 불과합니다.

There's one special bit related to shaders though that's a big enough subject to deserve a part on its own. That bit is texture sampling (and texture units). Which, it turns out, will be our topic next time! See you then.

그러나 shader와 관련하여 별도의 파트를 할애할 만큼 중요한 한 가지 특별한 주제가 있습니다. 바로 texture sampling(및 texture 유닛)입니다. 다음 시간의 주제가 될 것입니다! 그때 뵙겠습니다.

### Closing remarks

### 마무리 발언

Again, I repeat my disclaimer from the "Vertex Caching and Shading" section: Part of that is conjecture on my part, so take it with a grain of salt. Or maybe a pound. I don't know.

다시 한번 "Vertex Caching and Shading" 섹션의 면책 조항을 반복합니다. 그 내용의 일부는 제 추측에 기반하므로 약간의 의구심을 가지고 받아들이시기 바랍니다. 아니면 많은 의구심을요. 잘 모르겠습니다.

I'm also not going into any detail on how scratch/cache memory is managed; the buffer sizes depend (primarily) on the size of batches you process and the number of vertex output attributes you expect. Buffer sizing and management is *really* important for performance, but I can't meaningfully explain it here, nor do I want to; while interesting, this stuff is very specific to whatever hardware you're talking about, and not really very insightful.

또한 스크래치/캐시 메모리가 어떻게 관리되는지에 대해서는 자세히 다루지 않겠습니다. 버퍼 크기는 주로 처리하는 batch의 크기와 예상되는 vertex 출력 attribute의 수에 따라 달라집니다. 버퍼 크기 조정 및 관리는 성능에 *매우* 중요하지만, 여기서 의미 있게 설명할 수도 없고 그러고 싶지도 않습니다. 흥미롭긴 하지만 이 내용은 다루는 하드웨어에 매우 구체적이며, 통찰을 주기 어렵습니다.
