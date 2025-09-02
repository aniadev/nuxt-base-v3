# Nuxt Base V3 Project

## Mô tả dự án

Đây là dự án base template sử dụng **Nuxt 3** - một framework hiện đại được xây dựng trên Vue.js 3, cung cấp trải nghiệm phát triển tuyệt vời với Server-Side Rendering (SSR), Static Site Generation (SSG), và nhiều tính năng mạnh mẽ khác.

## Kiến trúc dự án

### Technology Stack
- **Framework**: Nuxt.js 4.0.3
- **Frontend**: Vue.js 3.5.20
- **TypeScript**: Hỗ trợ đầy đủ với type checking
- **UI Framework**: TailwindCSS + Shadcn/ui components
- **State Management**: Pinia
- **Icons**: Nuxt Icon với Iconify
- **Charts**: ECharts
- **HTTP Client**: Axios
- **Utilities**: VueUse, Lodash

### Architecture Patterns
- **Component-based Architecture**: Sử dụng Vue 3 Composition API
- **File-based Routing**: Auto-routing dựa trên cấu trúc thư mục pages
- **Server-Side Rendering (SSR)**: Tối ưu SEO và performance
- **Type Safety**: Full TypeScript support
- **Modular Design**: Sử dụng Nuxt modules cho các tính năng mở rộng

## Cấu trúc thư mục

```
nuxt-base-v3/
├── app/                          # Thư mục chính của ứng dụng
│   ├── app.vue                   # Root component
│   ├── assets/                   # Static assets
│   │   ├── css/                  # CSS files
│   │   │   ├── fonts.css         # Font definitions
│   │   │   └── tailwind.css      # TailwindCSS config
│   │   ├── fonts/                # Font files
│   │   │   ├── jetbrains/        # JetBrains Mono font
│   │   │   └── TestTiempos/      # TestTiempos font family
│   │   └── scss/                 # SCSS files
│   │       └── main.scss         # Main SCSS file
│   ├── components/               # Vue components
│   │   └── ui/                   # UI components (Shadcn/ui)
│   │       ├── badge/
│   │       ├── button/
│   │       ├── card/
│   │       ├── color-mode/
│   │       ├── progress/
│   │       ├── separator/
│   │       └── switch/
│   ├── layouts/                  # Layout components
│   │   └── default.vue           # Default layout
│   ├── lib/                      # Utility functions
│   │   └── utils.ts              # Common utilities
│   ├── pages/                    # Page components (auto-routing)
│   │   └── index.vue             # Home page
│   └── plugins/                  # Nuxt plugins
│       └── ssr-width.ts          # SSR width plugin
├── public/                       # Public static files
│   ├── favicon.ico
│   ├── logo.png
│   ├── images/                   # Image assets
│   └── robots.txt
├── components.json               # Shadcn/ui configuration
├── eslint.config.mjs            # ESLint configuration
├── nuxt.config.ts               # Nuxt configuration
├── package.json                 # Dependencies và scripts
├── tailwind.config.js           # TailwindCSS configuration
└── tsconfig.json                # TypeScript configuration
```

### Giải thích cấu trúc

- **`app/`**: Thư mục chính chứa toàn bộ source code của ứng dụng
- **`components/`**: Chứa các Vue components có thể tái sử dụng
- **`layouts/`**: Chứa các layout template cho các trang
- **`pages/`**: Mỗi file Vue trong thư mục này tự động tạo route tương ứng
- **`plugins/`**: Chứa các plugin được chạy trước khi khởi tạo Vue app
- **`assets/`**: Chứa các file cần được xử lý bởi build tools (CSS, SCSS, fonts)
- **`public/`**: Chứa các file static được serve trực tiếp

## Thư viện và Dependencies

### Core Dependencies
- **nuxt** (4.0.3): Framework chính
- **vue** (3.5.20): Vue.js framework
- **vue-router** (4.5.1): Official router for Vue.js

### UI & Styling
- **@nuxtjs/tailwindcss**: TailwindCSS integration
- **shadcn-nuxt**: Shadcn/ui components for Nuxt
- **reka-ui**: Headless UI components
- **class-variance-authority**: CSS-in-JS variants
- **clsx** & **tailwind-merge**: Utility for class names
- **tailwindcss-animate**: Animation utilities
- **@nuxtjs/color-mode**: Dark/light mode support

### Icons & Images
- **@nuxt/icon**: Icon management with Iconify
- **@nuxt/image**: Optimized image component
- **@nuxt/fonts**: Font optimization
- **@iconify-json/ic** & **@iconify-json/mdi**: Icon collections

### State Management & Utilities
- **@pinia/nuxt**: State management
- **@vueuse/nuxt**: Collection of Vue utilities
- **nuxt-lodash**: Lodash utilities for Nuxt
- **axios**: HTTP client

### Charts & Data Visualization
- **echarts**: Powerful charting library
- **nuxt-echarts**: ECharts integration for Nuxt
- **vue-echarts**: Vue wrapper for ECharts
- **@tanstack/vue-table**: Headless table component

### Development Tools
- **@nuxt/eslint**: ESLint integration
- **@nuxt/devtools**: Development tools
- **typescript**: TypeScript support
- **prettier**: Code formatting
- **sass-embedded**: SCSS support

## Hướng dẫn cài đặt

### Yêu cầu hệ thống
- **Node.js**: >= 18.x
- **Package Manager**: pnpm (khuyên dùng), npm, hoặc yarn

### Cài đặt dự án

1. **Clone repository**
```bash
git clone <repository-url>
cd nuxt-base-v3
```

2. **Cài đặt dependencies**
```bash
# Sử dụng pnpm (khuyên dùng)
pnpm install

# Hoặc sử dụng npm
npm install

# Hoặc sử dụng yarn
yarn install
```

3. **Chạy development server**
```bash
pnpm dev
# hoặc npm run dev
# hoặc yarn dev
```

Ứng dụng sẽ chạy tại `http://localhost:3000`

### Scripts có sẵn

```bash
# Development
pnpm dev              # Chạy development server

# Production
pnpm build            # Build ứng dụng cho production
pnpm preview          # Preview bản build production
pnpm generate         # Generate static site

# Maintenance
pnpm postinstall      # Prepare Nuxt (auto-run sau install)
```

### Cấu hình môi trường

Tạo file `.env` trong thư mục root để cấu hình biến môi trường:

```env
# API Configuration
API_BASE_URL=https://api.example.com

# App Configuration
APP_NAME=Nuxt Base V3
APP_URL=http://localhost:3000
```

## Tính năng chính

- ✅ **Server-Side Rendering (SSR)** - Tối ưu SEO và performance
- ✅ **Static Site Generation (SSG)** - Deploy dễ dàng
- ✅ **TypeScript** - Type safety đầy đủ
- ✅ **TailwindCSS** - Utility-first CSS framework
- ✅ **Shadcn/ui Components** - Pre-built UI components
- ✅ **Dark/Light Mode** - Theme switching
- ✅ **Icon System** - Iconify integration
- ✅ **Image Optimization** - Nuxt Image module
- ✅ **Font Optimization** - Custom fonts with optimization
- ✅ **State Management** - Pinia store
- ✅ **ESLint & Prettier** - Code quality tools
- ✅ **Responsive Design** - Mobile-first approach

## Development Guidelines

### Code Style
- Sử dụng Composition API cho Vue components
- Follow ESLint rules được cấu hình
- Sử dụng TypeScript cho type safety
- Component naming convention: PascalCase
- File naming convention: kebab-case

### Component Structure
```vue
<template>
  <!-- Template content -->
</template>

<script setup lang="ts">
// Composition API logic
</script>

<style scoped>
/* Component styles */
</style>
```

## Triển khai

### Build cho Production
```bash
pnpm build
```

### Static Generation
```bash
pnpm generate
```

### Docker (Optional)
Có thể tạo Dockerfile để containerize ứng dụng:

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "run", "preview"]
```

## Đóng góp

1. Fork dự án
2. Tạo feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Tạo Pull Request

## License

Dự án này được phân phối dưới MIT License. Xem `LICENSE` file để biết thêm chi tiết.

## Liên hệ

- GitHub: [Repository URL]
- Email: your.email@example.com

---

**Made with ❤️ using Nuxt 3**
