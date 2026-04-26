# Sparklink Web端技术开发文档

## 1. 技术栈选型

### 1.1 核心技术选型

| 类别 | 技术选型 | 版本 | 说明 |
|------|---------|------|------|
| 框架 | Next.js | 14+ | App Router, SSR/SSG |
| 语言 | TypeScript | 5.x | 类型安全 |
| 样式 | Tailwind CSS | 3.x | 原子化CSS |
| 动画 | Framer Motion | 11.x | 流畅过渡效果 |
| 多语言 | next-intl | 14.x | 国际化方案 |
| 图标 | Lucide React | - | 图标库 |
| 表单 | React Hook Form | 7.x | 表单处理 |
| 部署 | Vercel | - | Edge Network |

### 1.2 开发工具

| 工具 | 用途 |
|------|------|
| VS Code | 代码编辑器 |
| ESLint | 代码检查 |
| Prettier | 代码格式化 |
| GitHub Actions | CI/CD |

---

## 2. 页面结构

### 2.1 页面清单

| 页面 | 路由 | 描述 |
|------|------|------|
| 首页 | /[locale] | 产品落地页 |
| 首页(默认) | / | 重定向到/en |
| 下载页 | /[locale]/download | 下载引导 |
| 隐私政策 | /[locale]/privacy | 隐私政策 |
| 服务条款 | /[locale]/terms | 服务条款 |
| FAQ | /[locale]/faq | 常见问题 |

### 2.2 目录结构

```
web/
├── src/
│   ├── app/
│   │   ├── [locale]/              # 多语言路由
│   │   │   ├── page.tsx          # 首页
│   │   │   ├── download/        # 下载页
│   │   │   ├── privacy/       # 隐私政策
│   │   │   ├── terms/        # 服务条款
│   │   │   ├── faq/          # FAQ
│   │   │   └── layout.tsx    # 布局
│   │   ├── api/              # API路由
│   │   ├── globals.css       # 全局样式
│   │   ├── layout.tsx        # 根布局
│   │   └── page.tsx          # 根页面(重定向)
│   ├── components/
│   │   ├── ui/              # 基础组件
│   │   │   ├── Button.tsx
│   │   │   ├── Container.tsx
│   │   │   └── ...
│   │   ├── sections/          # 页面区块
│   │   │   ├── Hero.tsx
│   │   │   ├── Features.tsx
│   │   │   ├── Testimonials.tsx
│   │   │   ├── Download.tsx
│   │   │   ├── Faq.tsx
│   │   │   └── Footer.tsx
│   │   └── layout/            # 布局组件
│   │       ├── Header.tsx
│   │       └── Footer.tsx
│   ├── lib/
│   │   ├── i18n.ts          # 国际化配置
│   │   ├── constants.ts       # 常量
│   │   └── utils.ts          # 工具函数
│   ├── messages/              # 翻译文件
│   │   ├── en.json
│   │   ├── zh-CN.json
│   │   ├── vi.json
│   │   ├── th.json
│   │   ├── id.json
│   │   ├── ms.json
│   │   ├── pt-BR.json
│   │   ├── es.json
│   │   └── ar.json
│   └── public/
│       ├── images/            # 静态图片
│       └── icons/            # 图标
├── public/
│   ├── robots.txt
│   └── sitemap.xml
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
├── package.json
└── vercel.json
```

---

## 3. 多语言系统

### 3.1 支持语言

| 语言代码 | 语言名称 | 国家/地区 | 优先级 |
|---------|---------|----------|--------|
| en | English | 通用 | P0 |
| zh-CN | 简体中文 | 港澳台/华人 | P0 |
| vi | Tiếng Việt | 越南 | P0 |
| th | ไทย | 泰国 | P0 |
| id | Indonesia | 印尼 | P0 |
| ms | Bahasa Melayu | 马来西亚 | P0 |
| pt-BR | Português | 巴西 | P0 |
| es | Español | 拉美 | P0 |
| ar | العرب��ة | 中东 | P0 |

### 3.2 国际化配置

```typescript
// lib/i18n.ts
import { getRequestConfig } from 'next-intl/server';
import { notFound } from 'next/navigation';

export const locales = ['en', 'zh-CN', 'vi', 'th', 'id', 'ms', 'pt-BR', 'es', 'ar'] as const;
export const defaultLocale = 'en';

export default getRequestConfig(async ({ locale }) => {
  if (!locales.includes(locale as any)) notFound();

  return {
    messages: (await import(`../messages/${locale}.json`)).default
  };
});
```

```typescript
// app/[locale]/layout.tsx
import { NextIntlClientProvider } from 'next-intl';
import { getMessages } from 'next-intl/server';

export default async function LocaleLayout({
  children,
  params
}: {
  children: React.ReactNode;
  params: { locale: string };
}) {
  const messages = await getMessages();

  return (
    <html lang={params.locale}>
      <body>
        <NextIntlClientProvider messages={messages}>
          {children}
        </NextIntlClientProvider>
      </body>
    </html>
  );
}
```

### 3.3 翻译文件示例

```json
// messages/en.json
{
  "Hero": {
    "title": "Secure Network Accelerator",
    "subtitle": "Fast, secure, and free VPN for everyone",
    "cta": "Download Now",
    "features": {
      "fast": "Lightning Fast",
      "secure": "Bank-Level Security",
      "free": "Free to Use"
    }
  },
  "Features": {
    "title": "Why Choose Sparklink",
    "items": [
      {
        "title": "One-Click Connect",
        "description": "Connect in seconds with our smart routing"
      },
      {
        "title": "Global Servers",
        "description": "50+ servers across 30+ countries"
      }
    ]
  },
  "Download": {
    "title": "Download Sparklink",
    "subtitle": "Start your free trial today",
    "android": "Download for Android",
    "ios": "Download for iOS"
  }
}
```

---

## 4. 核心组件

### 4.1 按钮组件

```typescript
// components/ui/Button.tsx
import { ButtonHTMLAttributes, forwardRef } from 'react';

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'ghost';
  size?: 'sm' | 'md' | 'lg';
}

export const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  ({ variant = 'primary', size = 'md', className, children, ...props }, ref) => {
    const baseStyles = 'inline-flex items-center justify-center font-medium rounded-xl transition-all duration-200';

    const variants = {
      primary: 'bg-gradient-to-r from-blue-600 to-violet-600 text-white hover:opacity-90',
      secondary: 'bg-slate-800 text-white hover:bg-slate-700',
      ghost: 'text-slate-400 hover:text-white'
    };

    const sizes = {
      sm: 'px-4 py-2 text-sm',
      md: 'px-6 py-3 text-base',
      lg: 'px-8 py-4 text-lg'
    };

    return (
      <button
        ref={ref}
        className={`${baseStyles} ${variants[variant]} ${sizes[size]} ${className || ''}`}
        {...props}
      >
        {children}
      </button>
    );
  }
);
```

### 4.2 Hero区域

```typescript
// components/sections/Hero.tsx
'use client';

import { motion } from 'framer-motion';
import { useTranslations } from 'next-intl';
import { Button } from '../ui/Button';

export function Hero() {
  const t = useTranslations('Hero');

  return (
    <section className="relative min-h-screen flex items-center justify-center overflow-hidden">
      {/* 背景效果 */}
      <div className="absolute inset-0 bg-gradient-to-b from-slate-900 to-slate-950" />

      <div className="absolute inset-0 overflow-hidden">
        <div className="absolute -top-1/2 -left-1/2 w-full h-full bg-blue-500/20 rounded-full blur-3xl opacity-30" />
        <div className="absolute -bottom-1/2 -right-1/2 w-full h-full bg-violet-500/20 rounded-full blur-3xl opacity-30" />
      </div>

      {/* 内容 */}
      <div className="relative z-10 container mx-auto px-4 text-center">
        <motion.h1
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          className="text-5xl md:text-7xl font-bold text-white mb-6"
        >
          {t('title')}
        </motion.h1>

        <motion.p
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.1 }}
          className="text-xl text-slate-400 mb-8"
        >
          {t('subtitle')}
        </motion.p>

        <motion.div
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.2 }}
          className="flex flex-col sm:flex-row gap-4 justify-center"
        >
          <Button size="lg" onClick={() => window.location.href = '/download'}>
            {t('cta')}
          </Button>
        </motion.div>

        {/* 特性标签 */}
        <motion.div
          initial={{ opacity: 0 }}
          animate={{ opacity: 1 }}
          transition={{ delay: 0.3 }}
          className="flex flex-wrap justify-center gap-8 mt-16"
        >
          {['fast', 'secure', 'free'].map((feature) => (
            <div key={feature} className="flex items-center gap-2 text-slate-400">
              <span className="w-2 h-2 rounded-full bg-green-500" />
              {t(`features.${feature}`)}
            </div>
          ))}
        </motion.div>
      </div>
    </section>
  );
}
```

### 4.3 功能介绍区块

```typescript
// components/sections/Features.tsx
'use client';

import { motion } from 'framer-motion';
import { useTranslations } from 'next-intl';
import { Shield, Zap, Globe, Star } from 'lucide-react';

const icons = {
  shield: Shield,
  zap: Zap,
  globe: Globe,
  star: Star
};

export function Features() {
  const t = useTranslations('Features');

  const items = t.raw('items') as Array<{ title: string; description: string; icon: string }>;

  return (
    <section className="py-24 bg-slate-950">
      <div className="container mx-auto px-4">
        <motion.h2
          initial={{ opacity: 0, y: 20 }}
          whileInView={{ opacity: 1, y: 0 }}
          className="text-4xl font-bold text-white text-center mb-16"
        >
          {t('title')}
        </motion.h2>

        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          {items.map((item, index) => {
            const Icon = icons[item.icon as keyof typeof icons] || Star;

            return (
              <motion.div
                key={index}
                initial={{ opacity: 0, y: 20 }}
                whileInView={{ opacity: 1, y: 0 }}
                transition={{ delay: index * 0.1 }}
                className="bg-slate-900 rounded-2xl p-6 border border-slate-800"
              >
                <Icon className="w-12 h-12 text-blue-500 mb-4" />
                <h3 className="text-xl font-semibold text-white mb-2">
                  {item.title}
                </h3>
                <p className="text-slate-400">{item.description}</p>
              </motion.div>
            );
          })}
        </div>
      </div>
    </section>
  );
}
```

### 4.4 用户评价区块

```typescript
// components/sections/Testimonials.tsx
'use client';

import { useTranslations } from 'next-intl';

const testimonials = [
  {
    name: 'John D.',
    country: 'United States',
    avatar: 'JD',
    rating: 5,
    text: 'Amazing app! Works perfectly for streaming.'
  },
  {
    name: 'María G.',
    country: 'Spain',
    avatar: 'MG',
    rating: 5,
    text: 'Best free VPN I have ever used.'
  },
  {
    name: 'Tanaka Y.',
    country: 'Japan',
    avatar: 'TY',
    rating: 5,
    text: 'Fast connection, great for gaming.'
  }
];

export function Testimonials() {
  return (
    <section className="py-24 bg-slate-900">
      <div className="container mx-auto px-4">
        <h2 className="text-4xl font-bold text-white text-center mb-16">
          What Our Users Say
        </h2>

        <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
          {testimonials.map((item, index) => (
            <div
              key={index}
              className="bg-slate-800 rounded-2xl p-6"
            >
              <div className="flex gap-1 mb-4">
                {[...Array(item.rating)].map((_, i) => (
                  <span key={i} className="text-yellow-500">★</span>
                ))}
              </div>
              <p className="text-slate-300 mb-4">"{item.text}"</p>
              <div className="flex items-center gap-3">
                <div className="w-10 h-10 rounded-full bg-blue-600 flex items-center justify-center text-white font-medium">
                  {item.avatar}
                </div>
                <div>
                  <p className="text-white font-medium">{item.name}</p>
                  <p className="text-slate-400 text-sm">{item.country}</p>
                </div>
              </div>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
```

### 4.5 FAQ区块

```typescript
// components/sections/Faq.tsx
'use client';

import { useState } from 'react';
import { motion, AnimatePresence } from 'framer-motion';
import { useTranslations } from 'next-intl';
import { ChevronDown } from 'lucide-react';

interface FaqItem {
  question: string;
  answer: string;
}

export function Faq() {
  const [openIndex, setOpenIndex] = useState<number | null>(null);
  const t = useTranslations('Faq');

  const items = t.raw('items') as FaqItem[];

  return (
    <section className="py-24 bg-slate-950">
      <div className="container mx-auto px-4 max-w-3xl">
        <h2 className="text-4xl font-bold text-white text-center mb-16">
          {t('title')}
        </h2>

        <div className="space-y-4">
          {items.map((item, index) => (
            <div
              key={index}
              className="bg-slate-900 rounded-xl border border-slate-800 overflow-hidden"
            >
              <button
                onClick={() => setOpenIndex(openIndex === index ? null : index)}
                className="w-full px-6 py-4 flex items-center justify-between text-left"
              >
                <span className="text-white font-medium">{item.question}</span>
                <ChevronDown
                  className={`w-5 h-5 text-slate-400 transition-transform ${
                    openIndex === index ? 'rotate-180' : ''
                  }`}
                />
              </button>

              <AnimatePresence>
                {openIndex === index && (
                  <motion.div
                    initial={{ height: 0, opacity: 0 }}
                    animate={{ height: 'auto', opacity: 1 }}
                    exit={{ height: 0, opacity: 0 }}
                    className="overflow-hidden"
                  >
                    <p className="px-6 pb-4 text-slate-400">{item.answer}</p>
                  </motion.div>
                )}
              </AnimatePresence>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
```

### 4.6 下载区域

```typescript
// components/sections/Download.tsx
'use client';

import { motion } from 'framer-motion';
import { useTranslations } from 'next-intl';
import { Button } from '../ui/Button';
import { Download, Smartphone } from 'lucide-react';

export function Download() {
  const t = useTranslations('Download');

  return (
    <section className="py-24 bg-gradient-to-b from-slate-900 to-slate-950">
      <div className="container mx-auto px-4 text-center">
        <motion.h2
          initial={{ opacity: 0, y: 20 }}
          whileInView={{ opacity: 1, y: 0 }}
          className="text-4xl font-bold text-white mb-4"
        >
          {t('title')}
        </motion.h2>

        <motion.p
          initial={{ opacity: 0, y: 20 }}
          whileInView={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.1 }}
          className="text-xl text-slate-400 mb-12"
        >
          {t('subtitle')}
        </motion.p>

        <motion.div
          initial={{ opacity: 0, y: 20 }}
          whileInView={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.2 }}
          className="flex flex-col sm:flex-row gap-4 justify-center"
        >
          <Button size="lg" className="gap-2">
            <Smartphone className="w-5 h-5" />
            {t('android')}
          </Button>

          <Button size="lg" variant="secondary" className="gap-2">
            <Download className="w-5 h-5" />
            {t('ios')}
          </Button>
        </motion.div>
      </div>
    </section>
  );
}
```

### 4.7 页脚组件

```typescript
// components/layout/Footer.tsx
export function Footer() {
  const currentYear = new Date().getFullYear();

  return (
    <footer className="py-12 bg-slate-950 border-t border-slate-800">
      <div className="container mx-auto px-4">
        <div className="flex flex-col md:flex-row justify-between items-center gap-4">
          <div className="flex items-center gap-2">
            <span className="text-xl font-bold text-white">Sparklink</span>
          </div>

          <nav className="flex gap-6">
            <a href="/privacy" className="text-slate-400 hover:text-white">
              Privacy
            </a>
            <a href="/terms" className="text-slate-400 hover:text-white">
              Terms
            </a>
            <a href="/faq" className="text-slate-400 hover:text-white">
              FAQ
            </a>
          </nav>

          <p className="text-slate-500">
            © {currentYear} Sparklink. All rights reserved.
          </p>
        </div>
      </div>
    </footer>
  );
}
```

---

## 5. API设计

### 5.1 用户反馈接口

```typescript
// src/app/api/feedback/route.ts
import { NextRequest, NextResponse } from 'next/server';

interface FeedbackRequest {
  email?: string;
  message: string;
  locale: string;
  platform: string;
}

export async function POST(request: NextRequest) {
  try {
    const body: FeedbackRequest = await request.json();

    if (!body.message) {
      return NextResponse.json(
        { success: false, message: 'Message is required' },
        { status: 400 }
      );
    }

    // 存储反馈到数据库或发送邮件
    console.log('Feedback received:', body);

    return NextResponse.json({ success: true });
  } catch (error) {
    return NextResponse.json(
      { success: false, message: 'Internal server error' },
      { status: 500 }
    );
  }
}
```

### 5.2 下载统计接口

```typescript
// src/app/api/download/route.ts
import { NextRequest, NextResponse } from 'next/server';

interface DownloadRequest {
  platform: 'android' | 'ios' | 'windows' | 'mac';
  channel?: string;
  locale?: string;
}

export async function POST(request: NextRequest) {
  try {
    const body: DownloadRequest = await request.json();

    // 记录下载统计
    console.log('Download recorded:', body);

    return NextResponse.json({ success: true });
  } catch (error) {
    return NextResponse.json(
      { success: false, message: 'Internal server error' },
      { status: 500 }
    );
  }
}
```

### 5.3 版本查询接口

```typescript
// src/app/api/version/route.ts
import { NextResponse } from 'next/server';

interface VersionInfo {
  android: string;
  ios: string;
  windows: string;
  mac: string;
}

export async function GET() {
  const version: VersionInfo = {
    android: '1.0.0',
    ios: '1.0.0',
    windows: '1.0.0',
    mac: '1.0.0'
  };

  return NextResponse.json({ latest: version, updateRequired: false });
}
```

---

## 6. 样式规范

### 6.1 Tailwind配置

```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss';

const config: Config = {
  content: [
    './src/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          DEFAULT: '#4F46E5',
          light: '#818CF8',
          dark: '#3730A3'
        },
        secondary: '#06B6D4'
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif']
      }
    },
  },
  plugins: [],
};

export default config;
```

### 6.2 全局样式

```css
/* src/app/globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

:root {
  --background: #0F172A;
  --foreground: #F8FAFC;
}

body {
  background: var(--background);
  color: var(--foreground);
  font-family: 'Inter', system-ui, sans-serif;
}

/* RTL支持 */
[dir="rtl"] {
  direction: rtl;
}
```

### 6.3 阿拉伯语RTL支持

```typescript
// components/ArabicLayout.tsx
import { ReactNode } from 'react';

export function ArabicLayout({ children }: { children: ReactNode }) {
  return (
    <div dir="rtl">
      {children}
    </div>
  );
}
```

---

## 7. 性能优化

### 7.1 首屏加载优化

| 优化项 | 方案 |
|------|------|
| SSR | Next.js Server Components |
| 图片优化 | next/image 自动优化 |
| 字体 | next/font 预加载 |
| 代码分割 | 自动按路由分割 |

### 7.2 Vercel配置

```json
// vercel.json
{
  "framework": "nextjs",
  "regions": ["iad1", "sfo1", "sin1", "gru1"],
  "routes": [
    {
      "src": "/(.*)",
      "headers": {
        "Cache-Control": "public, max-age=0, s-maxage=3600"
      }
    }
  ]
}
```

### 7.3 静态资源缓存

```typescript
// next.config.js
module.exports = {
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [
          {
            key: 'Cache-Control',
            value: 'public, max-age=31536000, immutable'
          }
        ]
      }
    ];
  }
};
```

---

## 8. SEO优化

### 8.1 Meta标签

```typescript
// app/[locale]/page.tsx
import { Metadata } from 'next';

export async function generateMetadata({
  params
}: {
  params: { locale: string };
}): Promise<Metadata> {
  const t = await getTranslations(params.locale, 'Metadata');

  return {
    title: t('title'),
    description: t('description'),
    openGraph: {
      title: t('title'),
      description: t('description'),
      type: 'website'
    }
  };
}
```

### 8.2 sitemap.xml

```xml
<!-- public/sitemap.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://sparklink.app/</loc>
    <changefreq>daily</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://sparklink.app/download</loc>
    <changefreq>weekly</changefreq>
  </url>
</urlset>
```

### 8.3 robots.txt

```
User-agent: *
Allow: /
Sitemap: https://sparklink.app/sitemap.xml
```

---

## 9. 与App协同

### 9.1 Deep Link

```
sparklink://download    唤起下载页
sparklink://connect    唤起并连接
```

### 9.2 跨平台追踪

```typescript
// 事件追踪
interface TrackEvent {
  event: string;
  properties?: Record<string, any>;
}

// 示例事件
const events = {
  landing_view: { source: 'web' },
  app_download_click: { platform: 'android', source: 'web' },
  app_open: { source: 'deeplink' }
};
```

---

## 10. 开发计划

### 10.1 任务分配

| 阶段 | 任务 | 工时 |
|------|------|------|
| 1 | 项目初始化 + 多语言配置 | 2h |
| 2 | 首页Hero + 背景动效 | 2h |
| 3 | 功能介绍区块 | 2h |
| 4 | 用户评价 + FAQ | 2h |
| 5 | 下载区域 + 页脚 | 1h |
| 6 | 下载页 + 政策页 | 2h |
| 7 | API对接 + 统计 | 1h |
| 8 | SEO + 部署测试 | 2h |
| **总计** | | **14h** |

### 10.2 翻译优先级

| 阶段 | 语言 |
|------|------|
| P0 | en, zh-CN |
| P1 | vi, th, id, ms |
| P2 | pt-BR, es, ar |

---

## 11. 附录

### 11.1 环境变量

```env
NEXT_PUBLIC_API_URL=https://api.sparklink.app
NEXT_PUBLIC_APP_LINK=sparklink://
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
```

### 11.2 依赖包

```json
{
  "dependencies": {
    "next": "14.x",
    "react": "18.x",
    "react-dom": "18.x",
    "next-intl": "14.x",
    "framer-motion": "11.x",
    "tailwindcss": "3.x",
    "lucide-react": "latest"
  },
  "devDependencies": {
    "typescript": "5.x",
    "eslint": "8.x",
    "prettier": "3.x"
  }
}
```

---

*文档版本：v1.0*
*最后更新：2024-xx-xx*