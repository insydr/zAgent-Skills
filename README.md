# zAgent-Skills

A comprehensive collection of AI agent skills for the zAgent framework. This repository contains 43 specialized skills that enable AI agents to perform a wide range of tasks including document manipulation, media generation, web interactions, and more.

## Overview

zAgent-Skills is a modular skill system designed to extend the capabilities of AI agents. Each skill is self-contained with its own documentation, scripts, and configuration files, making it easy to integrate, customize, and maintain.

## Skills Catalog

### AI & Media Processing

| Skill | Description |
|-------|-------------|
| **[ASR](./ASR)** | Automatic Speech Recognition - Convert audio to text using z-ai-web-dev-sdk |
| **[TTS](./TTS)** | Text-to-Speech - Convert text to natural-sounding speech |
| **[LLM](./LLM)** | Large Language Model chat completions for conversational AI |
| **[VLM](./VLM)** | Vision Language Model for image understanding and multimodal interactions |
| **[image-generation](./image-generation)** | AI-powered image generation from text prompts |
| **[image-edit](./image-edit)** | Image editing capabilities using AI |
| **[image-understand](./image-understand)** | Analyze and understand visual content |
| **[video-generation](./video-generation)** | Generate videos from text or images using AI |
| **[video-understand](./video-understand)** | Analyze and understand video content |

### Document Processing

| Skill | Description |
|-------|-------------|
| **[docx](./docx)** | Create, edit, and analyze Word documents with OOXML support |
| **[pdf](./pdf)** | PDF manipulation including form filling, extraction, and merging |
| **[pptx](./pptx)** | PowerPoint presentation creation and editing with OOXML schemas |
| **[xlsx](./xlsx)** | Spreadsheet manipulation with formula support and data analysis |

### Web & Search

| Skill | Description |
|-------|-------------|
| **[web-search](./web-search)** | Web search capabilities for real-time information retrieval |
| **[web-reader](./web-reader)** | Extract content from web pages automatically |
| **[agent-browser](./agent-browser)** | Headless browser automation for web navigation |
| **[multi-search-engine](./multi-search-engine)** | Multi-engine search with international support |

### Development & Engineering

| Skill | Description |
|-------|-------------|
| **[fullstack-dev](./fullstack-dev)** | Fullstack web development with Next.js 16, TypeScript, and Prisma |
| **[coding-agent](./coding-agent)** | Coding agent tools with planning, execution, and verification |
| **[skill-creator](./skill-creator)** | Create, validate, and benchmark new skills |
| **[skill-vetter](./skill-vetter)** | Security-first skill vetting for safe skill installation |

### Content & Writing

| Skill | Description |
|-------|-------------|
| **[blog-writer](./blog-writer)** | Blog writing with style guides and examples |
| **[seo-content-writer](./seo-content-writer)** | SEO-optimized content writing with title formulas |
| **[content-strategy](./content-strategy)** | Content strategy planning and execution |
| **[contentanalysis](./contentanalysis)** | Content analysis tools including ExtractWisdom workflow |
| **[writing-plans](./writing-plans)** | Writing plans for structured content creation |
| **[marketing-mode](./marketing-mode)** | Marketing-focused content generation |

### Research & Analysis

| Skill | Description |
|-------|-------------|
| **[finance](./finance)** | Finance API integration for market data and analysis |
| **[stock-analysis-skill](./stock-analysis-skill)** | Stock analysis with dividend tracking and rumor scanner |
| **[market-research-reports](./market-research-reports)** | Market research report generation with LaTeX templates |
| **[aminer-open-academic](./aminer-open-academic)** | Open academic research API integration |

### Design & UX

| Skill | Description |
|-------|-------------|
| **[ui-ux-pro-max](./ui-ux-pro-max)** | Comprehensive UI/UX design tools with design system data |
| **[visual-design-foundations](./visual-design-foundations)** | Color systems, typography, and spacing guidelines |

### Specialized Skills

| Skill | Description |
|-------|-------------|
| **[dream-interpreter](./dream-interpreter)** | Dream interpretation with visual mapping |
| **[fortune-analysis](./get-fortune-analysis)** | Fortune analysis with lunar calendar support |
| **[gift-evaluator](./gift-evaluator)** | Gift evaluation and recommendation |
| **[mindfulness-meditation](./mindfulness-meditation)** | Mindfulness meditation guidance |
| **[interview-designer](./interview-designer)** | Interview design with templates |
| **[storyboard-manager](./storyboard-manager)** | Storyboard management with consistency checking |
| **[podcast-generate](./podcast-generate)** | Podcast generation with audio segments |
| **[ai-news-collectors](./ai-news-collectors)** | AI news collection and aggregation |
| **[skill-finder-cn](./skill-finder-cn)** | Chinese language skill finder |
| **[qingyan-research](./qingyan-research)** | Qingyan research with HTML generation |
| **[auto-target-tracker](./auto-target-tracker)** | Automatic target tracking |

## Skill Structure

Each skill follows a standardized structure:

```
skill-name/
├── SKILL.md              # Main skill definition and instructions
├── scripts/              # Implementation scripts (Python/TypeScript)
├── references/           # Reference documentation
├── assets/               # Static assets and data files
├── templates/            # Template files (if applicable)
├── _meta.json            # Metadata configuration
└── LICENSE.txt           # License information
```

## Getting Started

### Prerequisites

- Node.js 18+ (for TypeScript-based skills)
- Python 3.10+ (for Python-based skills)
- z-ai-web-dev-sdk package

### Installation

1. Clone the repository:
```bash
git clone https://github.com/insydr/zAgent-Skills.git
cd zAgent-Skills
```

2. Install dependencies for specific skills as needed. Each skill may have its own requirements defined in its `SKILL.md` file.

### Using a Skill

Each skill can be invoked through the zAgent framework. Refer to individual skill documentation for specific usage instructions.

Example for image generation:
```bash
z-ai-generate --prompt "A beautiful landscape" --output "./image.png"
```

Example for LLM chat:
```typescript
import ZAI from 'z-ai-web-dev-sdk';

const zai = await ZAI.create();
const completion = await zai.chat.completions.create({
  messages: [
    { role: 'system', content: 'You are a helpful assistant.' },
    { role: 'user', content: 'Hello!' }
  ]
});
```

## SDK Integration

Many skills utilize the `z-ai-web-dev-sdk` for AI capabilities:

```typescript
import ZAI from 'z-ai-web-dev-sdk';

const zai = await ZAI.create();

// Chat completions
const chat = await zai.chat.completions.create({ messages: [...] });

// Image generation
const image = await zai.images.generations.create({ prompt: '...', size: '1024x1024' });

// Web search
const results = await zai.functions.invoke("web_search", { query: "...", num: 10 });

// Text-to-speech
const audio = await zai.audio.speech.create({ input: "...", voice: "..." });
```

## Contributing

We welcome contributions! To add a new skill:

1. Fork the repository
2. Create a new skill directory following the standard structure
3. Include comprehensive documentation in `SKILL.md`
4. Add any necessary scripts, references, and tests
5. Submit a pull request

### Skill Development Guidelines

- Follow the conventional commit standard for commit messages
- Include comprehensive documentation
- Provide usage examples
- Add appropriate error handling
- Include license information

## License

Each skill may have its own license as specified in its `LICENSE.txt` file. Please review individual skill licenses before use.

## Support

For issues, feature requests, or questions:
- Open an issue in this repository
- Refer to individual skill documentation for skill-specific support

## Acknowledgments

This project builds upon various open-source technologies and APIs. See individual skill documentation for specific attributions.

---

**Maintained by [Sydr Dev](https://github.com/insydr)**
