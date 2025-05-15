<h2>Architecture</h2>
<h3>Overview</h3>
<p>CodeNearby is a monorepo-style <strong>Next.js 14</strong> application utilizing the <strong>App Router</strong>, with full-stack integration. It combines:</p>
<ul>
<li>
<p>Server-side rendering and API routes (<code inline="">app/api</code>)</p>
</li>
<li>
<p>Client components for interactivity</p>
</li>
<li>
<p>Real-time communication with <strong>Firebase</strong></p>
</li>
<li>
<p>AI-powered search using <strong>Gemini AI</strong></p>
</li>
<li>
<p>Redis for caching (via Upstash)</p>
</li>
<li>
<p>Authentication with GitHub via <strong>NextAuth</strong></p>
</li>
</ul>
<h3>Core Architecture Stack</h3>

Layer | Technology
-- | --
Frontend | Next.js 14 App Router
Backend APIs | Next.js Server Functions
Realtime Layer | Firebase
AI Integration | Google Gemini AI
Database | MongoDB Atlas
Auth | NextAuth (GitHub)
File Storage | Cloudinary
Caching Layer | Upstash Redis