# A trip through the Graphics Pipeline 2011, part 5 | The ryg blog

Source: https://fgiesen.wordpress.com/2011/07/05/a-trip-through-the-graphics-pipeline-2011-part-5/

*This post is part of the series [“A trip through the Graphics Pipeline 2011”](https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/).*

*이 글은 [“A trip through the Graphics Pipeline 2011”](https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/) 시리즈의 일부입니다.*

After the last post about texture samplers, we’re now back in the 3D frontend. We’re done with vertex shading, so now we can start actually rendering stuff, right? Well, not quite. You see, there’s a bunch still left to do before we actually start rasterizing primitives. So much so in fact that we’re not going to see any rasterization in this post – that’ll have to wait until next time.

texture sampler에 관한 지난 글에 이어, 이제 다시 3D frontend로 돌아왔습니다. vertex shading은 끝났으니, 이제 실제로 무언가를 렌더링하기 시작할 수 있겠죠? 음, 아직은 아닙니다. 실제로 primitive를 래스터화하기 전에 해야 할 일이 아직 상당히 남아 있습니다. 사실 이번 글에서는 래스터화를 전혀 다루지 않을 것입니다 — 그건 다음 편으로 미뤄야겠습니다.

### Primitive Assembly

When we left the vertex pipeline, we had just gotten a block of shaded vertices back from the shader units, with the implicit promise that this block contains an integral number of primitives – i.e., we don’t allow triangles, lines or patches to be split across multiple blocks. This is important, because it means we can truly treat each block independently and never need to buffer more than one block of shader output – we can, of course, but we don’t have to.

vertex pipeline을 떠날 때, shader unit으로부터 shading된 vertex 블록을 받았습니다. 이 블록에는 정수 개수의 primitive가 포함된다는 암묵적인 약속이 있었습니다 — 즉, triangle, line, patch가 여러 블록에 걸쳐 분할되는 것은 허용되지 않습니다. 이는 매우 중요한데, 각 블록을 완전히 독립적으로 처리할 수 있으며 shader 출력의 블록을 하나 이상 버퍼링할 필요가 없기 때문입니다 — 물론 그렇게 할 수도 있지만, 반드시 그래야 하는 것은 아닙니다.

The next step is to assemble all the vertices belonging to a single primitive (hence “primitive assembly”). If that primitive happens to be a point, this just reads exactly one vertex and passes it on. If it’s lines, it reads two vertices. If it’s triangles, three. And so on for patches with larger numbers of control points.

다음 단계는 하나의 primitive를 구성하는 모든 vertex를 조합하는 것입니다 (그래서 “primitive assembly”라는 이름이 붙었습니다). 해당 primitive가 점이라면 vertex 하나를 읽어 전달합니다. line이라면 두 개, triangle이라면 세 개를 읽습니다. control point 수가 더 많은 patch의 경우도 마찬가지입니다.

In short, all that happens here is that we gather vertices. We can either do this by reading the original index buffer and keeping a copy of our vertex index->cache position map around (as I described), or we can store the indices for the fully expanded primitives along with the shaded vertex data, which might take a bit more space for the output buffer but means we don’t have to read the indices again here. Either way works fine.

요컨대, 여기서 일어나는 일은 vertex를 수집하는 것입니다. 이전에 설명한 것처럼 원래의 index buffer를 읽고 vertex index->cache position 맵의 사본을 유지하는 방법을 사용할 수도 있고, 또는 완전히 확장된 primitive의 index를 shading된 vertex 데이터와 함께 저장하는 방법을 사용할 수도 있습니다. 후자는 출력 버퍼 공간을 조금 더 차지하지만 여기서 index를 다시 읽을 필요가 없다는 장점이 있습니다. 두 방식 모두 잘 동작합니다.

And now we have expanded out all the vertices that make up a primitive. In other words, we now have complete triangles, not just a bunch of vertices. So can we rasterize them already? Not quite.

이제 primitive를 구성하는 모든 vertex를 확장하였습니다. 다시 말해, 단순한 vertex 묶음이 아니라 완성된 triangle을 갖게 되었습니다. 그렇다면 이제 래스터화할 수 있을까요? 아직은 아닙니다.

### Viewport culling and clipping

Oh yeah, that. Yeah, I guess we’d better do that first, huh? This is one part of pipeline that really does exactly what you’d expect, pretty much the way you would expect it too (i.e. the way it’s explained in the docs). So I’m not gonna explain polygon clipping in general here, you can look that up in any computer graphics textbook, although most make a terrible mess of it; if you want a good explanation, use Jim Blinn’s (chapter 13 of [this book](http://www.amazon.com/Jim-Blinns-Corner-Graphics-Pipeline/dp/1558603875)), although you probably want to pass on his alternative [0,w] clip space these days, to avoid confusion if nothing else.

아, 맞다, 그게 있었죠. 그걸 먼저 해야겠군요. 이 부분은 pipeline에서 문서에 설명된 대로 정확히 예상한 방식으로 동작하는 몇 안 되는 단계 중 하나입니다. 그래서 여기서 polygon clipping을 일반적으로 설명하지는 않겠습니다 — 어떤 컴퓨터 그래픽스 교재에서도 찾아볼 수 있으니까요. 단, 대부분의 교재는 설명이 엉망이라는 점에 유의하세요. 좋은 설명을 원한다면 Jim Blinn의 [이 책](http://www.amazon.com/Jim-Blinns-Corner-Graphics-Pipeline/dp/1558603875) 13장을 참고하세요. 다만 그가 제안하는 대안적인 [0,w] clip space는 혼란을 피하기 위해서라도 요즘은 쓰지 않는 편이 낫습니다.

Anyway, clipping. The short version is this: Your vertex shader returns vertex positions on homogeneous clip space. Clip space is chosen to make the equations that describe the view frustum as simple as possible; in the case of D3D, they are ![-w \le x \le w](https://s0.wp.com/latex.php?latex=-w+%5Cle+x+%5Cle+w&bg=f9f7f5&fg=444444&s=0&c=20201002), ![-w \le y \le w](https://s0.wp.com/latex.php?latex=-w+%5Cle+y+%5Cle+w&bg=f9f7f5&fg=444444&s=0&c=20201002), ![0 \le z \le w](https://s0.wp.com/latex.php?latex=0+%5Cle+z+%5Cle+w&bg=f9f7f5&fg=444444&s=0&c=20201002), and ![0 < w](https://s0.wp.com/latex.php?latex=0+%3C+w&bg=f9f7f5&fg=444444&s=0&c=20201002); note that all the last equation really does is exclude the homogeneous point (0,0,0,0), which is something of a degenerate case.

어쨌든, clipping입니다. 요약하면 이렇습니다: vertex shader는 homogeneous clip space에서의 vertex 위치를 반환합니다. clip space는 view frustum을 기술하는 방정식을 최대한 단순하게 만들기 위해 선택됩니다. D3D의 경우 그 조건은 ![-w \le x \le w](https://s0.wp.com/latex.php?latex=-w+%5Cle+x+%5Cle+w&bg=f9f7f5&fg=444444&s=0&c=20201002), ![-w \le y \le w](https://s0.wp.com/latex.php?latex=-w+%5Cle+y+%5Cle+w&bg=f9f7f5&fg=444444&s=0&c=20201002), ![0 \le z \le w](https://s0.wp.com/latex.php?latex=0+%5Cle+z+%5Cle+w&bg=f9f7f5&fg=444444&s=0&c=20201002), 그리고 ![0 < w](https://s0.wp.com/latex.php?latex=0+%3C+w&bg=f9f7f5&fg=444444&s=0&c=20201002)입니다. 마지막 조건은 실질적으로 homogeneous point (0,0,0,0)을 배제하는 것으로, 이는 일종의 퇴화 케이스에 해당합니다.

We first need to find out if the triangle is partially or even completely outside any of these clip planes. This can be done very efficiently using [Cohen-Sutherland](http://en.wikipedia.org/wiki/Cohen%E2%80%93Sutherland)-style out-codes. You compute the clip out-code (or just clip-code) for each vertex (this can be done at vertex shading time and stored along with the positions, for example). Then, for each primitive, the bitwise AND of the clip-codes will tell you all the view-frustum planes that *all* vertices in the primitive are on the wrong side of (if there’s any, that means the primitive is completely outside the view frustum and can be thrown away), and the bitwise OR of the clip-codes will tell you the planes that you need to clip the primitive against. Given the clipcodes, all this is just a few gates worth of hardware – simple stuff.

먼저 triangle이 이 clip plane들 중 하나라도 부분적으로 또는 완전히 벗어나 있는지를 확인해야 합니다. 이는 [Cohen-Sutherland](http://en.wikipedia.org/wiki/Cohen%E2%80%93Sutherland) 방식의 out-code를 사용하여 매우 효율적으로 처리할 수 있습니다. 각 vertex에 대해 clip out-code(또는 그냥 clip-code)를 계산합니다 (예를 들어, vertex shading 시점에 위치 정보와 함께 저장할 수 있습니다). 이후 각 primitive에 대해, clip-code들의 bitwise AND를 취하면 primitive의 *모든* vertex가 잘못된 쪽에 있는 view-frustum plane을 알 수 있습니다 (해당하는 plane이 하나라도 있으면 그 primitive는 view frustum 완전히 밖에 있으므로 버릴 수 있습니다). bitwise OR를 취하면 primitive를 clip해야 할 plane을 알 수 있습니다. clip-code가 주어지면 이 모든 처리는 하드웨어 게이트 몇 개로 충분합니다 — 매우 단순한 작업입니다.

Additionally, the shaders can also generate a set of “cull distances” (a triangle will be discarded if any one cull distance for all vertices is less than zero), and a set of “clip distances” (which define additional clipping planes). These get considered for primitive rejection/clip testing too.

추가로, shader는 “cull distance” 집합(모든 vertex에 대해 어느 하나의 cull distance라도 0 미만이면 triangle이 폐기됨)과 “clip distance” 집합(추가적인 clipping plane을 정의함)을 생성할 수도 있습니다. 이 값들도 primitive 거부 및 clip 테스트에서 함께 고려됩니다.

The actual clipping process, if invoked, can take one of two forms: we can either use an actual polygon clipping algorithm (which adds extra vertices and triangles), or we can add the clipping planes as extra edge equations to the rasterizer (if that sounds like gibberish to you, wait until the next part where I explain rasterization – it’ll ask make sense eventually). The latter is more elegant and doesn’t require an actual polygon clipper at all, but we need to be able to handle all normalized 32-bit floating point values as valid vertex coordinates; there might be a trick for building a fast HW rasterizer that does this, but it seems tricky to say the least. So I’m assuming there’s an actual clipper, with all that involves (generation of extra triangles etc). This is a nuisance, but it’s also very infrequent (more so than you think, I’ll get to that in a second), so it’s not a big deal. Not sure if that’s special hardware either, or if that path grabs a shader unit to do the actual clipping; depends on whether dispatching a new vertex shading load at this stage is awkward or not, how big a dedicated clipping unit is, and how many of them you need. I don’t know the answer to these questions, but at least from the performance side of things, it doesn’t much matter: we don’t really clip that often. That’s because we can use guard-band clipping.

실제 clipping 과정은, 호출될 경우, 두 가지 형태 중 하나를 취할 수 있습니다. 실제 polygon clipping 알고리즘을 사용하여 추가 vertex와 triangle을 생성하는 방식이 있고, 또는 clipping plane을 rasterizer의 추가 edge 방정식으로 추가하는 방식이 있습니다 (이게 무슨 말인지 모르겠다면, 다음 파트에서 래스터화를 설명할 때까지 기다리세요 — 결국에는 이해가 될 것입니다). 후자가 더 우아하며 실제 polygon clipper가 전혀 필요하지 않지만, 모든 정규화된 32비트 부동소수점 값을 유효한 vertex 좌표로 처리할 수 있어야 합니다. 이를 구현하는 빠른 하드웨어 rasterizer를 만드는 트릭이 있을 수도 있지만, 적어도 까다로운 것은 분명합니다. 따라서 실제 clipper가 있다고 가정하겠습니다 (추가 triangle 생성 등을 포함하여). 이는 번거롭지만, 매우 드물게 발생하는 일이기도 합니다 (여러분이 생각하는 것보다 훨씬 드문데, 잠시 후에 다루겠습니다). 그래서 큰 문제가 아닙니다. 이것이 전용 하드웨어인지, 아니면 실제 clipping을 위해 shader unit을 가져오는 방식인지도 불분명합니다. 이 단계에서 새로운 vertex shading 로드를 디스패치하는 것이 어색한지, 전용 clipping unit의 크기가 얼마나 되는지, 몇 개가 필요한지에 따라 다릅니다. 이 질문들에 대한 답은 알 수 없지만, 적어도 성능 측면에서는 그다지 중요하지 않습니다. 실제로 clipping은 자주 발생하지 않기 때문입니다. 그 이유는 guard-band clipping을 사용할 수 있기 때문입니다.

### Guard-band clipping

The name is something of a misnomer; it’s not a fancy way of doing clipping. In fact, it’s quite the opposite: a straight-forward way of not doing clipping. :)

이름이 다소 잘못된 표현입니다. clipping을 멋지게 하는 방법이 아닙니다. 오히려 정반대로, clipping을 하지 않는 직관적인 방법입니다. :)

The underlying idea is very simple: Most primitives that are partially outside the left, right, top and bottom clip planes don’t need to be clipped at all. Triangle rasterization on GPUs works by, in effect, scanning over the full screen area (or more precisely, the scissor rect) and asking for every pixel: “is this pixel covered by the current triangle?” (In reality it’s a bit more complicated and way more efficient than that, but that’s the general idea). And that works just as well for triangles completely within the viewport as it does for triangles that extend past, say, the right and top clipping planes. As long as our triangle coverage test is reliable, we don’t need to clip against the left, right, top and bottom planes at all!

기본 아이디어는 매우 단순합니다. 왼쪽, 오른쪽, 위, 아래 clip plane 밖으로 부분적으로 벗어난 대부분의 primitive는 전혀 clipping이 필요하지 않습니다. GPU에서의 triangle rasterization은 사실상 전체 화면 영역(더 정확하게는 scissor rect)을 스캔하면서 모든 픽셀에 대해 “이 픽셀이 현재 triangle에 포함되는가?”라고 묻는 방식으로 작동합니다 (실제로는 좀 더 복잡하고 훨씬 효율적이지만, 그게 기본 개념입니다). 이 방식은 viewport 완전히 내부에 있는 triangle뿐만 아니라, 예를 들어 오른쪽이나 위쪽 clipping plane 밖으로 벗어난 triangle에 대해서도 동일하게 잘 동작합니다. triangle coverage 테스트가 신뢰할 수 있는 한, 왼쪽, 오른쪽, 위, 아래 plane에 대해 clipping을 전혀 할 필요가 없습니다!

That test is usually done in integer arithmetic with some fixed precision. And eventually, as you move say one triangle vertex further and further out, you’ll get integer overflows and wrong test results. I think we can all agree that the rasterizer producing pixels that aren’t actually inside the triangle is, at the very least, extremely offensive behavior and should be illegal! Which it in fact is – hardware that does this is in violation of the spec.

이 테스트는 보통 고정 정밀도의 정수 연산으로 수행됩니다. triangle vertex 하나를 점점 더 멀리 이동시키다 보면 결국 정수 오버플로우가 발생하고 잘못된 테스트 결과가 나옵니다. rasterizer가 triangle 내부에 실제로 없는 픽셀을 생성하는 것은 아무리 봐도 극히 불쾌한 동작이며 허용되어서는 안 된다는 데 모두 동의할 것입니다! 실제로 이는 위법입니다 — 이를 수행하는 하드웨어는 스펙을 위반하는 것입니다.

There’s two solutions for this problem: The first is to make sure that your triangle tests never, ever generate the wrong results, no matter how your input triangle looks. If you manage that, then you don’t ever need to clip against the aforementioned four planes. This is called “infinite guard-band” because, well, the guard-band is effectively infinite. Solution two is to clip triangles eventually, just as they’re about to go outside the safe range where the rasterizer calculations can’t overflow. For example, say that your rasterizer has enough internal bits to deal with integer triangle coordinates that have ![-32768 \le X \le 32767](https://s0.wp.com/latex.php?latex=-32768+%5Cle+X+%5Cle+32767&bg=f9f7f5&fg=444444&s=0&c=20201002), ![-32768 \le Y \le 32767](https://s0.wp.com/latex.php?latex=-32768+%5Cle+Y+%5Cle+32767&bg=f9f7f5&fg=444444&s=0&c=20201002) (note I’m using capital X and Y to denote screen-space positions; I’ll stick with this convention). You still do your viewport cull test (i.e. “is this triangle outside the view frustum”) with the regular view planes, but only actually clip against the guard-band clip planes which are chosen so that after the projection and viewport transforms, the resulting coordinates are in the safe range. I guess it’s time for an image:

이 문제에 대한 해결책은 두 가지입니다. 첫 번째는 입력 triangle이 어떤 모양이든 상관없이 triangle 테스트가 절대로 잘못된 결과를 생성하지 않도록 보장하는 것입니다. 그렇게 할 수 있다면 앞서 언급한 네 개의 plane에 대해 clipping을 전혀 할 필요가 없습니다. 이를 “infinite guard-band”라고 부르는데, guard-band가 사실상 무한하기 때문입니다. 두 번째 해결책은 rasterizer 계산이 오버플로우될 수 없는 안전 범위를 벗어나려는 순간에 triangle을 clipping하는 것입니다. 예를 들어, rasterizer의 내부 비트가 ![-32768 \le X \le 32767](https://s0.wp.com/latex.php?latex=-32768+%5Cle+X+%5Cle+32767&bg=f9f7f5&fg=444444&s=0&c=20201002), ![-32768 \le Y \le 32767](https://s0.wp.com/latex.php?latex=-32768+%5Cle+Y+%5Cle+32767&bg=f9f7f5&fg=444444&s=0&c=20201002) 범위의 정수 triangle 좌표를 처리하기에 충분하다고 가정해 봅시다 (대문자 X, Y는 screen-space 위치를 나타냅니다; 이 표기법을 계속 사용하겠습니다). viewport cull 테스트 (즉 “이 triangle이 view frustum 밖에 있는가”)는 여전히 일반 view plane으로 수행하지만, 실제 clipping은 projection 및 viewport 변환 후 결과 좌표가 안전 범위에 들어오도록 선택된 guard-band clip plane에 대해서만 수행합니다. 이제 그림을 볼 시간인 것 같습니다:

[![Guard-band clipping illustration](https://fgiesen.wordpress.com/wp-content/uploads/2011/07/guardband_clip.png?w=497 "Guard-band clipping")](https://fgiesen.wordpress.com/wp-content/uploads/2011/07/guardband_clip.png)

Guard-band clipping

The small white rectangle with blue outline that’s roughly in the middle represents our viewport, while the big salmon-colored area around it is our guard band. It looks like a small viewport in this image, but I actually picked a huge one so you can see anything! With our -32768 .. 32767 guard-band clip range, that viewport would be about 5500 pixels wide – yes, that’s some huge triangles right there :). Anyway, the triangles show off some of the important cases. The yellow triangle is the most common case – a triangle that extends outside the viewport but not the guard band. This just gets passed straight through, no further processing necessary. The green triangle is fully within the guard band, but outside the viewport region, so it would never get here – it’s been rejected above by the viewport cull. The blue triangle extends outside the guard-band clip region and would need to be clipped, but again it’s fully outside the viewport region and gets rejected by the viewport cull. Finally, the purple triangle extends both inside the viewport and outside the guard band, and so actually needs to be clipped.

Guard-band clipping

대략 가운데에 있는 파란 테두리의 작은 흰 사각형이 viewport를 나타내고, 그 주변의 넓은 연어색 영역이 guard band입니다. 이미지에서는 viewport가 작아 보이지만, 실제로는 무언가를 보이게 하려고 매우 크게 설정했습니다! -32768 .. 32767 guard-band clip 범위에서 해당 viewport는 약 5500픽셀 너비가 될 것입니다 — 그야말로 엄청난 triangle이죠 :). 어쨌든, triangle들은 몇 가지 중요한 케이스를 보여줍니다. 노란 triangle이 가장 흔한 케이스로 — viewport 밖으로는 벗어나지만 guard band 밖으로는 벗어나지 않는 triangle입니다. 이는 그냥 통과되고, 추가 처리가 필요하지 않습니다. 초록 triangle은 guard band 안에 완전히 들어 있지만 viewport 영역 밖에 있어서, 이 단계까지 오지 않습니다 — 위에서 viewport cull에 의해 이미 거부됩니다. 파란 triangle은 guard-band clip 영역 밖으로 벗어나 clipping이 필요하지만, 역시 viewport 영역 밖에 완전히 있어 viewport cull에 의해 거부됩니다. 마지막으로, 보라 triangle은 viewport 안쪽과 guard band 바깥쪽 모두에 걸쳐 있어서 실제로 clipping이 필요합니다.

As you can see, the kinds of triangles you need to actually have to clip against the four side planes are pretty extreme. As said, it’s infrequent – don’t worry about it.

보시다시피, 네 개의 side plane에 대해 실제로 clipping이 필요한 triangle은 매우 극단적인 경우에 해당합니다. 앞서 말했듯이 이는 드문 일이니 — 걱정하지 않아도 됩니다.

### Aside: Getting clipping right

None of this should be terribly surprising; nor should it sound too difficult, at least if you’re familiar with the algorithms. But the devil’s in the details, always. Here’s some of the non-obvious rules the triangle clipper has to obey in practice. If it ever breaks *any* of these rules, there’s cases where it will produce cracks between adjacent triangles that share an edge. This isn’t allowed.

이 내용들이 크게 놀랍거나 너무 어렵게 느껴지지는 않을 것입니다 — 적어도 알고리즘에 익숙한 분이라면요. 하지만 언제나 그렇듯 세부 사항에 함정이 있습니다. 다음은 실제로 triangle clipper가 반드시 지켜야 하는, 쉽게 놓칠 수 있는 규칙들입니다. 이 규칙들 중 *하나라도* 어기면, 같은 edge를 공유하는 인접 triangle 사이에 틈(crack)이 생기는 경우가 발생합니다. 이는 허용되지 않습니다.

* Vertex positions that are inside the view frustum must be preserved, bit-exact, by the clipper.
* Clipping an edge AB against a plane must produce the same results, bit-exact, as clipping the edge BA (orientation reversed) against that plane. (This can be ensured by either making the math completely symmetric, or always clipping an edge in the same direction, say from the outside in).
* Primitives that are clipped against multiple planes must always clip against planes in the same order. (Either that or clip against all planes at once)
* If you use a guard band, you *must* clip against the guard band planes; you can’t use a guard band for some triangles but then clip against the original viewport planes if you actually need to clip. Again, failing to do this will cause cracks – and if I remember correctly there was actually a piece of graphics hardware in the bad old days that shipped with this bug enshrined in silicon. Oops. :)

* view frustum 내부에 있는 vertex 위치는 clipper에 의해 비트 단위로 정확하게 보존되어야 합니다.
* edge AB를 plane에 대해 clipping한 결과는 edge BA(방향 반전)를 같은 plane에 대해 clipping한 결과와 비트 단위로 동일해야 합니다. (수학을 완전히 대칭적으로 만들거나, 항상 같은 방향(예: 외부에서 내부 방향)으로 edge를 clipping하면 이를 보장할 수 있습니다.)
* 여러 plane에 대해 clipping되는 primitive는 항상 같은 순서로 plane에 대해 clipping해야 합니다. (그렇지 않으면 모든 plane에 대해 한 번에 clipping해야 합니다.)
* guard band를 사용한다면, guard band plane에 대해 반드시 clipping해야 합니다. 일부 triangle에는 guard band를 사용하고 실제 clipping이 필요할 때는 원래 viewport plane에 대해 clipping하는 방식은 허용되지 않습니다. 이를 지키지 않으면 역시 틈이 생깁니다 — 기억이 맞다면, 과거에 실제로 이 버그가 실리콘에 각인된 채로 출시된 그래픽 하드웨어가 있었습니다. 이런. :)

### Those pesky near and far planes

Okay, so we have a really nice quick solution for the 4 side planes, but what about near and far? Particularly the near plane is bothersome, since with all the stuff that’s only slightly outside the viewport handled, that’s the plane we do most of our clipping for. So what can we do? A z guard band? But how would that work – we’re not actually rasterizing along the z axis at all! In fact, it’s just some value we interpolate over the triangle, damn!

좋습니다, 4개의 side plane에 대한 훌륭하고 빠른 해결책이 있지만, near plane과 far plane은 어떨까요? 특히 near plane이 골칫거리입니다. viewport를 약간 벗어난 것들은 모두 처리됐는데, 대부분의 clipping이 일어나는 plane이 바로 이것입니다. 그렇다면 어떻게 할 수 있을까요? z guard band? 하지만 그게 어떻게 작동할 수 있을까요 — z 축 방향으로는 실제로 래스터화를 전혀 하지 않으니까요! 사실 z는 그저 triangle 위에서 보간되는 값일 뿐인데, 이런!

On the plus side, though, it’s just some value we interpolate over the triangle. And in fact the z-near test (![Z < 0](https://s0.wp.com/latex.php?latex=Z+%3C+0&bg=f9f7f5&fg=444444&s=0&c=20201002)) is *really easy* to do once you interpolate Z – it’s just the sign bit. z-far (![Z > 1](https://s0.wp.com/latex.php?latex=Z+%3E+1&bg=f9f7f5&fg=444444&s=0&c=20201002)) is an extra compare though (not I’m using Z not z here, i.e. these are “screen” or post-projection coordinates). But still, we’re doing Z-compares per pixel anyway (Z test!), so it’s not a big extra expense. It depends, but doing z-clip this way is definitely an option. And you need to be able to skip z-near/z-far clipping if you want to support things like NVidias ‘depth clamp’ OpenGL extension; in fact, I would argue the existence of that extension is a pretty good hint that they’re doing this, or at least used to for a while.

하지만 긍정적인 면도 있습니다 — z는 그저 triangle 위에서 보간되는 값일 뿐입니다. 실제로 Z를 보간하고 나면 z-near 테스트 (![Z < 0](https://s0.wp.com/latex.php?latex=Z+%3C+0&bg=f9f7f5&fg=444444&s=0&c=20201002))는 *매우 쉽습니다* — 그냥 부호 비트만 확인하면 됩니다. z-far (![Z > 1](https://s0.wp.com/latex.php?latex=Z+%3E+1&bg=f9f7f5&fg=444444&s=0&c=20201002))는 추가 비교 연산이 필요하지만 (여기서 소문자 z가 아닌 대문자 Z를 사용하는 것에 주목하세요, 즉 “screen” 또는 post-projection 좌표입니다), 어차피 픽셀마다 Z 비교를 하고 있으므로 (Z test!), 추가 비용이 크지 않습니다. 경우에 따라 다르지만, z-clip을 이런 방식으로 처리하는 것은 분명히 선택 가능한 방법입니다. 그리고 NVidia의 ‘depth clamp’ OpenGL extension 같은 것을 지원하려면 z-near/z-far clipping을 생략할 수 있어야 합니다. 사실 저는 그 extension의 존재 자체가 그들이 이 방식을 사용하고 있거나, 적어도 한동안 사용했다는 꽤 좋은 힌트라고 생각합니다.

So we’re down to one of the regular clip planes: ![0 < w](https://s0.wp.com/latex.php?latex=0+%3C+w&bg=f9f7f5&fg=444444&s=0&c=20201002). Can we get rid of this one too? The answer is yes, with a rasterization algorithm that works in homogeneous coordinates, e.g. [this one](http://www.cs.unc.edu/~olano/papers/2dh-tri/). I’m not sure whether hardware uses that one though. It’s nice an elegant, but it seems like it would be hard to obey the (very strict!) D3D11 rasterization rules to the letter using that algorithm. But maybe there’s some cool tricks that I’m not aware of. Anyway, that’s about it with clipping.

이제 일반 clip plane 중 하나가 남았습니다: ![0 < w](https://s0.wp.com/latex.php?latex=0+%3C+w&bg=f9f7f5&fg=444444&s=0&c=20201002). 이것도 없앨 수 있을까요? 답은 yes입니다 — homogeneous 좌표에서 작동하는 rasterization 알고리즘 ([이것](http://www.cs.unc.edu/~olano/papers/2dh-tri/) 등)을 사용하면 됩니다. 하지만 하드웨어가 실제로 이것을 사용하는지는 확실하지 않습니다. 우아하긴 하지만, 그 알고리즘으로 (매우 엄격한!) D3D11 rasterization 규칙을 글자 그대로 준수하기는 어려울 것 같습니다. 물론 제가 모르는 멋진 트릭이 있을 수도 있습니다. 어쨌든, clipping에 관해서는 여기까지입니다.

### Projection and viewport transform

Projection just takes the x, y and z coordinates and divides them by w (unless you’re using a homogeneous rasterizer which doesn’t actually project – but I’ll ignore that possibility in the following). This gives us normalized device coordinates, or NDCs, between -1 and 1. We then apply the viewport transform which maps the projected x and y to pixel coordinates (which I’ll call X and Y) and the projected z into the range [0,1] (I’ll call this value Z), such that at the z-near plane Z=0 and at the z-far plane Z=1.

Projection은 단순히 x, y, z 좌표를 w로 나누는 것입니다 (homogeneous rasterizer를 사용하는 경우 실제로 projection을 하지 않습니다만 — 이 가능성은 이후에는 무시하겠습니다). 이를 통해 -1에서 1 사이의 normalized device coordinates, 즉 NDC를 얻습니다. 그런 다음 viewport transform을 적용하여 projected x와 y를 픽셀 좌표 (X와 Y로 표기)로, projected z를 [0,1] 범위 (이 값을 Z라 표기)로 매핑합니다. z-near plane에서 Z=0, z-far plane에서 Z=1이 됩니다.

At this point, we also snap pixels to fractional coordinates on the sub-pixel grid. As of D3D11, hardware is required to have exactly 8 bits of subpixel precision for triangle coordinates. This snapping turns some *very* thin slivers (which would otherwise cause problems) into degenerate triangles (which don’t need to be rendered at all).

이 시점에서 픽셀을 sub-pixel grid의 분수 좌표에 스냅하기도 합니다. D3D11부터 하드웨어는 triangle 좌표에 대해 정확히 8비트의 subpixel 정밀도를 가져야 합니다. 이 스냅은 (그렇지 않으면 문제를 일으킬 수 있는) *매우* 얇은 sliver들을 퇴화된 triangle로 변환하여 (아예 렌더링하지 않아도 됩니다).

### Back-face and other triangle culling

Once we have X and Y for all vertices, we can calculate the signed triangle area using a cross product of the edge vectors. If the area is negative, the triangle is wound counter-clockwise (here, negative areas correspond to counter-clockwise because we’re now in the pixel coordinate space, and in D3D pixel space y increases downwards not upwards, so signs are inverted). If the area is positive, it’s wound clockwise. If it’s zero, it’s degenerate and doesn’t cover any pixels, so it can be safely culled. At this point, we know the triangle orientation so we can do back-face culling (if enabled).

모든 vertex의 X와 Y를 구하면, edge 벡터의 외적을 이용하여 signed triangle 면적을 계산할 수 있습니다. 면적이 음수이면 triangle은 반시계 방향으로 감겨 있습니다 (여기서 음수 면적이 반시계 방향에 해당하는 이유는, 현재 픽셀 좌표 공간에 있고 D3D 픽셀 공간에서는 y가 위가 아닌 아래로 증가하기 때문에 부호가 반전되기 때문입니다). 면적이 양수이면 시계 방향입니다. 면적이 0이면 퇴화된(degenerate) triangle로 픽셀을 전혀 커버하지 않으므로 안전하게 cull할 수 있습니다. 이 시점에서 triangle 방향을 알고 있으므로 back-face culling을 수행할 수 있습니다 (활성화된 경우).

And that’s it! We’re now ready for rasterization… almost. Actually we have to do triangle setup first. But doing that requires some knowledge of how rasterization will be performed, so I’ll put that off until the next part… see you then!

이제 끝입니다! 래스터화 준비가 거의 됐습니다… 실제로는 먼저 triangle setup을 해야 합니다. 하지만 그러려면 래스터화가 어떻게 수행될지에 대한 지식이 필요하므로, 다음 파트로 미루겠습니다… 그럼 다음에 뵙겠습니다!

### Final remarks

Again, I skipped some parts and simplified others, so here’s the usual reminder that things are a bit more complicated in reality: For example, I pretended that you just use the regular homogeneous clipping algorithm. Mostly, you do – but you can have some vertex shader attributes flagged as using screen-space linear instead of perspective-correct interpolation. Now, the regular homogeneous clip always does perspective-correct interpolation; in the case of screen-space linear attributes, you actually need to do some extra work to make it not perspective-correct. :)

다시 한번, 일부 내용은 건너뛰고 다른 부분은 단순화했으므로, 실제로는 조금 더 복잡하다는 점을 상기시켜 드립니다. 예를 들어, 일반적인 homogeneous clipping 알고리즘을 그냥 사용한다고 가정했습니다. 대부분의 경우 그렇습니다만 — 일부 vertex shader 속성은 perspective-correct 보간 대신 screen-space linear 보간을 사용하도록 플래그를 설정할 수 있습니다. 그런데 일반 homogeneous clip은 항상 perspective-correct 보간을 수행합니다. screen-space linear 속성의 경우, perspective-correct가 되지 않도록 추가 작업을 해야 합니다. :)

I talk about primitives some of the time, but mostly I’m just focusing on triangles here. Points and lines aren’t hard, but let’s be honest, they’re not what we’re here for either. You can work out the details if you’re interested. :)

간간이 primitive 전반에 대해 이야기하지만, 이 글에서는 주로 triangle에 집중하고 있습니다. point와 line은 어렵지 않지만, 솔직히 말해 우리가 여기 있는 이유도 아닙니다. 관심이 있다면 세부 사항을 직접 정리해 보세요. :)

There’s tons of rasterization algorithms out there, some of which (like Olanos 2DH method that I cited) allow you to skip nearly all clipping, but as I mentioned, D3D11 has very strict requirements on the triangle rasterizer so there’s not much wiggle room for HW implementations; I’m not sure if those methods can be tweaked to exactly follow the spec (there’s a lot of subtle points that I’ll cover next time). So here and in the following I’m assuming you can’t do the ultra-sleek thing; then again, the not-quite-so-sleek approaches I’m running with have slightly less math per pixel in the rasterizer, so they might win for HW implementations anyway. And of course I might be missing the magic pixie dust right around the corner that solves all of these problems. That occurs surprisingly often in graphics. If you know an awesome solution, give me a shout in the comments!

수많은 rasterization 알고리즘이 있으며, 그 중 일부(제가 인용한 Olano의 2DH 방법 등)는 거의 모든 clipping을 생략할 수 있게 해주지만, 앞서 언급했듯이 D3D11은 triangle rasterizer에 대한 매우 엄격한 요구사항을 두고 있어 하드웨어 구현에 재량의 여지가 많지 않습니다. 해당 방법들을 스펙을 정확히 따르도록 조정할 수 있는지는 확실하지 않습니다 (다음 번에 다룰 미묘한 사항이 많습니다). 따라서 여기서와 이후에서는 초고속 방법은 불가능하다고 가정하겠습니다. 그렇다고 해도, 제가 사용하는 다소 덜 세련된 방식은 rasterizer에서 픽셀당 연산이 약간 더 적어, 하드웨어 구현에서 더 나을 수도 있습니다. 물론 이 모든 문제를 해결하는 마법 같은 해결책이 바로 코너에 숨어 있을 수도 있습니다. 그래픽스에서는 놀랍도록 자주 그런 일이 있습니다. 훌륭한 해결책을 알고 계신다면 댓글로 알려주세요!

Lastly, the triangle culling I’m describing here is the bare minimum; for example, the class of triangles that will generate zero pixels upon rasterization is much larger than just zero-area tris, and if you can find it out quickly enough (or with few enough gates), you can drop the triangle immediately and don’t need to go through triangle setup. This is the last point where you can cull cheaply before going through triangle setup and at least some rasterization – finding other ways to early-reject tris pays off handsomely here.

마지막으로, 여기서 설명하는 triangle culling은 최소한의 수준입니다. 예를 들어, 래스터화 시 픽셀을 전혀 생성하지 않는 triangle의 종류는 면적이 0인 triangle보다 훨씬 많으며, 이를 충분히 빠르게 (또는 충분히 적은 게이트로) 알아낼 수 있다면 즉시 triangle을 버릴 수 있고 triangle setup 과정을 거칠 필요가 없습니다. 이 지점이 triangle setup과 최소한의 래스터화를 거치기 전에 저렴하게 cull할 수 있는 마지막 기회입니다 — triangle을 조기에 거부하는 다른 방법을 찾는 것이 여기서 큰 이점을 가져옵니다.