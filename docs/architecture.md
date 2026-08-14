<!-- Main Title -->
<h1>GrooveCraft Architecture</h1>

<!-- System Overview -->
<h2>System Overview</h2>
<p>GrooveCraft is designed as a modular, scalable learning platform for drums, guitar, and piano[cite: 2]. The architecture emphasizes low-latency audio processing on the client side, while the backend manages persistence, adaptive logic, and analytics[cite: 2].</p>

<hr />

<!-- Client Architecture -->
<h2>Client Architecture</h2>
<ul>
  <li><strong>Frontend Framework:</strong> React or Next.js for fast rendering and component-based UI[cite: 2].</li>
  <li><strong>Audio Engine:</strong> Web Audio API for metronome playback, microphone input, and onset detection[cite: 2].</li>
  <li><strong>State Management:</strong> Zustand, Recoil, or Redux for session state and user progress[cite: 2].</li>
  <li><strong>Local Timing Analysis:</strong> Onset detection and deviation calculations performed client-side to minimize latency[cite: 2].</li>
</ul>

<!-- Backend Architecture -->
<h2>Backend Architecture</h2>
<ul>
  <li><strong>Runtime:</strong> Node.js using Express or NestJS[cite: 2].</li>
  <li><strong>API Services:</strong> REST endpoints for exercises, sessions, metrics, and user profiles[cite: 2].</li>
  <li><strong>Adaptive Logic Engine:</strong> Generates exercises and tempo adjustments based on user performance[cite: 2].</li>
  <li><strong>Analytics Service:</strong> Tracks timing accuracy, tempo stability, and progression[cite: 2].</li>
</ul>

<hr />

<!-- Data Storage -->
<h2>Data Storage</h2>
<p><strong>Database Options:</strong> PostgreSQL (relational) or MongoDB (document-based)[cite: 2].</p>
<p><strong>Core Collections / Tables:</strong></p>
<ul>
  <li><code>Users</code> - profile, instrument preferences, settings[cite: 2].</li>
  <li><code>Exercises</code> - templates and generated variations[cite: 2].</li>
  <li><code>Sessions</code> - practice history and timestamps[cite: 2].</li>
  <li><code>Performance Metrics</code> - timing accuracy, BPM progression[cite: 2].</li>
</ul>

<hr />

<!-- Audio Processing Layer -->
<h2>Audio Processing Layer</h2>
<ul>
  <li><strong>Onset Detection:</strong> amplitude thresholding, zero-crossing, and peak analysis[cite: 2].</li>
  <li><strong>Timing Grid Comparison:</strong> aligns detected onsets with metronome ticks[cite: 2].</li>
  <li><strong>Latency Compensation:</strong> adjusts for device and browser audio delays[cite: 2].</li>
  <li><strong>Optional Server-Side Analysis:</strong> deeper ML-based feedback for future versions[cite: 2].</li>
</ul>

<!-- DevOps & Deployment -->
<h2>DevOps & Deployment</h2>
<ul>
  <li><strong>CI/CD:</strong> GitHub Actions for automated testing and deployment[cite: 2].</li>
  <li><strong>Frontend Hosting:</strong> Vercel or Netlify[cite: 2].</li>
  <li><strong>Backend Hosting:</strong> Render, Fly.io, or Azure[cite: 2].</li>
  <li><strong>Environment Management:</strong> <code>.env</code> files with secrets stored in GitHub or Azure Key Vault[cite: 2].</li>
</ul>

<hr />

<!-- Architecture Diagram -->
<h2>Architecture Diagram (Text Version)</h2>
<pre><code>
[Client]
  ├── React/Next.js UI[cite: 2]
  ├── Web Audio API[cite: 2]
  ├── Local timing analysis[cite: 2]
  └── Metronome engine[cite: 2]
        │
        ▼
[Backend API]
  ├── Auth service[cite: 2]
  ├── Exercise generator[cite: 2]
  ├── Session storage[cite: 2]
  └── Metrics analytics[cite: 2]
        │
        ▼
[Database]
  ├── Users[cite: 2]
  ├── Exercises[cite: 2]
  ├── Sessions[cite: 2]
  └── Metrics[cite: 2]
</code></pre>

<hr />

<!-- Summary -->
<h2>Summary</h2>
<p><em>GrooveCraft’s architecture balances real-time audio responsiveness with scalable backend services[cite: 2]. The client handles timing-critical tasks, while the backend manages persistence, adaptive logic, and analytics to support long-term learning progression[cite: 2].</em></p>
