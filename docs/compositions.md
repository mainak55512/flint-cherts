## Flint Cherts

### Data Structures, Memory & Core Utilities

#### [Arena](https://mainak55512.github.io/flint-cherts/packages/arena/) (lang: C)

An arena allocator written purely in C.

**Install with flint:**

```bash
flint add https://github.com/mainak55512/arena@v0.1.1
```

Or,

```bash
flint add cherts:arena
```

#### [CString](https://mainak55512.github.io/flint-cherts/packages/CString/) (lang: C)

A String library with basic string manipulation capabilities.
Uses arena allocator as dependency.

**Install with flint:**

```bash
flint add https://github.com/mainak55512/CString@v0.1.1
```

Or,

```bash
flint add cherts:CString
```

#### [Container](https://mainak55512.github.io/flint-cherts/packages/container/) (lang: C)

A vector library written in pure C.

**Install with flint:**

```bash
flint add https://github.com/mainak55512/container@v0.2.2
```

Or,

```bash
flint add cherts:container
```

#### [Cmap](https://mainak55512.github.io/flint-cherts/packages/Cmap/) (lang: C)

A hashmap library written in pure C.
Depends on arena allocator.

**Install with flint:**

```bash
flint add https://github.com/mainak55512/Cmap@v0.2.0
```

Or,

```bash
flint add cherts:Cmap
```

#### [arstd](https://mainak55512.github.io/flint-cherts/packages/arstd/) (lang: C)

Type-safe generic data structures in C utilizing region-based arena allocators for deterministic lifetimes and zero heap fragmentation.

**Install with flint:**

```bash
flint add https://github.com/mainak55512/arstd@v0.2.1
```

Or,

```bash
flint add cherts:arstd
```


#### [stb](https://mainak55512.github.io/flint-cherts/packages/stb/) (lang: C)

Single-file public domain (or MIT licensed) libraries for C/C++
Included libraries: stb_image.h, stb_image_write.h, stb_image_resize2.h, stb_truetype.h, stb_rect_pack.h, stb_perlin.h, stb_voxel_render.h, stb_dxt.h, stb_easy_font.h, stb_tilemap_editor.h, stb_herringbone_wang_tile.h, stb_vorbis.c, stb_hexwave.h, stb_ds.h, stb_sprintf.h, stb_textedit.h, stb_c_lexer.h, stb_divide.h, stb_include.h, stb_leakcheck.h, stb_connected_components.h

**Install with flint:**

```bash
flint add cherts:stb
```

#### [cute_headers](https://mainak55512.github.io/flint-cherts/packages/cute_headers/) (lang: C)

Collection of cross-platform, single-file C/C++ libraries for game development and utilities (collision, sound, PNG loading, Aseprite/Tiled parsing, filesystems, and more).

**Install with flint:**

```bash
flint add cherts:cute_headers
```

---

### Graphics, Windowing & Game Development

#### [Raylib](https://mainak55512.github.io/flint-cherts/packages/raylib/) (lang: C)

A graphics simulation library.

NOTE: the `flags` may change on the basis of environment. Below composition is for
x11 systems.

**Install with flint:**

```bash
flint add cherts:raylib
```

#### [sokol](https://mainak55512.github.io/flint-cherts/packages/sokol/) (lang: C)

Minimal cross-platform standalone C headers for graphics, audio, application/windowing, time, and async file loading.

**Install with flint:**

```bash
flint add cherts:sokol
```

#### [RGFW](https://mainak55512.github.io/flint-cherts/packages/RGFW/) (lang: C)

Lightweight, single-header cross-platform windowing library for C/C++.

**Install with flint:**

```bash
flint add cherts:RGFW
```

#### [box2d](https://mainak55512.github.io/flint-cherts/packages/box2d/) (lang: C)

A 2D rigid body physics engine for games.

**Install with flint:**

```bash
flint add cherts:box2d
```

#### [entt](https://mainak55512.github.io/flint-cherts/packages/entt/) (lang: C++)

Header-only, fast and reliable Entity Component System (ECS) and game development utilities for modern C++.

**Install with flint:**

```bash
flint add cherts:entt
```

#### [tinygltf](https://mainak55512.github.io/flint-cherts/packages/tinygltf/) (lang: C++)

Header-only C++11 glTF 2.0 model loader and saver library.

**Install with flint:**

```bash
flint add cherts:tinygltf
```

#### [lodepng](https://mainak55512.github.io/flint-cherts/packages/lodepng/) (lang: C++)

PNG encoder and decoder

**Install with flint:**

```bash
flint add cherts:lodepng
```

---

### Audio

#### [miniaudio](https://mainak55512.github.io/flint-cherts/packages/miniaudio/) (lang: C)

Single-file audio playback and capture library written in C.

**Install with flint:**

```bash
flint add cherts:miniaudio
```

#### [raudio](https://mainak55512.github.io/flint-cherts/packages/raudio/) (lang: C)

A simple and easy-to-use audio library built on top of miniaudio (originally part of raylib).

**Install with flint:**

```bash
flint add cherts:raudio
```

---

### Math

#### [boost/math](https://mainak55512.github.io/flint-cherts/packages/math/) (lang: C++)

Boost.org math module

**Install with flint:**

```bash
flint add cherts:math
```

#### [glm](https://mainak55512.github.io/flint-cherts/packages/glm/) (lang: C++)

OpenGL Mathematics (GLM) — header-only C++ mathematics library for graphics software based on the GLSL specifications.

**Install with flint:**

```bash
flint add cherts:glm
```

#### [cglm](https://mainak55512.github.io/flint-cherts/packages/cglm/) (lang: C)

Highly optimized 2D/3D graphics math library for C (C counterpart to GLM).

**Install with flint:**

```bash
flint add cherts:cglm
```

---

### JSON & General Serialization

#### [yyjson](https://mainak55512.github.io/flint-cherts/packages/yyjson/) (lang: C)

A json library written in pure C.

**Install with flint:**

```bash
flint add cherts:yyjson
```

#### [cJSON](https://mainak55512.github.io/flint-cherts/packages/cJSON/) (lang: C)

Ultralightweight JSON parser in ANSI C

**Install with flint:**

```bash
flint add cherts:cJSON
```

#### [parson](https://mainak55512.github.io/flint-cherts/packages/parson/) (lang: C)

Lightweight JSON library written in C.

**Install with flint:**

```bash
flint add cherts:parson
```

#### [jsmn](https://mainak55512.github.io/flint-cherts/packages/jsmn/) (lang: C)

JSON parser/tokenizer

**Install with flint:**

```bash
flint add cherts:jsmn
```

#### [nlohmann/json](https://mainak55512.github.io/flint-cherts/packages/json/) (lang: C++)

JSON for Modern C++

**Install with flint:**

```bash
flint add cherts:json
```

#### [rapidjson](https://mainak55512.github.io/flint-cherts/packages/rapidjson/) (lang: C++)

A fast JSON parser/generator for C++ with both SAX/DOM style API

**Install with flint:**

```bash
flint add cherts:rapidjson
```

#### [glaze](https://mainak55512.github.io/flint-cherts/packages/glaze/) (lang: C++)

Extremely fast, in memory, serialization, reflection, and RPC library for C++. JSON, BEVE, BSON, CBOR, CSV, JSONB, MessagePack, TOML, YAML, EETF

**Install with flint:**

```bash
flint add cherts:glaze
```

---

### Configuration, Markup & Tabular Formats

#### [libyaml](https://mainak55512.github.io/flint-cherts/packages/libyaml/) (lang: C)

YAML library written in C

**Install with flint:**

```bash
flint add cherts:libyaml
```

#### [libcyaml](https://mainak55512.github.io/flint-cherts/packages/libcyaml/) (lang: C)

Schema based YAML library written in C

**Note:**
`libcyaml` library depends on `libyaml` library. If `libyaml` is already installed in your OS, add `-lyaml` in `lib_links`, else add it as a flint dependency with following:

```bash
flint add cherts:libyaml
```

**Install with flint:**

```bash
flint add cherts:libcyaml
```

#### [tomlc99](https://mainak55512.github.io/flint-cherts/packages/tomlc99/) (lang: C)

TOML C library

**Install with flint:**

```bash
flint add cherts:tomlc99
```

#### [tomlplusplus](https://mainak55512.github.io/flint-cherts/packages/tomlplusplus/) (lang: C++)

Header-only TOML config file parser and serializer for C++17.

**Install with flint:**

```bash
flint add cherts:tomlplusplus
```

#### [toml11](https://mainak55512.github.io/flint-cherts/packages/toml11/) (lang: C++)

TOML for Modern C++

**Install with flint:**

```bash
flint add cherts:toml11
```

#### [inih](https://mainak55512.github.io/flint-cherts/packages/inih/) (lang: C)

Simple .INI file parser in C, good for embedded systems

**Install with flint:**

```bash
flint add cherts:inih
```

#### [mINI](https://mainak55512.github.io/flint-cherts/packages/mINI/) (lang: C++)

INI file reader and writer

**Install with flint:**

```bash
flint add cherts:mINI
```

#### [pugixml](https://mainak55512.github.io/flint-cherts/packages/pugixml/) (lang: C++)

Light-weight, simple and fast XML parser for C++ with XPath support

**Install with flint:**

```bash
flint add cherts:pugixml
```

#### [rapidcsv](https://mainak55512.github.io/flint-cherts/packages/rapidcsv/) (lang: C++)

C++ CSV parser library

**Install with flint:**

```bash
flint add cherts:rapidcsv
```

#### [md4c](https://mainak55512.github.io/flint-cherts/packages/md4c/) (lang: C)

Fast, compact, dependency-free Markdown parser for C.

**Install with flint:**

```bash
flint add cherts:md4c
```

---

### Networking & HTTP

#### [Mongoose](https://mainak55512.github.io/flint-cherts/packages/mongoose/) (lang: C)

A http library for C.

**Install with flint:**

```bash
flint add cherts:mongoose
```

#### [Crow](https://mainak55512.github.io/flint-cherts/packages/crow/) (lang: C++)

A http server library for C++ projects.

**Install with flint:**

```bash
flint add cherts:crow
```

#### [boost/asio](https://mainak55512.github.io/flint-cherts/packages/asio/) (lang: C++)

Boost.org asio module

**Install with flint:**

```bash
flint add cherts:asio
```

---

### Compression

#### [lz4](https://mainak55512.github.io/flint-cherts/packages/lz4/) (lang: C)

Extremely Fast Compression algorithm

**Install with flint:**

```bash
flint add cherts:lz4
```

#### [zstd](https://mainak55512.github.io/flint-cherts/packages/zstd/) (lang: C)

Zstandard - Fast real-time compression algorithm

**Install with flint:**

```bash
flint add cherts:zstd
```

#### [libdeflate](https://mainak55512.github.io/flint-cherts/packages/libdeflate/) (lang: C, arch: x86)

Heavily optimized library for DEFLATE/zlib/gzip compression and decompression

**Install with flint:**

```bash
flint add cherts:libdeflate
```

---

### Cryptography

#### [libsodium](https://mainak55512.github.io/flint-cherts/packages/libsodium/) (lang: C)

A crypto library in C

**Install with flint:**

```bash
flint add cherts:libsodium
```

---

### Scripting

#### [lua](https://mainak55512.github.io/flint-cherts/packages/lua/) (lang: C)

An embeddable scripting language. This is the library version of the scripting language.

NOTE: the `flags` may change on the basis of environment.

**Install with flint:**

```bash
flint add cherts:lua
```
