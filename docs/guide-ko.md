# Editly 한글 사용 가이드

Editly는 Node.js와 ffmpeg 기반의 선언적 비선형 영상 편집(NLE) 도구입니다. JSON5 설정 파일이나 JavaScript API로 영상을 프로그래밍 방식으로 제작할 수 있습니다.

---

## 목차

1. [설치 및 요구사항](#1-설치-및-요구사항)
2. [CLI 사용법](#2-cli-사용법)
3. [JavaScript API](#3-javascript-api)
4. [Edit Spec 구조](#4-edit-spec-구조)
5. [클립(Clip) 설정](#5-클립clip-설정)
6. [레이어(Layer) 타입 상세](#6-레이어layer-타입-상세)
7. [트랜지션(Transition)](#7-트랜지션transition)
8. [오디오 설정](#8-오디오-설정)
9. [리사이즈 모드](#9-리사이즈-모드)
10. [위치(Position) 파라미터](#10-위치position-파라미터)
11. [Ken Burns 파라미터](#11-ken-burns-파라미터)
12. [커스텀 레이어 (Canvas / Fabric.js)](#12-커스텀-레이어-canvas--fabricjs)
13. [GLSL 셰이더 레이어](#13-glsl-셰이더-레이어)
14. [GIF 출력](#14-gif-출력)
15. [단일 프레임 추출](#15-단일-프레임-추출)
16. [JSON Schema 활용](#16-json-schema-활용)
17. [자주 묻는 질문 (FAQ)](#17-자주-묻는-질문-faq)

---

## 1. 설치 및 요구사항

### 요구사항

- Node.js (최신 LTS 버전 권장)
- ffmpeg 및 ffprobe (PATH에 등록되어 있어야 함)
- Linux의 경우 headless-gl 의존성 추가 설치 필요

### 설치

```bash
# CLI 전역 설치
npm install -g editly

# 또는 프로젝트에 라이브러리로 설치
npm install editly
```

> **주의:** Editly는 ESM(ES Module) 전용입니다. CommonJS(`require()`)는 지원하지 않습니다.

---

## 2. CLI 사용법

### 기본 명령어

```bash
editly --help
```

### 빠른 영상 편집 (클립/이미지/텍스트 조합)

```bash
editly \
  "title:내 영상 제목" \
  clip1.mp4 \
  clip2.mov \
  "title:슬라이드쇼" \
  photo1.jpg \
  photo2.jpg \
  "title:끝" \
  --fast \
  --audio-file-path /path/to/music.mp3
```

### JSON5 파일로 편집

```bash
editly my-spec.json5
editly my-spec.json5 --fast
editly my-spec.json5 --out output.gif
editly my-spec.json5 --keep-source-audio
```

### 주요 CLI 옵션

| 옵션 | 설명 | 기본값 |
|------|------|--------|
| `--out` | 출력 파일 경로 | `editly-out.mp4` |
| `--width` | 출력 너비 (픽셀) | `640` |
| `--height` | 출력 높이 (픽셀) | 자동 |
| `--fps` | 프레임 레이트 | 첫 영상 FPS 또는 `25` |
| `--fast`, `-f` | 빠른 미리보기 모드 | `false` |
| `--keep-source-audio` | 원본 오디오 유지 | `false` |
| `--audio-file-path` | 배경 음악 파일 | - |
| `--loop-audio` | 오디오 반복 | `false` |
| `--transition-name` | 기본 트랜지션 이름 | `random` |
| `--transition-duration` | 기본 트랜지션 길이 (초) | `0.5` |
| `--clip-duration` | 기본 클립 길이 (초) | `4` |
| `--font-path` | 기본 폰트 경로 (.ttf) | 시스템 폰트 |
| `--allow-remote-requests` | URL 파일 경로 허용 | `false` |
| `--output-volume` | 출력 볼륨 조정 | `1` |

---

## 3. JavaScript API

```js
import editly from "editly";

await editly({
  outPath: "./output.mp4",
  clips: [
    {
      duration: 3,
      layers: [
        { type: "title-background", text: "안녕하세요!" }
      ]
    }
  ]
});
```

### 단일 프레임 추출

```js
import { renderSingleFrame } from "editly";

await renderSingleFrame({
  time: 0,            // 추출할 시간 (초)
  outPath: "frame.png",
  clips: [ /* ... */ ]
});
```

---

## 4. Edit Spec 구조

Edit Spec은 영상 편집 전체를 기술하는 JSON/JSON5 객체입니다.

```json5
{
  // 필수
  outPath: "./output.mp4",
  clips: [ /* 클립 배열 */ ],

  // 출력 설정
  width: 1280,
  height: 720,
  fps: 30,
  customOutputArgs: [],      // ffmpeg 출력 인수 직접 지정

  // 전역 옵션
  allowRemoteRequests: false, // URL 경로 허용
  fast: false,                // 빠른 미리보기 모드

  // 기본값
  defaults: {
    duration: 4,             // 기본 클립 길이 (초)
    transition: {
      duration: 0.5,
      name: "random",
      audioOutCurve: "tri",
      audioInCurve: "tri",
    },
    layer: {
      fontPath: "./fonts/MyFont.ttf",
    },
    layerType: {
      "fill-color": { color: "#0000ff" },
      video: { resizeMode: "cover" },
    },
  },

  // 오디오
  audioFilePath: "./music.mp3",    // 전체 배경 음악
  loopAudio: false,                // 배경 음악 반복
  keepSourceAudio: false,          // 클립 원본 오디오 유지
  clipsAudioVolume: 1,             // 클립 오디오 상대 볼륨
  outputVolume: 1,                 // 최종 출력 볼륨 (또는 "-10dB")
  audioTracks: [],                 // 독립 오디오 트랙
  audioNorm: {
    enable: false,
    gaussSize: 5,
    maxGain: 30,
  },

  // 디버깅
  verbose: false,
  enableFfmpegLog: false,
}
```

### 최상위 파라미터 요약

| 파라미터 | 설명 | 기본값 |
|---------|------|--------|
| `outPath` | 출력 파일 경로 | (필수) |
| `clips` | 클립 배열 | (필수) |
| `width` | 출력 너비 | `640` |
| `height` | 출력 높이 | 자동 |
| `fps` | 프레임 레이트 | 첫 영상 FPS 또는 `25` |
| `customOutputArgs` | ffmpeg 출력 인수 | 자동(h264) |
| `allowRemoteRequests` | URL 허용 | `false` |
| `fast` | 빠른 미리보기 | `false` |
| `defaults.duration` | 기본 클립 길이 (초) | `4` |
| `defaults.transition` | 기본 트랜지션 설정 | 랜덤 |
| `defaults.layer` | 기본 레이어 옵션 | - |
| `defaults.layerType` | 레이어 타입별 기본값 | - |
| `audioFilePath` | 배경 음악 경로 | - |
| `loopAudio` | 오디오 반복 | `false` |
| `keepSourceAudio` | 원본 오디오 유지 | `false` |
| `clipsAudioVolume` | 클립 오디오 볼륨 | `1` |
| `outputVolume` | 최종 출력 볼륨 | `1` |
| `audioTracks` | 독립 오디오 트랙 배열 | `[]` |
| `audioNorm.enable` | 오디오 정규화 | `false` |
| `audioNorm.gaussSize` | 정규화 가우시안 크기 | `5` |
| `audioNorm.maxGain` | 정규화 최대 게인 | `30` |

---

## 5. 클립(Clip) 설정

클립은 영상의 한 구간이며, 여러 레이어를 겹쳐서 구성합니다.

```json5
{
  duration: 3,                      // 클립 재생 시간 (초)
  transition: { name: "fade" },     // 다음 클립으로의 트랜지션
  layers: [
    { type: "image", path: "./bg.jpg" },
    { type: "title", text: "제목" },
  ]
}
```

### 클립 파라미터

| 파라미터 | 설명 | 기본값 |
|---------|------|--------|
| `duration` | 클립 재생 시간 (초) | 첫 번째 비디오 길이 또는 `defaults.duration` |
| `transition` | 이 클립 끝의 트랜지션. `null`로 비활성화 | `defaults.transition` |
| `layers` | 레이어 배열 (최소 1개) | (필수) |

> **팁:** `layers`에 배열 대신 단일 객체를 넣어도 됩니다.

### 영상 속도 조절

`clip.duration`과 비디오 레이어의 `cutFrom`/`cutTo`를 조합하여 배속/감속을 구현합니다.

```json5
// 4배속: 1초 클립에 4초 분량의 영상 맞춤
{ duration: 1, layers: [{ type: "video", path: "video.mp4", cutFrom: 0, cutTo: 4 }] }

// 0.5배속: 2초 클립에 1초 분량의 영상 맞춤
{ duration: 2, layers: [{ type: "video", path: "video.mp4", cutFrom: 0, cutTo: 1 }] }
```

---

## 6. 레이어(Layer) 타입 상세

모든 레이어는 `type` 필드로 구분하며, 레이어 목록의 마지막 항목이 최상단에 표시됩니다.

### 공통 파라미터 (모든 레이어)

| 파라미터 | 설명 |
|---------|------|
| `type` | 레이어 타입 (필수) |
| `start` | 클립 내 레이어 시작 시간 (초) |
| `stop` | 클립 내 레이어 종료 시간 (초) |

---

### `video` — 동영상 레이어

```json5
{
  type: "video",
  path: "./clip.mp4",
  resizeMode: "contain-blur",  // contain | contain-blur | cover | stretch
  cutFrom: 0,                  // 시작 구간 (초)
  cutTo: 5,                    // 종료 구간 (초)
  width: 1,                    // 화면 너비 대비 (0~1)
  height: 1,                   // 화면 높이 대비 (0~1)
  left: 0,                     // X 위치 (0~1)
  top: 0,                      // Y 위치 (0~1)
  originX: "left",             // X 기준점: left | center | right
  originY: "top",              // Y 기준점: top | center | bottom
  mixVolume: 1,                // 오디오 볼륨 (0 = 무음)
}
```

**Picture-in-Picture 예시:**
```json5
{
  type: "video", path: "./pip.mp4",
  width: 0.3, height: 0.4,
  top: 0.05, left: 0.95,
  originX: "right", originY: "top",
  resizeMode: "cover",
}
```

---

### `audio` — 오디오 레이어

클립에 오디오를 추가합니다. 클립 내의 다른 오디오 트랙과 믹싱됩니다.

```json5
{
  type: "audio",
  path: "./bgm.mp3",
  cutFrom: 10,   // 오디오 시작 구간 (초)
  cutTo: 20,     // 오디오 종료 구간 (초)
  mixVolume: 0.5,
}
```

---

### `detached-audio` — 분리된 오디오 레이어

클립 경계를 넘어 계속 재생되는 오디오입니다. 보이스오버가 여러 클립에 걸쳐 이어질 때 유용합니다.

```json5
{
  type: "detached-audio",
  path: "./voiceover.m4a",
  start: 1,       // 클립 시작 기준 1초 후 재생
  mixVolume: 0.8,
}
```

---

### `image` — 전체 화면 이미지 레이어

```json5
{
  type: "image",
  path: "./photo.jpg",
  resizeMode: "contain-blur",
  zoomDirection: "in",   // Ken Burns: in | out | left | right | null
  zoomAmount: 0.1,
}
```

---

### `image-overlay` — 이미지 오버레이 레이어

```json5
{
  type: "image-overlay",
  path: "./logo.png",
  position: "top-right",          // 위치 키워드
  width: 0.2,                     // 화면 너비의 20%
  start: 0.5,                     // 클립 0.5초에 등장
  stop: 2.0,                      // 클립 2.0초에 사라짐
}

// 커스텀 좌표 사용
{
  type: "image-overlay",
  path: "./logo.svg",
  position: { x: 0.95, y: 0.03, originX: "right", originY: "top" },
  width: 0.15,
}
```

> **팁:** 애니메이션 GIF는 `image-overlay` 대신 `video` 레이어를 사용하세요.

---

### `title` — 제목 텍스트 레이어

```json5
{
  type: "title",
  text: "제목 텍스트",
  textColor: "#ffffff",
  fontPath: "./fonts/NanumGothic.ttf",
  position: "center",   // top | center | bottom 등
}
```

---

### `subtitle` — 자막 레이어

화면 하단에 긴 텍스트 자막을 표시합니다.

```json5
{
  type: "subtitle",
  text: "여기에 자막 내용을 길게 쓸 수 있습니다. 자동으로 줄바꿈됩니다.",
  textColor: "#ffffff",
  backgroundColor: "rgba(0, 0, 0, 0.5)",
  fontPath: "./fonts/NanumGothic.ttf",
}
```

---

### `title-background` — 배경 포함 제목 레이어

배경(그라디언트 또는 단색)과 제목을 한 번에 설정합니다.

```json5
{
  type: "title-background",
  text: "멋진 제목\n두 번째 줄",
  textColor: "#ffffff",
  background: { type: "linear-gradient", colors: ["#02aab0", "#00cdac"] },
  fontPath: "./fonts/MyFont.ttf",
}

// 랜덤 배경 (background 생략)
{ type: "title-background", text: "랜덤 배경" }

// 단색 배경
{ type: "title-background", text: "파란 배경", background: { type: "fill-color", color: "#0044ff" } }
```

---

### `news-title` — 뉴스 제목 레이어

방송 뉴스 스타일의 하단 자막 띠를 만듭니다.

```json5
{
  type: "news-title",
  text: "속보: 중요한 사건 발생",
  backgroundColor: "#d02a42",  // 기본: 빨간색
  textColor: "#ffffff",
}
```

---

### `slide-in-text` — 슬라이드 인 텍스트 레이어

텍스트가 화면 밖에서 미끄러져 들어오는 애니메이션입니다.

```json5
{
  type: "slide-in-text",
  text: "슬라이드 인 텍스트",
  textColor: "#ffffff",
  fontSize: 0.05,      // 화면 높이의 5%
  charSpacing: 10,
  position: { x: 0.04, y: 0.93, originY: "bottom", originX: "left" },
  fontPath: "./fonts/MyFont.ttf",
}
```

---

### `fill-color` / `pause` — 단색 배경 레이어

```json5
{ type: "fill-color", color: "#ff6600" }
{ type: "fill-color" }          // 랜덤 색상
{ type: "pause" }               // fill-color와 동일
```

---

### `radial-gradient` — 방사형 그라디언트 레이어

```json5
{ type: "radial-gradient", colors: ["#ff6600", "#3300ff"] }
{ type: "radial-gradient" }    // 랜덤 색상
```

---

### `linear-gradient` — 선형 그라디언트 레이어

```json5
{ type: "linear-gradient", colors: ["#02aab0", "#00cdac"] }
{ type: "linear-gradient" }   // 랜덤 색상

// 알파 채널 지원 (#rrggbbaa)
{ type: "linear-gradient", colors: ["#ffffffff", "#ffffff00"] }
```

---

### `rainbow-colors` — 무지개 색상 레이어

```json5
{ type: "rainbow-colors" }
```

---

### `canvas` — HTML5 Canvas 커스텀 레이어

JavaScript API에서만 사용 가능합니다.

```js
import editly from "editly";

function myLayer({ canvas }) {
  return {
    async onRender(progress) {
      const ctx = canvas.getContext("2d");
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.fillStyle = `hsl(${progress * 360}, 100%, 50%)`;
      ctx.fillRect(0, 0, canvas.width, canvas.height);
    },
    onClose() {}
  };
}

await editly({
  outPath: "./out.mp4",
  clips: [{ duration: 2, layers: [{ type: "canvas", func: myLayer }] }]
});
```

---

### `fabric` — Fabric.js 커스텀 레이어

JavaScript API에서만 사용 가능합니다.

```js
function myLayer({ width, height, fabric }) {
  return {
    async onRender(progress, canvas) {
      canvas.backgroundColor = "orange";
      canvas.add(new fabric.FabricText(`진행: ${Math.floor(progress * 100)}%`, {
        left: width / 2, top: height / 2,
        originX: "center", originY: "center",
        fontSize: 30, fill: "white"
      }));
    }
  };
}
```

---

### `gl` — GLSL 셰이더 레이어

Shadertoy 등의 GLSL 셰이더 파일을 배경으로 렌더링합니다.

```json5
{
  type: "gl",
  fragmentPath: "./shaders/my-shader.frag",
  vertexPath: "./shaders/my-shader.vert",  // 선택사항
  speed: 1,                                // 셰이더 속도 배율
}
```

---

## 7. 트랜지션(Transition)

### 트랜지션 설정

```json5
{
  duration: 0.5,              // 트랜지션 길이 (초)
  name: "fade",               // 트랜지션 이름
  audioOutCurve: "tri",       // 오디오 페이드 아웃 곡선
  audioInCurve: "tri",        // 오디오 페이드 인 곡선
  easing: "easeOutExpo",      // 이징 함수 (null = 선형)
  params: { direction: [1, 0] }  // 트랜지션별 파라미터
}
```

트랜지션을 비활성화하려면 `null`로 설정합니다:
```json5
{ ..., transition: null }
```

### 내장 트랜지션 이름

| 이름 | 설명 |
|------|------|
| `random` | 매번 랜덤 선택 (기본값) |
| `dummy` | 비디오 트랜지션 없음 (오디오만) |
| `directional-left` | 왼쪽 방향 밀기 |
| `directional-right` | 오른쪽 방향 밀기 |
| `directional-up` | 위 방향 밀기 |
| `directional-down` | 아래 방향 밀기 |
| `fade` | 페이드 |
| `crosswarp` | 크로스 워프 |
| `dreamyzoom` | 몽환적 줌 |
| `crosszoom` | 크로스 줌 |
| `cube` | 큐브 회전 |
| `pixelize` | 픽셀화 |
| 그 외 | [gl-transitions](https://gl-transitions.com/gallery) 전체 목록 참조 |

### 오디오 크로스페이드 곡선 타입

`tri`(선형, 기본), `exp`(지수), `log`(로그), `qsin`, `hsin`, `esin` 등 ffmpeg AfadeCurves 타입 지원.

---

## 8. 오디오 설정

### 배경 음악 (간단)

```json5
{
  audioFilePath: "./music.mp3",
  loopAudio: true,
  clips: [ ... ]
}
```

### 독립 오디오 트랙 (`audioTracks`)

전체 영상 타임라인에서 특정 시간에 시작하는 오디오 트랙입니다.

```json5
{
  audioTracks: [
    {
      path: "./bgm.mp3",
      cutFrom: 30,        // 파일의 30초부터
      mixVolume: 1,       // 기준 볼륨
    },
    {
      path: "./sfx.wav",
      start: 5,           // 영상 5초에 시작
      cutFrom: 0,
      cutTo: 3,
      mixVolume: 0.5,
    }
  ],
  clipsAudioVolume: 0.3,  // 클립 오디오를 30% 볼륨으로
}
```

### 클립 내 오디오 레이어 (`audio`)

특정 클립에만 적용되는 오디오입니다.

```json5
{
  layers: [
    { type: "video", path: "clip.mp4", mixVolume: 0 },
    { type: "audio", path: "bgm.mp3", cutFrom: 10, mixVolume: 0.8 }
  ]
}
```

### 분리된 오디오 레이어 (`detached-audio`)

클립 경계를 무시하고 계속 재생되는 오디오입니다.

```json5
{
  clips: [
    {
      duration: 3,
      layers: [
        { type: "title-background", text: "클립 1" },
        { type: "detached-audio", path: "voice.m4a", start: 1 }
        // voice.m4a가 1초 후 시작되어 다음 클립까지 이어짐
      ]
    },
    { duration: 3, layers: [{ type: "title-background", text: "클립 2 (음성 계속)" }] },
  ]
}
```

### 오디오 정규화 (Audio Ducking)

보이스오버가 말할 때 배경 음악 볼륨을 자동으로 낮추는 효과입니다.

```json5
{
  audioNorm: {
    enable: true,
    gaussSize: 3,    // 작을수록 빠르게 반응
    maxGain: 100,    // 최대 게인 (기본: 30)
  }
}
```

### 출력 볼륨 조정

```json5
{ outputVolume: 0.5 }      // 50% 볼륨
{ outputVolume: "-10dB" }  // -10dB
{ outputVolume: "2dB" }    // +2dB
```

---

## 9. 리사이즈 모드

`resizeMode` 파라미터로 이미지/동영상을 화면에 맞추는 방식을 지정합니다.

| 모드 | 설명 | 특징 |
|------|------|------|
| `contain-blur` | 비율 유지, 여백을 블러 처리 | **기본값**, 자연스러운 결과 |
| `contain` | 비율 유지, 여백은 검은색(letterbox) | 원본 비율 완전 유지 |
| `cover` | 화면 전체를 채우도록 잘라냄 | 일부 잘릴 수 있음 |
| `stretch` | 화면에 맞게 늘림 | 비율 변형됨 |

```json5
// 동영상에 적용
{ type: "video", path: "clip.mp4", resizeMode: "cover" }

// 이미지에 적용
{ type: "image", path: "photo.jpg", resizeMode: "contain" }

// 기본값으로 설정
{ defaults: { layerType: { video: { resizeMode: "cover" } } } }
```

---

## 10. 위치(Position) 파라미터

`title`, `image-overlay`, `news-title`, `slide-in-text` 레이어에서 지원합니다.

### 키워드 위치

```json5
position: "top"           // 상단 중앙
position: "center"        // 중앙
position: "bottom"        // 하단 중앙
position: "top-left"      // 좌측 상단
position: "top-right"     // 우측 상단
position: "center-left"   // 좌측 중앙
position: "center-right"  // 우측 중앙
position: "bottom-left"   // 좌측 하단
position: "bottom-right"  // 우측 하단
```

### 커스텀 좌표

`{x: 0, y: 0}`이 좌측 상단, `{x: 1, y: 1}`이 우측 하단입니다.

```json5
position: { x: 0.95, y: 0.05, originX: "right", originY: "top" }
// → 우측 상단에서 5% 안쪽에 배치, 기준점은 오른쪽 위

position: { x: 0.5, y: 0.5, originX: "center", originY: "center" }
// → 화면 정중앙 배치
```

| 파라미터 | 설명 | 기본값 |
|---------|------|--------|
| `x` | 화면 너비 대비 위치 (0~1) | - |
| `y` | 화면 높이 대비 위치 (0~1) | - |
| `originX` | X 기준점: `left`, `center`, `right` | `left` |
| `originY` | Y 기준점: `top`, `center`, `bottom` | `top` |

---

## 11. Ken Burns 파라미터

`image`와 `image-overlay` 레이어에서 지원하는 카메라 패닝/줌 효과입니다.

```json5
{
  type: "image",
  path: "./photo.jpg",
  zoomDirection: "in",   // in | out | left | right | null
  zoomAmount: 0.1,       // 줌 강도 (기본: 0.1)
}
```

| `zoomDirection` | 효과 |
|-----------------|------|
| `"in"` | 서서히 확대 |
| `"out"` | 서서히 축소 |
| `"left"` | 왼쪽으로 패닝 |
| `"right"` | 오른쪽으로 패닝 |
| `null` | Ken Burns 비활성화 |

---

## 12. 커스텀 레이어 (Canvas / Fabric.js)

JavaScript API에서 HTML5 Canvas 또는 Fabric.js를 사용하여 완전히 커스텀한 레이어를 만들 수 있습니다.

### Canvas 레이어

```ts
import type { CustomCanvasFunctionArgs, CustomCanvasFunctionCallbacks } from "editly";

function myLayer({ canvas, width, height }: CustomCanvasFunctionArgs): CustomCanvasFunctionCallbacks {
  return {
    async onRender(progress: number) {
      const ctx = canvas.getContext("2d");
      // progress: 0 (시작) ~ 1 (끝)
      ctx.clearRect(0, 0, width, height);
      ctx.fillStyle = `rgba(255, 0, 0, ${progress})`;
      ctx.fillRect(0, 0, width, height);
    },
    onClose() {
      // 정리 작업 (필요 시)
    }
  };
}

await editly({
  outPath: "./out.gif",
  clips: [{ duration: 2, layers: [{ type: "canvas", func: myLayer }] }]
});
```

### Fabric.js 레이어

```ts
import { registerFont } from "canvas";
import type { CustomFabricFunctionArgs, CustomFabricFunctionCallbacks } from "editly";

registerFont("./fonts/MyFont.ttf", { family: "MyFont" });

function myLayer({ width, height, fabric }: CustomFabricFunctionArgs): CustomFabricFunctionCallbacks {
  return {
    async onRender(progress: number, canvas) {
      canvas.backgroundColor = "navy";
      canvas.add(new fabric.FabricText(`진행도: ${Math.floor(progress * 100)}%`, {
        left: width / 2,
        top: height / 2,
        originX: "center",
        originY: "center",
        fontSize: 40,
        fontFamily: "MyFont",
        fill: "white",
      }));
    }
  };
}
```

### 비디오 프레임 후처리 (`fabricImagePostProcessing`)

```ts
{
  type: "video",
  path: "./clip.mp4",
  fabricImagePostProcessing: async ({ image, fabric, canvas }) => {
    // 원형 클리핑 마스크 적용
    image.set({
      clipPath: new fabric.Circle({
        radius: Math.min(image.width, image.height) * 0.4,
        originX: "center",
        originY: "center",
      })
    });
  }
}
```

---

## 13. GLSL 셰이더 레이어

[Shadertoy](https://www.shadertoy.com/) 등에서 가져온 GLSL 프래그먼트 셰이더를 배경으로 사용할 수 있습니다.

```json5
{
  type: "gl",
  fragmentPath: "./shaders/my-effect.frag",
  speed: 2,   // 애니메이션 속도 2배
}
```

Shadertoy 셰이더를 사용할 때는 `iTime`, `iResolution` 등의 uniform 변수가 자동으로 제공됩니다.

```glsl
// example.frag
void main() {
  vec2 uv = gl_FragCoord.xy / iResolution.xy;
  gl_FragColor = vec4(uv.x, uv.y, sin(iTime), 1.0);
}
```

---

## 14. GIF 출력

`outPath`의 확장자를 `.gif`로 지정하면 GIF 파일로 출력됩니다.

```json5
{
  outPath: "./output.gif",
  width: 480,
  height: 480,
  fps: 15,         // GIF는 낮은 fps 권장
  clips: [ ... ]
}
```

---

## 15. 단일 프레임 추출

```ts
import { renderSingleFrame } from "editly";

// 영상의 0초 시점을 PNG로 추출
await renderSingleFrame({
  time: 0,
  outPath: "./thumbnail.png",
  clips: [
    { layers: [{ type: "image", path: "./photo.jpg" }] }
  ]
});
```

---

## 16. JSON Schema 활용

프로젝트 루트의 `editly.schema.json` 파일을 사용하면 VSCode 등의 에디터에서 자동완성과 유효성 검사를 사용할 수 있습니다.

### VSCode에서 JSON5 파일에 스키마 연결

VSCode 설정(`settings.json`)에 추가:

```json
{
  "json.schemas": [
    {
      "fileMatch": ["*.editly.json5", "*.editly.json"],
      "url": "./editly.schema.json"
    }
  ]
}
```

또는 JSON 파일에서 직접 참조:

```json
{
  "$schema": "./editly.schema.json",
  "outPath": "./output.mp4",
  "clips": []
}
```

---

## 17. 자주 묻는 질문 (FAQ)

**Q: `Error: The specified module could not be found.` 에러가 발생합니다.**

```bash
npm un -g editly && npm i -g --build-from-source editly
```

**Q: gl이 null을 반환한다는 에러가 발생합니다.**

Linux에서 headless-gl 시스템 의존성이 누락된 경우입니다. [headless-gl 문서](https://github.com/stackgl/headless-gl#system-dependencies)를 참고하세요.

**Q: 한글 폰트가 표시되지 않습니다.**

`fontPath`에 한글을 지원하는 `.ttf` 파일 경로를 지정하세요:
```json5
{ defaults: { layer: { fontPath: "./fonts/NanumGothic.ttf" } } }
```

**Q: 영상 속도를 조절하고 싶습니다.**

`clip.duration`과 `cutFrom`/`cutTo`를 조합하세요:
```json5
// 2배속: 2초 분량을 1초 클립에
{ duration: 1, layers: [{ type: "video", cutFrom: 0, cutTo: 2 }] }
```

**Q: 특정 시간에만 레이어를 표시하고 싶습니다.**

레이어의 `start`/`stop` 속성을 사용하세요:
```json5
{ type: "image-overlay", path: "logo.png", start: 1.0, stop: 3.0 }
```

**Q: 여러 오디오 트랙을 믹싱하고 싶습니다.**

`audioTracks`를 사용하고 `mixVolume`으로 각 트랙의 볼륨을 조정하세요. Audio Ducking은 `audioNorm`을 활성화하세요.

**Q: 원격 URL의 이미지를 사용하고 싶습니다.**

`allowRemoteRequests: true`를 설정하세요:
```json5
{ allowRemoteRequests: true, clips: [{ layers: [{ type: "image", path: "https://..." }] }] }
```

**Q: 빠르게 미리보기하고 싶습니다.**

`fast: true`를 설정하거나 CLI에서 `--fast` 옵션을 사용하세요. 저해상도/저 fps로 빠르게 렌더링됩니다.

**Q: WebP, MKV 등 다른 포맷으로 출력하고 싶습니다.**

`customOutputArgs`로 ffmpeg 출력 인수를 직접 지정하세요:
```json5
{
  outPath: "./output.webp",
  customOutputArgs: ["-compression_level", "5", "-qscale", "60", "-vcodec", "libwebp"]
}
```

---

## 관련 링크

- [GitHub 저장소](https://github.com/mifi/editly)
- [예제 파일 모음](https://github.com/mifi/editly/tree/master/examples)
- [gl-transitions 트랜지션 갤러리](https://gl-transitions.com/gallery)
- [ffmpeg AfadeCurves](https://trac.ffmpeg.org/wiki/AfadeCurves)
- [ffmpeg dynaudnorm](https://ffmpeg.org/ffmpeg-filters.html#dynaudnorm)
- [Shadertoy](https://www.shadertoy.com/)
