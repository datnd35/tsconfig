
# Lý thuyết

### 🔹 Phần 1 – Cấu hình cơ bản

* **`esModuleInterop: true`**
  Giúp TypeScript và CommonJS (CJS) “hòa bình sống chung”. Nên luôn bật.

* **`skipLibCheck: true`**
  Bỏ qua kiểm tra kiểu trong các file `.d.ts` (thư viện bên thứ ba).
  Giúp tránh lỗi phát sinh từ `node_modules` — vì đó là code bạn **không kiểm soát**.

* **`target: "ES2022"`**
  Mức ECMAScript hiện đại, đủ để chạy tốt trên trình duyệt và Node mới.

* **`moduleDetection: "force"`**
  Ép tất cả file được coi là module thay vì script toàn cục. Rất quan trọng với các dự án hiện đại.

* **`allowJs: true` / `resolveJsonModule: true`**
  Cho phép import file `.js` hoặc `.json` khi cần.

### 🔹 Phần 2 – Strict Mode

* **`strict: true`**
  Bắt buộc. Hầu hết các thư viện TypeScript đều giả định bạn bật strict.
  Giúp phát hiện sớm lỗi kiểu dữ liệu.
* **Không cần bật**: `noUnusedLocals`, `noUnusedParameters` — vì dễ gây phiền.
* **`noUncheckedIndexedAccess: true`** – tăng an toàn khi truy cập mảng/record.


### 🔹 Phần 3 – Bạn có transpile bằng TypeScript không?

#### ✅ Nếu CÓ dùng `tsc` để tạo JS output:

```json
{
  "moduleResolution": "node16" | "nodenext",
  "module": "nodenext",
  "outDir": "dist",
  "sourceMap": true
}
```

* `moduleResolution: nodeNext` → đảm bảo code build ra tương thích Node.
* `outDir` → nơi lưu JS output (tránh để cạnh file `.ts`).
* `sourceMap: true` → hỗ trợ debug.

#### ✅ Nếu KHÔNG dùng TypeScript để transpile (ví dụ dùng `esbuild`, `vite`, `next`, `bun`, `tsx`):

```json
{
  "moduleResolution": "bundler",
  "module": "esnext",
  "noEmit": true
}
```

* TypeScript chỉ để **type-check**, không sinh ra JS.
* Thường áp dụng trong các framework frontend hiện đại.



### 🔹 Phần 4 – Chạy ở môi trường nào?

* Nếu **code chạy trong DOM** →
  `lib: ["ES2022", "DOM", "DOM.Iterable"]`
* Nếu **chạy trên Node/server** →
  `lib: ["ES2022"]` (không nên có DOM typings như `window`, `document`).


### 🔹 Phần 5 – Xây dựng library hoặc monorepo

* **`declaration: true`** → sinh file `.d.ts` khi build.
* **`composite: true`** → bật incremental build trong monorepo.
* **`declarationMap: true`** → khi “Go to Definition” sẽ nhảy tới source thật, không phải `.d.ts`.


### 🔹 Tổng kết nhanh

| Mục tiêu               | Cấu hình chính                                                      |
| ---------------------- | ------------------------------------------------------------------- |
| Dự án frontend/bundler | `moduleResolution: "bundler"`, `noEmit: true`, `module: "esnext"`   |
| Dự án NodeJS           | `moduleResolution: "nodenext"`, `outDir: "dist"`, `sourceMap: true` |
| Dự án monorepo/library | `declaration: true`, `declarationMap: true`, `composite: true`      |
| Mọi trường hợp         | `strict: true`, `esModuleInterop: true`, `skipLibCheck: true`       |

### 🔹 Ý chính cuối video

* Phần lớn các dự án hiện đại (~90%) nên **chọn hướng “bundler + noEmit”** vì build sẽ do bundler như Vite, Webpack, hay Nx xử lý.
* Cấu hình này bao phủ **80–90%** nhu cầu thực tế khi khởi tạo `tsconfig.json`.

# Diagram 

### 1. Tổng thể “cấu trúc cây” của `tsconfig.json`

```
tsconfig.json
├── compilerOptions
│   ├── base options
│   │   ├── target
│   │   ├── module
│   │   ├── lib
│   │   ├── allowJs
│   │   ├── resolveJsonModule
│   │   ├── esModuleInterop
│   │   ├── skipLibCheck
│   │   ├── moduleDetection
│   │   └── jsx
│   │
│   ├── strictness options
│   │   ├── strict
│   │   ├── noImplicitAny
│   │   ├── noUncheckedIndexedAccess
│   │   ├── noUnusedLocals / noUnusedParameters
│   │   └── strictNullChecks
│   │
│   ├── emit options (nếu transpile bằng tsc)
│   │   ├── outDir
│   │   ├── sourceMap
│   │   ├── declaration
│   │   ├── declarationMap
│   │   └── composite
│   │
│   ├── module resolution
│   │   ├── moduleResolution
│   │   ├── baseUrl
│   │   └── paths
│   │
│   └── other
│       ├── incremental
│       ├── noEmit
│       └── allowSyntheticDefaultImports
│
├── include
│   └── ["src/**/*"]
│
├── exclude
│   └── ["node_modules", "dist"]
│
└── references (nếu monorepo)
    ├── { path: "../shared" }
    ├── { path: "../api" }
    └── { path: "../ui" }
```

### 2. Dòng chảy hoạt động (logic TypeScript)

```
                    ┌───────────────────────────────┐
                    │  Developer writes *.ts files  │
                    └──────────────┬────────────────┘
                                   │
                                   ▼
                       ┌────────────────────┐
                       │  tsconfig.json     │
                       │  ↓ compilerOptions │
                       └─────────┬──────────┘
                                 │
        ┌────────────────────────────────────────────────┐
        │                                                │
        ▼                                                ▼
   Type Checking                                Transpilation (emit JS)
   ├─ strict:true                               ├─ target:"ES2022"
   ├─ skipLibCheck:true                         ├─ outDir:"dist"
   ├─ noImplicitAny:false                       ├─ sourceMap:true
   └─ moduleResolution:"bundler"                └─ declaration:true
        │                                                │
        ▼                                                ▼
  TypeScript Compiler (tsc --noEmit)             JS Output / .d.ts Files
        │                                                │
        └────────────────────────────┬───────────────────┘
                                     ▼
                            Editor IntelliSense
                            (hover, autocomplete, go-to-definition)
```


### 3. Cách TypeScript “đọc hiểu” module

```
import { something } from 'lib'

┌────────────────────────────────────────────┐
│  moduleResolution: "bundler"               │
│     → dùng logic giống Vite/Webpack        │
│                                             │
│  moduleResolution: "nodenext"               │
│     → dùng logic import/export Node ESM     │
└────────────────────────────────────────────┘
```

→ Sau khi tìm thấy module:

```
"baseUrl": "./src"
"paths": {
  "@core/*": ["app/core/*"],
  "@shared/*": ["shared/*"]
}
```

giúp TypeScript biết đường đi tới file thật:

```
import { X } from '@core/utils'  →  ./src/app/core/utils.ts
```

### 4. Khi có nhiều tsconfig (monorepo hoặc Nx workspace)

```
micro-fe-workspace/
├── tsconfig.base.json        ← gốc chung cho tất cả app/lib
│
├── projects/
│   ├── shell/
│   │   ├── tsconfig.app.json  ← extends ../../tsconfig.base.json
│   │   └── tsconfig.spec.json
│   │
│   ├── production/
│   │   ├── tsconfig.app.json
│   │   └── tsconfig.spec.json
│   │
│   ├── quality/
│   │   └── tsconfig.app.json
│   │
│   └── warehouse/
│       └── tsconfig.app.json
│
└── libs/
    └── common/
        └── tsconfig.lib.json
```

→ **Cơ chế kế thừa:**

```
tsconfig.app.json  ──extends──▶  tsconfig.base.json
```

`tsc` hợp nhất cấu hình và chỉ thay phần khác biệt của mỗi project.


### 5. Mindmap nhanh “ý nghĩa thực tiễn”

```
┌────────────────────────────────────┐
│   esModuleInterop = true           │  ⇒ import/export hòa hợp
│   skipLibCheck = true              │  ⇒ bỏ qua type check node_modules
│   strict = true                    │  ⇒ phát hiện lỗi sớm
│   noEmit = true                    │  ⇒ chỉ kiểm tra type, không build JS
│   moduleResolution = "bundler"     │  ⇒ dùng cho frontend build tools
│   target = "ES2022"                │  ⇒ output JS hiện đại
│   lib = ["ES2022","DOM"]           │  ⇒ bật typings môi trường trình duyệt
└────────────────────────────────────┘
```

