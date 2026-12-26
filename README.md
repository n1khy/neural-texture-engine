<div align="center">

<img src="assets/banner.jpg" width="800" alt="neural-texture-engine banner">

# neural-texture-engine

> **No install?** Drop any flat photo into **[3D Materials](https://products.lunarparadox.com/pbr-synth)** to generate normal, height, roughness, and AO maps right in your browser (zero uploads).

**TypeScript library for WebGPU procedural PBR texture generation, WGSL shaders, texture compression layouts, and quality metrics.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.3-3178C6.svg)](https://www.typescriptlang.org/)
[![WebGPU](https://img.shields.io/badge/WebGPU-WGSL-000000.svg)](#)

</div>

---

## Install

```bash
npm install neural-texture-engine
```

Optional peer dependencies for the Three.js render hook and React Three Fiber hook:

```bash
npm install three react react-dom @react-three/fiber
```

## Build & Test

```bash
npm run build   # tsc && vite build
npm test        # vitest run
```

## Quick Start

```ts
import {
  NeuralTextureEngine,
  PatternType,
  WebGPUCapabilityProfiler,
} from 'neural-texture-engine';

const profile = await WebGPUCapabilityProfiler.profileCapability();

if (profile.mode === 'webgpu') {
  const engine = new NeuralTextureEngine({ maxCacheSize: 32, debug: false });
  await engine.init();

  const textures = await engine.generate(
    {
      baseColor: [0.8, 0.2, 0.1, 1.0],
      roughnessRange: [0.3, 0.9],
      metallic: 0.0,
      noiseScale: 4.0,
      octaves: 6,
      lacunarity: 2.0,
      gain: 0.5,
      warpStrength: 0.8,
      patternType: PatternType.Organic,
      seed: 42.0,
    },
    {
      resolution: 1024,
      uvScale: [1, 1],
      enableNormal: true,
      enableAO: true,
      animated: false,
    },
  );

  // textures.albedo, textures.normal, textures.roughness, textures.ao
  engine.destroy();
}
```

## Exported API

### Entry point: `neural-texture-engine`

#### Core & Pipeline
- `NeuralTextureEngine` — Orchestrates WebGPU context setup, WGSL procedural compute dispatch, LRU texture caching, and lifecycle events (`init`, `generate`, `on`, `off`, `cacheStats`, `setQualityProfile`, `upscale`, `destroy`).
- `WebGPUContext` — Manages `GPUAdapter` / `GPUDevice` initialization, storage textures, uniform/storage buffers, and teardown.
- `WebGPUCapabilityProfiler` — Runs a small compute shader probe (`profileCapability()`) and reports `{ mode: 'webgpu' | 'webgl2' | 'fallback', computeTimeMs }`.
- `ComputePipeline` — Compiles WGSL shaders, validates compilation messages, builds bind groups, and dispatches workgroups.
- `TextureCache` — Fixed-capacity LRU cache keyed by FNV-1a hash of `MaterialDescriptor` and `TextureConfig`.
- `RenderHook` — Three.js `WebGLRenderer.render` hook that resolves mesh descriptors and dispatches async texture generation on cache miss.
- `QuantizedModel` — Loads/parses `.nte` INT8 weight buffers (or generates default ESPCN kernels) and uploads packed weights to GPU buffers.
- `BicubicProceduralSynthesizer` — CPU-side procedural texture synthesizer.

#### WGSL Shaders (string exports)
- `ESPCN_UPSCALE_WGSL`
- `NORMAL_RECONSTRUCTION_WGSL`
- `ROUGHNESS_METALNESS_WGSL`
- `GAUSSIAN_BLUR_WGSL`
- `PARALLAX_OCCLUSION_WGSL`
- `DEPTH_TO_NORMAL_WGSL`
- `EDGE_DILATION_WGSL`

#### Procedural, Filtering, Color & Sampling
- `SimplexNoise3D`, `WorleyNoiseGenerator`, `FbmNoiseOctaves`
- `BicubicHermiteFilter`, `LanczosResampler`
- `ColorSpaceConverter`, `MipmapGenerator`

#### Compression, Atlas, Cache & Telemetry
- `Bc6hTexturePacker`, `Bc7TexturePacker`, `AstcBlockLayout`
- `UvIslandPacker`, `TextureAtlasManager`
- `LruTextureTileCache`, `GpuFrameTiming`

#### Image Quality Metrics
- `SsimEvaluator`, `PsnrEvaluator`, `LpipsEmulatedMetric`

#### Types
All types from `src/types.ts` are re-exported (`PatternType`, `MaterialDescriptor`, `TextureConfig`, `UpscaleConfig`, `EngineOptions`, `GeneratedTexture`, `CacheEntry`, `EngineEvents`, `QuantizedWeights`).

### Entry point: `neural-texture-engine/react`

- `useNeuralTexture(material, options?)` — React Three Fiber hook wrapping a shared `NeuralTextureEngine` instance.
- Types: `NeuralTextureResult`, `UseNeuralTextureOptions`.

## Current Limitations

- **AI upscale dispatch is not yet wired up:** `NeuralTextureEngine.upscaleTexture()` allocates/destroys an intermediate buffer without dispatching `upscale.wgsl`, and `NeuralTextureEngine.upscale()` returns the input texture unchanged. `setQualityProfile()` currently only logs the profile.
- **Three.js / R3F texture readback is a placeholder:** Both `RenderHook.gpuToThreeTextures()` and `useNeuralTexture()` currently return empty `THREE.DataTexture` placeholders rather than reading back texels from the generated `GPUTexture` handles.
- **WebGPU storage formats:** `src/shaders/procedural.wgsl` declares `r8unorm` storage textures for roughness and AO; standard WebGPU requires core storage formats (or extensions) depending on the browser/driver.
- **Default ESPCN weights:** `QuantizedModel.loadDefaultWeights()` initializes analytical sharpening/chrominance kernels rather than trained model weights.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
