FATOSH Studio - AI Multimedia Creator
FATOSH Studio is a comprehensive, web-based AI multimedia suite designed for advanced image generation and professional in-browser editing. It leverages Google's cutting-edge GenAI models (Imagen and Gemini) to allow users to generate stunning visuals from text and refine them with a robust, layer-based editing system.
🚀 Key Features
1. AI Image Studio (HomePage.tsx)
Text-to-Image Generation: Generate high-quality images using the imagen-4.0-generate-001 model.
Aspect Ratio Control: specific support for Square (1:1), Landscape (16:9), and Portrait (9:16) formats.
Image-to-Image: Use existing images as references for new generations.
2. Professional Layer-Based Editor
Layer Management: Full support for Image, Text, Drawing, and Adjustment layers with reordering, visibility toggles, and deletion.
Non-Destructive Adjustments: Apply brightness, contrast, saturation, blur, and RGB color balance changes on separate layers.
Smart Select: An AI-powered tool that detects objects within an image to create precise masks for targeted editing.
Standard Tools:
Crop & Resize: Destructive editing tools to frame and scale your canvas.
Draw: Freehand drawing with customizable brush size, color, and opacity.
Text: Add overlay text with custom fonts and colors.
Filters: One-click aesthetic filters (Sepia, B&W, Vivid, etc.).
3. AI Power Tools (geminiService.ts)
Background Magic:
Remove: Instantly strip backgrounds to transparent.
Blur: Apply depth-of-field effects with adjustable intensity.
Change: Replace backgrounds entirely using a text prompt.
Enhance: Upscale and clarify images using AI.
Generative Edit: Describe changes (e.g., "Make the sky purple") to edit specific parts of an image.
4. Video Generator
A dedicated section for cinematic video generation powered by Veo models.
Current Status: Set to "Coming Soon" as the feature is currently in development.
5. Modern UI/UX
Responsive Design: Fully optimized for desktop and mobile devices with collapsible toolbars.
Aesthetics: A dark, premium "Studio" theme with gold accents (brand-gold) and glassmorphism effects.
Animations: Smooth transitions, loading states, and interactive elements powered by Tailwind CSS animations.
🛠️ Tech Stack
Framework: React 19
Language: TypeScript
Styling: Tailwind CSS
AI Integration: Google GenAI SDK (@google/genai)
Build Tool: Vite
🔑 Configuration
The application requires a valid Google Gemini API key to function.
The key is accessed via process.env.API_KEY.
It utilizes gemini-2.5-flash-image for fast image analysis/editing and imagen-4.0-generate-001 for high-fidelity generation.
📦 Installation
Clone the repository.
Install dependencies:
code
Bash
npm install
Set up your API key in the environment variables.
Run the development server:
code
Bash
npm run dev
