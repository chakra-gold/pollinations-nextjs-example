# 🌟 Karma.yt + Next.js + Pollinations.ai React Components

This project showcases the integration of [Next.js](https://nextjs.org) with [Pollinations.ai](https://pollinations.ai) for creating generative content using React components.

The home page is a small chat-based image generator: your prompt goes to `usePollinationsChat`, which answers with image
parameters (prompt, seed, size and model) as JSON, and `PollinationsImage` renders the image.

**Stack:** Next.js 14 (App Router) · React 18 · TypeScript · Tailwind CSS 3 · `@pollinations/react` · `react-icons`.

## Recap (Sep 14–15, 2024)

- **Sep 14, 2024:** project created from a Next.js 14 starter with `usePollinationsText` and `usePollinationsImage`
  (a haiku and a lotus flower), then a `PollinationsMarkdown` poem and a markdown answer with an embedded image.
- **Sep 15, 2024:** the home page became the chat-based image generator (`usePollinationsChat` + `PollinationsImage`),
  with new favicons and Open Graph images.
- **Status:** inactive, no commits since Sep 15, 2024. History in [`CHANGELOG.md`](CHANGELOG.md).

## 🚀 Getting Started

Follow these steps to get the project up and running:

1. **Clone the repository**:

    ```bash
    git clone https://github.com/chakra-gold/pollinations-nextjs-example.git
    cd pollinations-nextjs-example
    ```

2. **Install dependencies**:

    Choose your preferred package manager:

    ```bash
    npm install    # or yarn install
    pnpm install   # or bun install
    ```

3. **Run the development server**:

    Start the development environment:

    ```bash
    npm run dev    # or yarn dev
    pnpm dev       # or bun dev
    ```

4. **View the project**:

    Open [http://localhost:3000](http://localhost:3000) in your browser to see the application running. You can start modifying the code by editing the `app/page.tsx` file. Changes are reflected automatically.

---

## 🧩 Pollinations.ai Components

Take advantage of Pollinations.ai to generate dynamic content with ease. Here are some examples of the available components:

### `PollinationsText`

This component generates and displays plain text based on a prompt and seed using the Pollinations API.

```javascript
import React from 'react';
import { PollinationsText } from '@pollinations/react';

const TermsAndConditions = () => (
  <PollinationsText seed={42}>
    Write out Pollinations.AI terms and conditions in Chinese.
  </PollinationsText>
);

export default TermsAndConditions;
```

### `PollinationsMarkdown`

Generates and displays markdown-formatted text from a prompt.

```javascript
import React from 'react';
import { PollinationsMarkdown } from '@pollinations/react';

const AdSlogan = () => (
  <PollinationsMarkdown seed={42}>
    Create a great advertising slogan with cool formatting about Pollinating in markdown.
  </PollinationsMarkdown>
);

export default AdSlogan;
```

### `PollinationsImage`

Generates and displays an image based on a text prompt and a seed.

```javascript
import React from 'react';
import { PollinationsImage } from '@pollinations/react';

const SunsetImage = () => (
  <PollinationsImage prompt="A beautiful sunset over the ocean" width={800} height={600} seed={42} />
);

export default SunsetImage;
```

---

## 💡 Learn More

- Explore the [Next.js Documentation](https://nextjs.org/docs) to learn more about its features.
- Check out [Pollinations.ai](https://pollinations.ai) for further customization and generative options.

### Made by [karma.yt](https://karma.yt) with ❤️ and the Pollinations.AI team