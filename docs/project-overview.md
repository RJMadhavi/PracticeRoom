<!-- Main Document Title -->
<h1>GrooveCraft Documentation Set</h1>
<p><strong>GrooveCraft - Complete Documentation Set</strong></p>
<p>This page contains all core documentation files for your GrooveCraft project. Each section below is a fully written file that you can copy directly into your repository folder structure:</p>

<!-- Folder Structure Block -->
<pre><code>
Docs/
  ├── project-overview.md
  ├── architecture.md
  ├── api-design.md
  ├── audio-engine.md
  └── roadmap.md
</code></pre>

<hr />

<!-- Section 1 -->
<h2>1. Project Overview</h2>
<h3>Vision & Purpose</h3>
<p>GrooveCraft helps beginners learn drums, guitar, and piano through adaptive exercises, real-time audio feedback, and a smart metronome that adjusts BPM as the user improves.</p>

<h3>Core Experience</h3>
<ul>
  <li>Instrument onboarding</li>
  <li>Warm-ups and dexterity drills</li>
  <li>Auto-generated exercises</li>
  <li>Smart metronome</li>
  <li>Real-time timing feedback</li>
  <li>Progress tracking</li>
  <li>Help in learning how to Play Songs</li>
  <li>Community challenges and leaderboards</li>
</ul>

<h3>Key Features</h3>
<ul>
  <li>Multi-instrument support</li>
  <li>Adaptive exercise engine</li>
  <li>Audio analysis</li>
  <li>Smart metronome</li>
</ul>

<h3>Architecture Summary</h3>
<ul>
  <li>React/Next.js frontend</li>
  <li>Node.js backend</li>
  <li>Web Audio API</li>
  <li>PostgreSQL/MongoDB</li>
</ul>

<h3>Roadmap Summary</h3>
<ul>
  <li>MVP metronome</li>
  <li>Exercise engine v1</li>
  <li>Accounts & progress</li>
  <li>Adaptive logic v2</li>
  <li>UI/UX polish</li>
</ul>

<hr />

<!-- Section 2 -->
<h2>2. Architecture</h2>
<h3>System Overview</h3>
<p>GrooveCraft is built as a modular, scalable system with a client-heavy audio engine and a lightweight backend for persistence and adaptive logic.</p>

<h3>Client Architecture</h3>
<ul>
  <li>React/Next.js</li>
  <li>Web Audio API</li>
  <li>Real-time metronome</li>
  <li>Onset detection</li>
  <li>Local timing analysis</li>
</ul>

<h3>Backend Architecture</h3>
<ul>
  <li>Node.js (Express/NestJS)</li>
  <li>REST API</li>
  <li>Exercise generation service</li>
  <li>User profile service</li>
  <li>Analytics service</li>
</ul>

<h3>Data Storage</h3>
<p>PostgreSQL or MongoDB</p>
<p><strong>Tables/collections:</strong></p>
<ul>
  <li>Users</li>
  <li>Exercises</li>
  <li>Sessions</li>
  <li>Performance metrics</li>
</ul>

<h3>Audio Processing Layer</h3>
<ul>
  <li>Client-side onset detection</li>
  <li>Latency compensation</li>
  <li>Optional server-side deep analysis</li>
</ul>

<hr />

<!-- Section 3 -->
<h2>3. API Design</h2>
<h3>Authentication Endpoints</h3>
<ul>
  <li><code>POST /auth/register</code></li>
  <li><code>POST /auth/login</code></li>
  <li><code>POST /auth/logout</code></li>
</ul>

<h3>User Profiles</h3>
<ul>
  <li><code>GET /users/{id}</code></li>
  <li><code>PATCH /users/{id}</code></li>
</ul>

<h3>Exercises</h3>
<ul>
  <li><code>GET /exercises?instrument=drums</code></li>
  <li><code>POST /exercises/generate</code></li>
</ul>

<h3>Practice Sessions</h3>
<ul>
  <li><code>POST /sessions</code></li>
  <li><code>GET /sessions/{id}</code></li>
  <li><code>GET /sessions/user/{id}</code></li>
</ul>

<h3>Performance Metrics</h3>
<ul>
  <li><code>POST /metrics</code></li>
  <li><code>GET /metrics/user/{id}</code></li>
</ul>

<hr />

<!-- Section 4 -->
<h2>4. Audio Engine</h2>
<h3>Overview</h3>
<p>The audio engine handles metronome playback, microphone input, onset detection, and timing analysis.</p>

<h3>Components</h3>
<h4>Metronome</h4>
<ul>
  <li>Web Audio API oscillator</li>
  <li>Adjustable BPM</li>
  <li>Subdivisions</li>
  <li>Auto increase/decrease logic</li>
</ul>

<h4>Input Capture</h4>
<ul>
  <li>Microphone input via Web Audio API</li>
  <li>Optional MIDI input</li>
</ul>

<h4>Onset Detection</h4>
<ul>
  <li>Amplitude thresholding</li>
  <li>Zero crossing detection</li>
  <li>Peak analysis</li>
</ul>

<h4>Timing Analysis</h4>
<ul>
  <li>Compare detected onsets to metronome grid</li>
  <li>Calculate early/late deviation</li>
  <li>Track tempo stability</li>
</ul>

<hr />

<!-- Section 5 -->
<h2>5. Roadmap</h2>
<h3>Phase 1 - MVP</h3>
<ul>
  <li>Basic metronome</li>
  <li>Mic input</li>
  <li>Onset detection</li>
  <li>Timing feedback</li>
</ul>

<h3>Phase 2 - Exercise Engine v1</h3>
<ul>
  <li>Beginner exercises</li>
  <li>Manual tempo selection</li>
  <li>Basic auto increase BPM</li>
</ul>

<h3>Phase 3 - Accounts & Progress</h3>
<ul>
  <li>User login</li>
  <li>Session saving</li>
  <li>Tempo history</li>
</ul>

<h3>Phase 4 - Adaptive Logic v2</h3>
<ul>
  <li>Dynamic exercise selection</li>
  <li>Coaching tips</li>
  <li>Advanced tempo logic</li>
</ul>

<h3>Phase 5 - Expansion</h3>
<ul>
  <li>More instruments</li>
  <li>Advanced drills</li>
  <li>UI/UX improvements</li>
</ul>

<hr />

<p><em>Summary: All core documentation files for GrooveCraft are now fully generated.</em></p>
