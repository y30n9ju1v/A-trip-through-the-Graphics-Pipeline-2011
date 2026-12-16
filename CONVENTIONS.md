# 『그래픽스 파이프라인 여행 (2011)』 한국어 번역 가이드

이 문서는 Fabian Giesen(ryg)의 *A trip through the Graphics Pipeline 2011* 시리즈(CC0 퍼블릭 도메인)를 출판 수준의 자연스러운 한국어 AsciiDoc(`.adoc`) 도서로 번역하기 위한 지침입니다.

---

## 1. 문체와 어조 (Tone & Register)

- **기본 문체**: 명쾌하고 신뢰감을 주는 기술서 **하십시오체(`~합니다`, `~습니다`, `~살펴보겠습니다`)**를 사용합니다.
- **원저자의 호흡 유지**: 원문은 현대 3D API(D3D9/10/11, OpenGL)와 하드웨어 기초를 아는 그래픽스 프로그래머를 대상으로 GPU 내부 동작을 솔직하고 재치 있게 풀어낸 기술 연재물입니다. 딱딱한 번역투를 피하고, 원저자의 직설적인 유머와 실무적 통찰을 자연스러운 한국어로 살립니다.
- **번역투 지양**:
  - 불필요한 수동태를 능동태로 바꿉니다.
  - 영어 대명사(`you`, `we`, `it`)를 기계적으로 직역하지 않고 문맥에 맞게 생략하거나 구체화합니다.
  - 긴 관계절과 괄호 삽입구는 한국어 호흡에 맞게 자연스럽게 나눕니다.
- **외래어·영문 병기**:
  - 핵심 용어가 처음 등장할 때 `한글 용어(English term)` 형태로 영문을 병기하고, 이후에는 일관된 표기를 사용합니다.
  - GPU 아키텍처 업계에서 통용되는 약어(`GPU`, `CPU`, `DMA`, `FIFO`, `PCIe`, `VRAM`, `UMD`, `KMD`, `SIMD`, `MSAA`, `Early-Z`, `HiZ`, `ROP`, `GS`, `SO`, `HS`, `DS`, `CS`, `UAV`, `TGSM` 등)는 그대로 유지합니다.

---

## 2. 핵심 용어집 (Terminology Glossary)

| English | 권장 한국어 표기 | 비고 |
| --- | --- | --- |
| graphics pipeline | 그래픽스 파이프라인 | |
| command buffer / DMA buffer | 명령 버퍼(command buffer) / DMA 버퍼 | |
| command processor / front-end | 명령 프로세서(command processor) / 프론트엔드 | |
| user-mode driver (UMD) | 사용자 모드 드라이버(UMD) | |
| kernel-mode driver (KMD) | 커널 모드 드라이버(KMD) | |
| vertex shader (VS) | 정점 셰이더(vertex shader) | |
| pixel shader (PS) | 픽셀 셰이더(pixel shader) | |
| geometry shader (GS) | 지오메트리 셰이더(geometry shader) | |
| hull shader (HS) / domain shader (DS) | 헐 셰이더(HS) / 도메인 셰이더(DS) | |
| compute shader (CS) | 컴퓨트 셰이더(compute shader) | |
| texture sampler | 텍스처 샘플러 | |
| primitive assembly | 프리미티브 조립 | |
| clipping / culling | 클리핑 / 컬링 | |
| guard-band clipping | 가드밴드 클리핑(guard-band clipping) | |
| viewport transform | 뷰포트 변환 | |
| rasterizer / rasterization | 래스터라이저 / 래스터화 | |
| triangle setup | 삼각형 셋업(triangle setup) | |
| edge function | 에지 함수(edge function) | |
| barycentric coordinates | 무게중심 좌표(barycentric coordinates) | |
| depth buffer / Z-buffer | 깊이 버퍼 / Z-버퍼 | |
| stencil buffer | 스텐실 버퍼 | |
| Early-Z / Hierarchical Z (HiZ) | 조기 Z(Early-Z) / 계층적 Z(HiZ) | |
| Z-compression / fast Z-clear | Z-압축 / 고속 Z-클리어 | |
| quad (2x2 pixel block) | 쿼드(quad, 2×2 픽셀 블록) | |
| warp / wavefront | 워프(warp) / 웨이브프론트(wavefront) | |
| ROP / blend unit | ROP / 블렌드 유닛 | |
| render target | 렌더 타깃(render target) | |
| stream-out (SO) | 스트림 아웃(stream-out) | |
| tessellation / tessellator | 테셀레이션 / 테셀레이터 | |
| tessellation factor (TF) | 테셀레이션 계수(TF) | |
| thread group / shared memory | 스레드 그룹 / 공유 메모리(TGSM) | |
| cache line / swizzling / tiling | 캐시 라인 / 스위즐링 / 타일링 | |

---

## 3. 파일 구성 및 챕터 앵커 규칙

| 대상 AsciiDoc | 챕터 앵커 ID | 챕터 헤더 |
| --- | --- | --- |
| `00-introduction.adoc` | `[[ch-00-introduction]]` | `[preface]` + `== 들어가며` |
| `01-software-stack.adoc` | `[[ch-01-software-stack]]` | `== 소개 및 소프트웨어 스택` |
| `02-gpu-memory-and-command-processor.adoc` | `[[ch-02-gpu-memory-and-command-processor]]` | `== GPU 메모리 아키텍처와 명령 프로세서` |
| `03-vertex-processing.adoc` | `[[ch-03-vertex-processing]]` | `== 3D 파이프라인 개요와 정점 처리` |
| `04-texture-samplers.adoc` | `[[ch-04-texture-samplers]]` | `== 텍스처 샘플러` |
| `05-primitive-assembly-clip-cull-viewport.adoc` | `[[ch-05-primitive-assembly-clip-cull-viewport]]` | `== 프리미티브 조립, 클리핑/컬링, 투영 및 뷰포트 변환` |
| `06-triangle-rasterization-and-setup.adoc` | `[[ch-06-triangle-rasterization-and-setup]]` | `== 삼각형 래스터화와 셋업` |
| `07-z-stencil-processing.adoc` | `[[ch-07-z-stencil-processing]]` | `== Z/스텐실 처리: 세 가지 방식` |
| `08-pixel-processing-fork-phase.adoc` | `[[ch-08-pixel-processing-fork-phase]]` | `== 픽셀 처리: 분기 단계(Fork Phase)` |
| `09-pixel-processing-join-phase.adoc` | `[[ch-09-pixel-processing-join-phase]]` | `== 픽셀 처리: 합류 단계(Join Phase)` |
| `10-geometry-shaders.adoc` | `[[ch-10-geometry-shaders]]` | `== 지오메트리 셰이더` |
| `11-stream-out.adoc` | `[[ch-11-stream-out]]` | `== 스트림 아웃(Stream-Out)` |
| `12-tessellation.adoc` | `[[ch-12-tessellation]]` | `== 테셀레이션` |
| `13-compute-shaders.adoc` | `[[ch-13-compute-shaders]]` | `== 컴퓨트 셰이더` |

---

## 4. 한국어 AsciiDoc 작성 규칙

1. **조사 앞에서는 비제약(Unconstrained) 강조 기호 사용**: `**굵게**은`, `__기울임__을`, ```` ``코드`` ````를.
2. **인라인 수식**: `latexmath:[...]`를 사용하며, 수식 내부의 `]`는 반드시 `\]`로 이스케이프합니다.
3. **블록 수식**: `[stem]` + `++++` 블록을 사용합니다.
4. **이미지**: `images/` 아래 로컬 파일을 `image::파일명[대체 텍스트]`로 참조하며, `[[fig-...]]`, `[caption="그림 N-k. "]`, `.캡션`을 붙입니다.
5. **블록 앞뒤 빈 줄 유지** 및 `<<` / `>>` 비참조 기호 이스케이프(`pass:[<<]`).

---

## 5. 빌드 및 검증

```bash
# 전체 도서 HTML 빌드 및 문법 검증
asciidoctor --failure-level=WARN -o /tmp/graphics-pipeline-2011.html index.adoc
```

PDF는 상위 `open-publishing-workspace`의 통합 `asciidoc-typst` 파이프라인에서 생성합니다.
