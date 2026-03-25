# Editly 예제 문서 (한글)

이 문서는 `examples/` 폴더에 있는 모든 예제 파일에 대한 한글 설명입니다.

## 예제 실행 방법

```bash
git clone https://github.com/mifi/editly.git
cd editly
npm install
npm run build
cd examples
git clone https://github.com/mifi/editly-assets.git assets
./run commonFeatures.json5
```

---

## JSON5 예제 파일

### commonFeatures.json5

**설명:** Editly의 주요 기능을 모두 포함한 종합 데모 영상입니다. 세로 720x1280 해상도로 출력하며 배경 음악을 포함합니다.

**주요 기능:**
- `title-background`: 선형/방사형 그라디언트 배경에 텍스트 표시
- `rainbow-colors`: 무지개 색상 배경
- `image` + `zoomDirection`: Ken Burns 효과(확대/축소)
- `subtitle`: 하단 자막
- `title`: 상/하 위치 제목
- `video`: 동영상 클립 (cutFrom/cutTo로 구간 편집)
- `gl`: GLSL OpenGL 셰이더 배경
- `news-title`: 뉴스 스타일 하단 자막
- `video` (PiP): 작은 화면 안에 동영상 (Picture-in-Picture)
- 클립별 트랜지션: `directional-left`, `dreamyzoom`, `fadegrayscale`, `crosszoom` 등

```json5
{
  width: 720, height: 1280, fps: 30,
  outPath: "./commonFeatures.mp4",
  audioFilePath: "./assets/music.m4a",
  defaults: { transition: { name: "random" }, layer: { fontPath: "..." } },
  clips: [ ... ]
}
```

---

### kenBurns.json5

**설명:** Ken Burns 효과를 사용한 이미지 슬라이드쇼입니다. 이미지를 서서히 확대/축소하면서 fade 트랜지션으로 전환합니다.

**주요 기능:**
- `zoomDirection: "out"` — 이미지를 서서히 축소
- `zoomDirection: "in"` — 이미지를 서서히 확대
- `zoomDirection: null` — Ken Burns 효과 비활성화

```json5
{
  outPath: "./kenBurns.mp4",
  defaults: { transition: { name: "fade" } },
  clips: [
    { duration: 3, layers: [{ type: "image", path: "./assets/img2.jpg", zoomDirection: "out" }] },
    { duration: 3, layers: [{ type: "image", path: "./assets/img3.jpg", zoomDirection: "in" }] },
    { duration: 3, layers: [{ type: "image", path: "./assets/img1.jpg", zoomDirection: null }] },
  ]
}
```

---

### newsTitle.json5

**설명:** 뉴스 방송 스타일의 화면을 만드는 예제입니다. 이미지 위에 뉴스 제목과 자막이 겹쳐 표시됩니다.

**주요 기능:**
- `news-title`: 빨간 배경의 뉴스 스타일 제목 띠
- `subtitle`: 긴 자막 텍스트 (배경 반투명)
- `image`: 전체 화면 배경 이미지

```json5
{
  width: 900, height: 1600,
  outPath: "./newsTitle.mp4",
  clips: [{
    duration: 10,
    layers: [
      { type: "image", path: "./assets/photo.jpg" },
      { type: "news-title", text: "BREAKING NEWS" },
      { type: "subtitle", text: "...", backgroundColor: "rgba(0,0,0,0.5)" },
    ]
  }]
}
```

---

### subtitle.json5

**설명:** 자막과 제목 위치 지정 예제입니다.

**주요 기능:**
- `subtitle`: 하단 자막 (긴 텍스트 지원)
- `title`: 상단/하단 위치 지정
- `position: { x, y, originY }`: 커스텀 좌표로 제목 위치 지정
- `defaults.layerType`: 레이어 타입별 기본값 설정 (`fill-color` 색상 지정)

```json5
{
  defaults: {
    layerType: { "fill-color": { color: "#00aa00" } }
  },
  clips: [
    {
      layers: [
        { type: "rainbow-colors" },
        { type: "subtitle", text: "자막 텍스트..." },
        { type: "title", position: "top", text: "상단 제목" },
      ]
    },
    {
      layers: [
        { type: "fill-color" },
        { type: "title", position: { x: 0, y: 1, originY: "bottom" }, text: "하단 좌측" },
      ]
    }
  ]
}
```

---

### transitions.json5

**설명:** Editly에서 사용 가능한 모든 트랜지션 효과를 순서대로 보여주는 쇼케이스입니다.

**주요 기능:**
- `fast: true` — 빠른 미리보기 모드
- 70개 이상의 gl-transitions 효과 확인 가능
- 각 클립이 다음 클립으로 넘어갈 때 해당 트랜지션 이름이 화면에 표시됨

**포함된 주요 트랜지션:** Bounce, BowTieHorizontal, CircleCrop, CrossZoom, DreamyZoom, GlitchDisplace, GridFlip, InvertedPageCurl, Mosaic, PolkaDotsCurtain, Swirl, WaterDrop, fade, crosswarp, cube, doorway, heart, kaleidoscope, pixelize, ripple, squareswire, wipeDown 등

---

### transitionEasing.json5

**설명:** 트랜지션 이징(easing) 함수 적용 예제입니다.

**주요 기능:**
- `transition.params`: 트랜지션 파라미터 직접 지정 (`direction: [1, 0]`)
- `transition.easing: null`: 이징 비활성화 (선형)
- `fast: true`: 빠른 렌더링 모드
- `pause` 레이어: 일시정지 화면

```json5
clips: [
  { transition: { name: "directional", duration: 0.5 }, layers: [...] },
  { transition: { name: "directional", params: { direction: [1, 0] } }, layers: [...] },
  { transition: { name: "directional", easing: null }, layers: [...] },
  { layers: [{ type: "pause" }] },
]
```

---

### image.json5

**설명:** 이미지 리사이즈 모드(resizeMode) 비교 예제입니다.

**주요 기능:**
- `resizeMode: "contain"` — 여백(레터박스) 포함, 비율 유지
- `resizeMode: "cover"` — 화면을 가득 채움, 비율 유지 (일부 잘림)
- `resizeMode: "stretch"` — 화면을 가득 채움, 비율 무시 (늘어남)
- 기본값은 `contain-blur` (여백을 블러 처리)
- 가로형/세로형 이미지 모두 테스트

---

### videos.json5

**설명:** 동영상의 다양한 리사이즈 모드를 비교하는 예제입니다.

**주요 기능:**
- `resizeMode: "contain"` — 검은 여백 letterbox
- `resizeMode: "contain-blur"` — 블러 처리된 여백
- `resizeMode: "stretch"` — 비율 무시 늘리기
- `resizeMode: "cover"` — 가득 채우기 (일부 잘림)
- 가로형 영상과 세로형 영상(`.MOV`) 모두 테스트

---

### videos2.json5

**설명:** 기본적인 동영상 연결 예제입니다. `linearblur` 트랜지션을 기본으로 설정합니다.

---

### speedTest.json5

**설명:** 동영상의 재생 속도 조절 예제입니다. `clip.duration`과 `cutFrom`/`cutTo` 조합으로 배속/감속을 구현합니다.

**주요 기능:**
- 클립 `duration`보다 긴 구간을 `cutTo`로 지정하면 **빠르게 재생** (예: 1초 duration에 0~4초 구간 → 4배속)
- 클립 `duration`보다 짧은 구간을 지정하면 **느리게 재생** (예: 2초 duration에 0~1초 구간 → 0.5배속)

```json5
// 4배속: 1초 클립에 4초 영상을 맞춤
{ duration: 1, layers: [{ type: "video", cutFrom: 0, cutTo: 4 }] }
// 0.5배속: 2초 클립에 1초 영상을 맞춤
{ duration: 2, layers: [{ type: "video", cutFrom: 0, cutTo: 1 }] }
```

---

### single.json5

**설명:** 단일 클립으로 구성된 가장 단순한 예제입니다. `keepSourceAudio: true`로 원본 오디오를 유지합니다.

---

### alpha.json5

**설명:** 알파 채널(투명도)을 가진 동영상 오버레이 예제입니다. `.webm` 포맷의 투명 배경 동영상을 일반 영상 위에 합성합니다.

**주요 기능:**
- `resizeMode: "contain"` — 알파 채널 비디오를 원본 비율로 배치
- 아래 레이어가 배경, 위 레이어가 전경으로 합성됨

---

### imageOverlay.json5

**설명:** 이미지 오버레이(image-overlay) 레이어 예제입니다. 다양한 위치와 크기로 이미지를 영상 위에 겹칩니다.

**주요 기능:**
- `position: { x, y, originX }`: 커스텀 좌표 위치
- `width`: 화면 너비 대비 비율 (0~1)
- `height`: 화면 높이 대비 비율 (0~1)
- `start` / `stop`: 오버레이가 나타나고 사라지는 시간 (초)
- `zoomDirection: "in"`: Ken Burns 확대 효과

```json5
{ type: "image-overlay", path: "./assets/overlay.svg",
  width: 0.2, position: { x: 0.95, y: 0.03, originX: "right" } },
{ type: "image-overlay", path: "./assets/emoji.png", stop: 0.5, zoomDirection: "in" },
{ type: "image-overlay", path: "./assets/emoji2.svg",
  position: "top", start: 0.7, stop: 1.5, width: 0.2 },
```

---

### pip.json5

**설명:** Picture-in-Picture(화면 속 화면) 예제입니다. 하나의 화면에 두 개의 동영상을 동시에 보여줍니다.

**주요 기능:**
- `width`, `height`: 레이어의 상대적 크기 (0~1)
- `top`, `left`: 레이어의 위치
- `originX`, `originY`: 위치 기준점 (`left`/`right`, `top`/`bottom`)
- `resizeMode: "cover"`: 지정된 영역을 가득 채움

```json5
// 우측 상단에 30%x40% 크기로
{ type: "video", width: 0.3, height: 0.4, top: 0.05, left: 0.95,
  originY: "top", originX: "right", resizeMode: "cover" }
```

---

### mosaic.json5

**설명:** 여러 동영상을 한 화면에 분할 배치하는 모자이크 예제입니다. `defaults.layerType`으로 모든 비디오 레이어의 기본 크기를 설정합니다.

**주요 기능:**
- `defaults.layerType.video`: 모든 비디오 레이어에 기본 `width: 0.4, height: 0.4` 적용
- 5개의 영상을 서로 다른 위치와 리사이즈 모드로 배치
- `originX: "center"`, `originY: "center"`: 중앙 기준 배치

---

### position.json5

**설명:** `image-overlay` 레이어의 모든 위치(position) 옵션을 시연하는 예제입니다.

**주요 기능:**
- 문자열 위치: `"top"`, `"center"`, `"bottom"`, `"top-left"`, `"top-right"`, `"center-left"`, `"center-right"`, `"bottom-left"`, `"bottom-right"`
- 커스텀 객체 위치: `{ x, y, originX, originY }`

---

### visibleFromUntil.json5

**설명:** 레이어의 `start`/`stop` 속성을 사용해 클립 내에서 특정 시간 범위에만 레이어를 표시하는 예제입니다 (B-roll).

**주요 기능:**
- `start`: 레이어가 나타나기 시작하는 시간 (클립 기준, 초)
- `stop`: 레이어가 사라지는 시간 (클립 기준, 초)
- 배경 영상 위에 오버레이 영상/텍스트를 일부 구간에만 표시

```json5
{ type: "video", path: "dancer.webm", start: 0.5, stop: 1.0 },
{ type: "news-title", text: "Hei", start: 0.5, stop: 1.0 },
```

---

### slideInText.json5

**설명:** `slide-in-text` 레이어를 사용하여 텍스트가 화면으로 미끄러져 들어오는 애니메이션 효과 예제입니다.

**주요 기능:**
- `slide-in-text`: 지정된 위치에서 텍스트가 슬라이드 인
- `fontSize`: 폰트 크기 (0~1, 화면 높이 대비)
- `position`: 커스텀 좌표 지정

```json5
{ type: "slide-in-text", text: "Text that slides in",
  textColor: "#fff",
  position: { x: 0.04, y: 0.93, originY: "bottom", originX: "left" },
  fontSize: 0.05 }
```

---

### gl.json5

**설명:** GLSL 셰이더를 배경으로 사용하는 예제입니다. Shadertoy에서 가져온 `.frag` 파일을 `gl` 레이어로 렌더링합니다.

**주요 기능:**
- `type: "gl"`: GLSL 프래그먼트 셰이더 렌더링
- `fragmentPath`: `.frag` 파일 경로
- `speed`: 셰이더 애니메이션 속도 배율

```json5
{ type: "gl", fragmentPath: "./assets/shaders/rainbow-background.frag" },
{ type: "gl", fragmentPath: "./assets/shaders/wd2yDm.frag", speed: 5 },
```

---

### gradients.json5

**설명:** 선형 그라디언트와 방사형 그라디언트 레이어 예제입니다.

**주요 기능:**
- `linear-gradient`: 선형(위→아래) 그라디언트, `colors` 배열로 색상 지정
- `radial-gradient`: 방사형(원형) 그라디언트
- `colors` 미지정 시 랜덤 색상 자동 선택

```json5
{ duration: 1, layers: [{ type: "linear-gradient", colors: ["#02aab0", "#00cdac"] }] },
{ duration: 1, layers: [{ type: "radial-gradient", colors: ["#b002aa", "#ac00cd"] }] },
{ duration: 1, layers: [{ type: "linear-gradient" }] },  // 랜덤 색상
```

---

### transparentGradient.json5

**설명:** 알파 채널을 포함한 투명 그라디언트 예제입니다. RGBA 색상코드 (`#rrggbbaa`)로 투명도를 지정합니다.

```json5
{ type: "linear-gradient", colors: ["#ffffffff", "#ffffff00"] }
// 흰색 불투명 → 흰색 완전 투명
```

---

### vignette.json5

**설명:** 비네팅(vignette) 효과 예제입니다. 투명한 PNG 이미지를 `stretch` 모드로 영상 위에 오버레이합니다.

**주요 기능:**
- `resizeMode: "stretch"`: 이미지를 화면 전체에 늘려서 맞춤
- `zoomDirection: null`: Ken Burns 효과 비활성화

```json5
{ type: "image", path: "./assets/vignette.png",
  resizeMode: "stretch", zoomDirection: null }
```

---

### contain-blur.json5

**설명:** 고해상도(3000x2000) 영상에서 `contain-blur` 리사이즈 모드(기본값)를 테스트하는 예제입니다.

---

### smartFit.json5

**설명:** 비디오의 `contain`, `contain` (기본), `stretch` 리사이즈 모드를 비교하는 예제입니다. `backgroundColor: "white"`를 기본값으로 설정합니다.

---

### ph.json5

**설명:** GIF 출력 예제입니다. 240x240 소형 GIF 파일을 생성합니다.

**주요 기능:**
- `outPath: "./ph.gif"` — `.gif` 확장자로 GIF 출력
- 낮은 fps (14fps)로 파일 크기 최소화
- `news-title`, `title`, `image` 레이어 조합

---

### remote.json5

**설명:** 원격 URL(HTTP)에서 이미지를 가져와 슬라이드쇼를 만드는 예제입니다.

**주요 기능:**
- `allowRemoteRequests: true` — 원격 URL 허용 옵션 필수
- `path`에 HTTP URL 직접 지정 가능

```json5
{ allowRemoteRequests: true,
  clips: [
    { layers: [{ type: "image", path: "https://picsum.photos/400/400" }] },
  ]
}
```

---

### customOutputArgs.json5

**설명:** `customOutputArgs`를 사용하여 ffmpeg 출력 코덱/포맷 인수를 직접 지정하는 예제입니다. `.webp` 파일로 출력합니다.

```json5
{
  outPath: "./customOutputArgs.webp",
  customOutputArgs: ["-compression_level", "5", "-qscale", "60", "-vcodec", "libwebp"],
}
```

---

### timeoutTest.json5

**설명:** 긴 비디오 파일에서 `cutTo: 58`로 후반부 구간을 편집하는 테스트 예제입니다. 스트리밍 처리의 타임아웃 동작을 확인합니다.

---

## 오디오 예제

### audio1.json5

**설명:** 클립 레이어 내 `audio` 타입을 사용하는 종합 오디오 예제입니다.

**주요 기능:**
- `keepSourceAudio: true` — 비디오 원본 오디오 유지
- `type: "audio"` 레이어: 특정 클립에 오디오 파일 추가
- `cutFrom` / `cutTo`: 오디오 구간 지정
- `mixVolume`: 오디오 볼륨 비율 (`0` = 무음)

```json5
// 비디오 원본 오디오는 무음, 배경 음악 0.1 볼륨
{ type: "video", mixVolume: 0 },
{ type: "audio", path: "music.m4a", mixVolume: 0.1 }
```

---

### audio2.json5

**설명:** `audioTracks`를 사용한 전역 오디오 트랙 예제입니다. 여러 오디오 트랙을 지정된 시간부터 믹싱합니다.

**주요 기능:**
- `audioTracks`: 전체 영상에 걸쳐 재생되는 오디오 트랙 목록
- `start`: 해당 트랙이 시작되는 영상 내 시간 (초)
- `cutFrom` / `cutTo`: 오디오 파일의 구간 지정
- `mixVolume`: 상대 볼륨
- `clipsAudioVolume: 50`: 클립 오디오 볼륨을 50%로
- `audioNorm`: 오디오 정규화 활성화 (Audio Ducking 효과)

```json5
audioNorm: { enable: true, gaussSize: 3, maxGain: 100 },
clipsAudioVolume: 50,
audioTracks: [
  { path: "music.m4a", cutFrom: 18 },
  { path: "winxp.mp3", mixVolume: 10, cutFrom: 1, cutTo: 2, start: 2 },
]
```

---

### audio3.json5

**설명:** `detached-audio` 레이어를 사용하는 예제입니다. 클립 내부에서 오디오를 시작하되, 다음 클립까지 계속 재생됩니다.

**주요 기능:**
- `type: "detached-audio"`: 클립 경계를 넘어 재생되는 오디오
- `start`: 클립 시작 기준 시간 (초)
- 보이스오버가 여러 클립에 걸쳐 이어지도록 할 때 유용

```json5
{ type: "detached-audio", path: "voice.m4a", mixVolume: 50, cutFrom: 2, start: 1 }
// 클립 시작 1초 후부터 재생 시작, 다음 클립들에도 계속 재생됨
```

---

### audioLoop.json5

**설명:** `loopAudio: true`로 짧은 오디오 파일을 영상 전체에 반복 재생하는 예제입니다.

```json5
{
  audioFilePath: "./assets/winxp.mp3",
  loopAudio: true,
  clips: [{ duration: 10, layers: [...] }]
}
```

---

### audio-transition.json5

**설명:** 클립 트랜지션 시 오디오 크로스페이드 곡선을 설정하는 예제입니다.

**주요 기능:**
- `audioInCurve` / `audioOutCurve`: 오디오 페이드 곡선 타입
  - `"exp"`: 지수 곡선 (빠른 페이드)
  - `"tri"`: 삼각형 곡선 (기본값, 선형)
- `transition.duration: 0`: 트랜지션 없음 (즉시 전환)
- `transition.name: "dummy"`: 비디오 트랜지션 없이 오디오 트랜지션만 적용

```json5
{ transition: { audioInCurve: "exp", audioOutCurve: "exp" }, layers: [...] }
```

---

### audio-volume.json5

**설명:** `outputVolume`으로 최종 출력 볼륨을 조절하는 예제입니다.

```json5
{ outputVolume: "-10dB" }  // dB 단위 또는 숫자 (예: 0.5)
```

---

## TypeScript 예제 (JavaScript API)

### customCanvas.ts

**설명:** HTML5 Canvas API를 직접 사용하는 커스텀 레이어 예제입니다. 프레임마다 `onRender(progress)` 콜백이 호출됩니다.

**주요 기능:**
- `type: "canvas"` 레이어
- `func`: `CustomCanvasFunctionArgs`를 받아 `onRender`/`onClose` 콜백을 반환하는 함수
- `progress`: 0~1 사이의 클립 진행도
- 원형이 점점 커지는 애니메이션

```ts
function func({ canvas }: CustomCanvasFunctionArgs): CustomCanvasFunctionCallbacks {
  return {
    async onRender(progress) {
      const context = canvas.getContext("2d");
      const radius = 40 * (1 + progress * 0.5);
      context.arc(canvas.width / 2, canvas.height / 2, radius, 0, 2 * Math.PI);
      context.fill();
    },
    onClose() { /* 정리 작업 */ }
  };
}
```

---

### customFabric.ts

**설명:** Fabric.js API를 사용하는 커스텀 레이어 예제입니다. 진행도에 따라 텍스트가 움직이는 애니메이션입니다.

**주요 기능:**
- `type: "fabric"` 레이어
- `func`: `CustomFabricFunctionArgs`를 받아 `onRender(progress, canvas)` 반환
- `canvas.backgroundColor`: 배경색 설정
- `fabric.FabricText`: 텍스트 객체 생성 및 캔버스에 추가
- `registerFont`: 커스텀 폰트 등록 후 Fabric에서 사용

```ts
function func({ width, height, fabric }: CustomFabricFunctionArgs): CustomFabricFunctionCallbacks {
  return {
    async onRender(progress, canvas) {
      const text = new fabric.FabricText(`PROGRESS\n${Math.floor(progress * 100)}%`);
      canvas.add(text);
    }
  };
}
```

---

### fabricImagePostProcessing.ts

**설명:** 비디오 레이어의 `fabricImagePostProcessing` 콜백을 사용하여 비디오 프레임 이미지를 Fabric.js로 후처리하는 예제입니다.

**주요 기능:**
- `fabricImagePostProcessing`: 비디오 프레임이 Fabric 이미지로 변환된 후 호출되는 콜백
- `image.set({ clipPath })`: 원형 클리핑 마스크 적용
- `fabric.Circle`: 원형 테두리 오버레이

```ts
fabricImagePostProcessing: async ({ image, fabric, canvas }) => {
  image.set({ clipPath: new fabric.Circle({ radius: 100, originX: "center" }) });
  canvas.add(new fabric.Circle({ stroke: "white", strokeWidth: 22 }));
}
```

---

### renderSingleFrame.ts

**설명:** `renderSingleFrame` 함수를 사용하여 영상을 렌더링하지 않고 특정 시간의 단일 프레임을 PNG 이미지로 저장하는 예제입니다.

**주요 기능:**
- `renderSingleFrame({ time, clips, outPath })`: 단일 프레임 캡처
- `time`: 렌더링할 시간 (초)
- 기존 JSON5 파일의 `clips` 설정 재사용 가능

```ts
await renderSingleFrame({
  time: 0,
  clips: JSON.parse(await readFile("./videos.json5", "utf-8")).clips,
  outPath: "renderSingleFrame.png",
});
```

---

## 예제 파일 요약표

| 파일 | 주요 기능 | 출력 형식 |
|------|-----------|-----------|
| `commonFeatures.json5` | 종합 데모 (모든 기능) | MP4 |
| `kenBurns.json5` | Ken Burns 이미지 슬라이드쇼 | MP4 |
| `newsTitle.json5` | 뉴스 스타일 자막 | MP4 |
| `subtitle.json5` | 자막 및 위치 지정 | MP4 |
| `transitions.json5` | 모든 트랜지션 쇼케이스 | MP4 |
| `transitionEasing.json5` | 트랜지션 이징 설정 | MP4 |
| `image.json5` | 이미지 리사이즈 모드 비교 | MP4 |
| `videos.json5` | 비디오 리사이즈 모드 비교 | MP4 |
| `videos2.json5` | 기본 비디오 편집 | MP4 |
| `speedTest.json5` | 배속/감속 조절 | MP4 |
| `single.json5` | 단일 클립 | MP4 |
| `alpha.json5` | 알파 채널 비디오 합성 | MP4 |
| `imageOverlay.json5` | 이미지 오버레이 | MP4 |
| `pip.json5` | Picture-in-Picture | MP4 |
| `mosaic.json5` | 다중 영상 모자이크 | MP4 |
| `position.json5` | 위치 옵션 전체 | MP4 |
| `visibleFromUntil.json5` | 레이어 start/stop | MP4 |
| `slideInText.json5` | 슬라이드 인 텍스트 | MP4 |
| `gl.json5` | GLSL 셰이더 배경 | MP4 |
| `gradients.json5` | 그라디언트 배경 | MP4 |
| `transparentGradient.json5` | 투명 그라디언트 | MP4 |
| `vignette.json5` | 비네팅 효과 | MP4 |
| `contain-blur.json5` | contain-blur 테스트 | MP4 |
| `smartFit.json5` | 스마트 피트 비교 | MP4 |
| `ph.json5` | GIF 출력 | GIF |
| `remote.json5` | 원격 URL 이미지 | MP4 |
| `customOutputArgs.json5` | 커스텀 ffmpeg 인수 | WEBP |
| `timeoutTest.json5` | 타임아웃 테스트 | MP4 |
| `audio1.json5` | 클립 내 오디오 레이어 | MP4 |
| `audio2.json5` | audioTracks + 오디오 정규화 | MP4 |
| `audio3.json5` | detached-audio | MP4 |
| `audioLoop.json5` | 오디오 루프 | MP4 |
| `audio-transition.json5` | 오디오 크로스페이드 곡선 | MP4 |
| `audio-volume.json5` | 출력 볼륨 조절 | MP4 |
| `customCanvas.ts` | HTML5 Canvas 커스텀 레이어 | GIF |
| `customFabric.ts` | Fabric.js 커스텀 레이어 | GIF |
| `fabricImagePostProcessing.ts` | 비디오 프레임 후처리 | MP4 |
| `renderSingleFrame.ts` | 단일 프레임 PNG 추출 | PNG |
