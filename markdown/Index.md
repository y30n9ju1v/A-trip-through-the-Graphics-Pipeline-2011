# A trip through the Graphics Pipeline 2011: Index | The ryg blog

Source: https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/

Welcome.

환영합니다.

This is the index page for a series of blog posts I’m currently writing about the D3D/OpenGL graphics pipelines *as actually implemented by GPUs*. A lot of this is well known among graphics programmers, and there’s tons of papers on various bits and pieces of it, but one bit I’ve been annoyed with is that while there’s both broad overviews and very detailed information on individual components, there’s not much in between, and what little there is is mostly out of date.

이 페이지는 GPU에 의해 실제로 구현되는 D3D/OpenGL graphics pipeline에 관한 블로그 포스트 시리즈의 인덱스 페이지입니다. 이 내용의 상당 부분은 그래픽스 프로그래머들 사이에서 널리 알려져 있으며, 각 요소에 대한 수많은 논문들이 존재합니다. 그러나 한 가지 아쉬운 점은, 넓은 개요와 개별 구성 요소에 대한 매우 상세한 정보는 있지만 그 중간 수준의 내용이 거의 없고, 있더라도 대부분 오래된 정보라는 점입니다.

This series is intended for graphics programmers that know a modern 3D API (at least OpenGL 2.0+ or D3D9+) well and want to know how it all looks under the hood. It’s *not* a description of the graphics pipeline for novices; if you haven’t used a 3D API, most if not all of this will be completely useless to you. I’m also assuming a working understanding of contemporary hardware design – you should at the very least know what registers, FIFOs, caches and pipelines are, and understand how they work. Finally, you need a working understanding of at least basic parallel programming mechanisms. A GPU is a massively parallel computer, there’s no way around it.

이 시리즈는 현대적인 3D API(최소 OpenGL 2.0+ 또는 D3D9+)를 충분히 이해하고 있으며, 그 내부 동작 방식을 알고 싶어하는 그래픽스 프로그래머를 대상으로 합니다. 이것은 초보자를 위한 graphics pipeline 설명이 *아닙니다*. 3D API를 사용해본 경험이 없다면 이 내용의 대부분 혹은 전부가 전혀 유용하지 않을 것입니다. 또한 현대 하드웨어 설계에 대한 기본적인 이해를 전제로 합니다. 최소한 register, FIFO, cache, pipeline이 무엇인지 알고 그 동작 방식을 이해해야 합니다. 마지막으로, 기본적인 병렬 프로그래밍 메커니즘에 대한 실용적인 이해도 필요합니다. GPU는 대규모 병렬 컴퓨터이며, 이를 피해갈 방법은 없습니다.

Some readers have commented that this is a really low-level description of the graphics pipeline and GPUs; well, it all depends on where you’re standing. GPU architects would call this a *high-level* description of a GPU. Not quite as high-level as the multicolored flowcharts you tend to see on hardware review sites whenever a new GPU generation arrives; but, to be honest, that kind of reporting tends to have a very low information density, even when it’s done well. Ultimately, it’s not meant to explain how anything actually *works* – it’s just technology porn that’s trying to show off shiny new gizmos. Well, I try to be a bit more substantial here, which unfortunately means less colors and less benchmark results, but instead lots and lots of text, a few mono-colored diagrams and even some (*shudder*) equations. If that’s okay with you, then here’s the index:

일부 독자들은 이것이 graphics pipeline과 GPU에 대한 매우 저수준(low-level)의 설명이라고 언급했습니다. 그러나 이는 보는 관점에 따라 다릅니다. GPU 아키텍트들은 이를 GPU에 대한 *고수준(high-level)* 설명이라고 부를 것입니다. 새로운 GPU 세대가 출시될 때마다 하드웨어 리뷰 사이트에서 볼 수 있는 알록달록한 순서도만큼 고수준은 아니지만, 솔직히 말해 그러한 보도는 잘 작성된 경우에도 정보 밀도가 매우 낮은 편입니다. 결국 그것은 실제로 무언가가 어떻게 *작동하는지* 설명하기 위한 것이 아니라, 화려한 새 기술을 과시하려는 기술 포르노그래피에 불과합니다. 저는 여기서 좀 더 실질적인 내용을 다루고자 합니다. 아쉽게도 그것은 색상도 적고 벤치마크 결과도 적다는 의미이지만, 대신 방대한 텍스트와 단색 다이어그램 몇 개, 그리고 몇 가지 (*흠칫*) 수식이 포함됩니다. 괜찮으시다면, 아래 인덱스를 확인하십시오.

* [Part 1](https://fgiesen.wordpress.com/2011/07/01/a-trip-through-the-graphics-pipeline-2011-part-1/): Introduction; the Software stack.
* [Part 2](https://fgiesen.wordpress.com/2011/07/02/a-trip-through-the-graphics-pipeline-2011-part-2/): GPU memory architecture and the Command Processor.
* [Part 3](https://fgiesen.wordpress.com/2011/07/03/a-trip-through-the-graphics-pipeline-2011-part-3/): 3D pipeline overview, vertex processing.
* [Part 4](https://fgiesen.wordpress.com/2011/07/04/a-trip-through-the-graphics-pipeline-2011-part-4/): Texture samplers.
* [Part 5](https://fgiesen.wordpress.com/2011/07/05/a-trip-through-the-graphics-pipeline-2011-part-5/): Primitive Assembly, Clip/Cull, Projection, and Viewport transform.
* [Part 6](https://fgiesen.wordpress.com/2011/07/06/a-trip-through-the-graphics-pipeline-2011-part-6/): (Triangle) rasterization and setup.
* [Part 7](https://fgiesen.wordpress.com/2011/07/08/a-trip-through-the-graphics-pipeline-2011-part-7/): Z/Stencil processing, 3 different ways.
* [Part 8](https://fgiesen.wordpress.com/2011/07/10/a-trip-through-the-graphics-pipeline-2011-part-8/): Pixel processing – “fork phase”.
* [Part 9](https://fgiesen.wordpress.com/2011/07/12/a-trip-through-the-graphics-pipeline-2011-part-9/): Pixel processing – “join phase”.
* [Part 10](https://fgiesen.wordpress.com/2011/07/20/a-trip-through-the-graphics-pipeline-2011-part-10/): Geometry Shaders.
* [Part 11](https://fgiesen.wordpress.com/2011/08/14/a-trip-through-the-graphics-pipeline-2011-part-11/): Stream-Out.
* [Part 12](https://fgiesen.wordpress.com/2011/09/06/a-trip-through-the-graphics-pipeline-2011-part-12/): Tessellation.
* [Part 13](https://fgiesen.wordpress.com/2011/10/09/a-trip-through-the-graphics-pipeline-2011-part-13/): Compute Shaders.

[![CC0](https://i0.wp.com/i.creativecommons.org/p/zero/1.0/88x31.png)](http://creativecommons.org/publicdomain/zero/1.0/)  
  
To the extent possible under law,  
 [Fabian Giesen](https://fgiesen.wordpress.com)  
has waived all copyright and related or neighboring rights to  
A trip through the Graphics Pipeline 2011.

법률이 허용하는 최대 범위 내에서, [Fabian Giesen](https://fgiesen.wordpress.com)은 "A trip through the Graphics Pipeline 2011"에 대한 모든 저작권 및 관련 인접 권리를 포기하였습니다.