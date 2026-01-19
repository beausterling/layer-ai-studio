# LayerAI.Studio

A web-based layer-aware animation compositor that enables filmmakers to create 2D animated compositions using AI-generated content. Combine timeline-based editing with a spatial canvas view to generate, import, composite, and export animated scenes with precise control over individual layers.

## Overview

LayerAI.Studio solves the fundamental problem that animation is prohibitively time-consuming for independent creators. Traditional animation requires hundreds of hours per minute of finished content. LayerAI.Studio leverages AI video generation to dramatically reduce this time while providing the compositing control that monolithic AI video tools lack.

### Key Features

- **Layer-Based Composition**: Up to 5 layers with full control over z-order, positioning, scaling, and rotation
- **Timeline Editing**: Intuitive timeline with layer tracks, clip trimming, and playhead scrubbing
- **AI Video Generation**: Integrated support for multiple AI video generation APIs:
  - Kling
  - Luma Dream Machine
  - Runway Gen-3
  - Google Veo 3.1
  - OpenAI Sora
- **AI Image Generation**: Nana Banana Pro integration for characters and 3D stills
- **Chroma Key**: Green screen background removal with adjustable tolerance
- **Layer Adjustments**: Opacity, brightness, contrast, saturation, and color temperature controls
- **Feathered Edges**: Soft edge blending for natural layer compositing
- **Import Support**: PNG, JPG, WEBP images and MP4, MOV, WEBM videos
- **Export**: MP4 output at 720p and 1080p resolutions
- **Cloud Storage**: Projects saved to the cloud via Supabase
- **Auto-Save**: Automatic project saving to prevent work loss

## Tech Stack

### Frontend
- **Framework**: React 18+ with TypeScript
- **Styling**: Tailwind CSS
- **State Management**: Zustand or Redux
- **API State**: React Query
- **Rendering**: HTML5 Canvas / WebGL
- **Video Processing**: FFmpeg.wasm (client-side)

### Backend
- **Platform**: Supabase
  - Authentication (email/password)
  - PostgreSQL Database
  - Storage (user uploads and generated content)
  - Edge Functions (API orchestration)

### Browser Support
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Getting Started

### Prerequisites

- Node.js 18+ and npm/yarn/pnpm
- A Supabase account and project
- API keys for AI generation services (at least one required):
  - Kling API
  - Luma API
  - Runway API
  - Google Veo API
  - OpenAI API (for Sora)
  - Nana Banana Pro API

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/beausterling/layer-ai-studio.git
   cd layer-ai-studio
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**

   Copy the example environment file and configure your credentials:
   ```bash
   cp .env.example .env.local
   ```

   Edit `.env.local` with your configuration (see [Environment Variables](#environment-variables) below).

4. **Set up Supabase**

   - Create a new Supabase project at [supabase.com](https://supabase.com)
   - Run the database migrations (see `/supabase/migrations`)
   - Configure storage buckets for user assets

5. **Start the development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**

   Navigate to `http://localhost:3000`

## Environment Variables

Create a `.env.local` file in the root directory with the following variables:

```env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# AI Video Generation APIs (configure at least one)
KLING_API_KEY=your-kling-api-key
LUMA_API_KEY=your-luma-api-key
RUNWAY_API_KEY=your-runway-api-key
VEO_API_KEY=your-veo-api-key
OPENAI_API_KEY=your-openai-api-key

# AI Image Generation
NANA_BANANA_API_KEY=your-nana-banana-api-key

# Optional: Blender MCP Integration
BLENDER_MCP_ENDPOINT=your-blender-mcp-endpoint
```

> **Important**: Never commit `.env.local` or any file containing API keys to version control. These files are excluded via `.gitignore`.

## Project Structure

```
layer-ai-studio/
├── public/                 # Static assets
├── src/
│   ├── app/               # Next.js app router pages
│   ├── components/        # React components
│   │   ├── canvas/        # Canvas rendering components
│   │   ├── timeline/      # Timeline components
│   │   ├── properties/    # Properties panel components
│   │   ├── ai/            # AI generation UI components
│   │   └── ui/            # Shared UI components
│   ├── hooks/             # Custom React hooks
│   ├── lib/               # Utility libraries
│   │   ├── supabase/      # Supabase client and helpers
│   │   ├── ai/            # AI API integrations
│   │   └── video/         # Video processing utilities
│   ├── stores/            # State management stores
│   └── types/             # TypeScript type definitions
├── supabase/
│   ├── migrations/        # Database migrations
│   └── functions/         # Edge functions
├── .env.example           # Example environment variables
├── .env.local             # Local environment variables (not committed)
└── package.json
```

## Development

### Available Scripts

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm run start

# Run linting
npm run lint

# Run type checking
npm run typecheck

# Run tests
npm run test

# Run tests with coverage
npm run test:coverage
```

### Database Migrations

```bash
# Generate a new migration
npx supabase migration new migration_name

# Apply migrations locally
npx supabase db push

# Apply migrations to production
npx supabase db push --db-url your-production-db-url
```

## Architecture

### AI Generation Service

The application uses an abstraction layer for managing multiple AI video generation APIs:

```
┌─────────────────────────────────────────┐
│           AI Generation Service         │
│       (Supabase Edge Function)          │
├─────────────────────────────────────────┤
│  - Unified request interface            │
│  - Provider selection logic             │
│  - API key management                   │
│  - Response normalization               │
│  - Error handling & retries             │
└─────────────┬───────────────────────────┘
              │
    ┌─────────┼─────────┬─────────┬─────────┐
    ▼         ▼         ▼         ▼         ▼
  Kling    Runway     Luma    Veo 3.1    Sora
```

### Data Model

- **Users**: Managed via Supabase Auth
- **Projects**: Animation project metadata and composition state
- **Layers**: Individual layer data (type, source, transforms, effects, timing)
- **Assets**: User uploads and AI-generated content stored in Supabase Storage

## Usage Guide

### Creating Your First Animation

1. **Sign up/Sign in** to your account
2. **Create a new project** from the dashboard
3. **Add layers** by importing images/videos or generating AI content
4. **Position layers** on the canvas using drag-and-drop
5. **Arrange timing** on the timeline
6. **Apply effects** like chroma key and color adjustments
7. **Preview** your composition
8. **Export** as MP4

### Tips for Green Screen Characters

For best results when creating AI-animated characters:
- Use a solid, bright green (#00FF00) background
- Ensure consistent lighting on the character
- Keep a clear silhouette with no green in the character
- Center the character in the frame
- Use high resolution source images (minimum 1024x1024)

## Performance Targets

| Metric | Target |
|--------|--------|
| Initial page load | ≤3s (P95) |
| Canvas render (5 layers) | ≤16ms (60fps) |
| Timeline scrub response | ≤100ms |
| Project save | ≤2s |
| Export (1min @ 1080p) | ≤5min |

## Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### Development Process

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Run tests and linting
5. Commit your changes (`git commit -m 'Add amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

## Security

- API keys are stored server-side only and never exposed to the client
- All data in transit uses TLS 1.3
- Data at rest is encrypted using AES-256 (Supabase default)
- File uploads are validated for type and size (max 100MB)
- GDPR-compliant data handling

If you discover a security vulnerability, please report it privately to the maintainers.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Supabase](https://supabase.com) for backend infrastructure
- [FFmpeg.wasm](https://ffmpegwasm.netlify.app/) for client-side video processing
- AI generation providers: Kling, Luma, Runway, Google, OpenAI, Nana Banana Pro

## Support

- **Documentation**: [docs.layerai.studio](https://docs.layerai.studio) (coming soon)
- **Issues**: [GitHub Issues](https://github.com/beausterling/layer-ai-studio/issues)
- **Discussions**: [GitHub Discussions](https://github.com/beausterling/layer-ai-studio/discussions)

---

**LayerAI.Studio** - Bringing AI-powered animation to independent creators.
