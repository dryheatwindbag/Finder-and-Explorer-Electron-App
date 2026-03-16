# Finder-and-Explorer-Electron-App

# Comprehensive Project Documentation: AI-Powered Document Queuing Dashboard

## Part 1: Product Requirements Document (PRD)

**Version:** 1.1 (Updated)

**Date:** March 15, 2026

**Target Users:** Software developers and knowledge workers processing high-volume document queues

### 1. Overview

This project delivers a single-screen, high-efficiency dashboard designed to mimic the classic layout of Microsoft Outlook. The primary goal is to allow users to triage, preview, and fully label documents in under 30 seconds per file, supported by a self-learning AI system.

**Critical Integration Requirement:** This dashboard **MUST** be implemented directly inside the existing Electron desktop application. It must appear as a dedicated entry in the app's **Jump Menu** (the main navigation/sidebar). For Phase 1, ensure the route/view is exposed and registered so the Jump Menu can point to it.

### 2. Business Objectives

* **Efficiency:** Reduce manual metadata entry time by ≥70%.
* **AI Accuracy:** Achieve a ≥90% user acceptance rate of AI-proposed labels after two weeks of active use.
* **Adoption:** Ensure zero-training onboarding by utilizing a familiar Outlook-style UX natively inside the existing Electron app.

### 3. UI Layout & User Experience

The interface follows a desktop-first, Electron-native design, divided into four distinct zones:

* **Left Pane (25% width) – Document Queue:** Scrollable vertical list of queued files. Each row shows filename, file type icon, date, and a status dot. Clicking a row loads the file and metadata.
* **Center Pane (45% width) – Instant Preview:** Full document preview (PDF, Word, image, email) with auto-highlighted extracted data (Date, Author, Topic).
* **Top Bar (Full width, above preview) – AI Proposals:** Horizontal strip of 4–6 AI-proposed label chips showing confidence % and Accept/Reject actions. Includes an "Accept All" button.
* **Right Pane (30% width) – Metadata Editor:** * **Box 1 (Date):** AI pre-filled with calendar picker (forces **yyyy.mm.dd**).
* **Box 2 (Attribution):** Sub-fields for Author, On Behalf Of, and Document Type with auto-complete.
* **Box 3 (Summary):** 8-word max text box with AI pre-fill and live counter.



### 4. Core Functional Requirements

* **AI Extraction & Self-Learning:** Auto-extracts metadata upon ingestion and improves via user Accept/Reject actions.
* **Workflow Mechanics:** "Save & Next" automatically advances the user to the next queued document.
* **Keyboard Accessibility:** Arrow keys for queue navigation, quick keys for Accept/Reject/Save.
* **Electron App Integration:** Native view/route inside the current Electron codebase via Jump Menu. Full local file and drag-and-drop support. No external browsers.

### 5. Non-Functional Requirements

* **Architecture:** Built within the existing Electron stack.
* **Performance:** Load time for preview + metadata <1.5 seconds.
* **Theming:** Inherits dark/light mode from the host app.
* **Accessibility:** WCAG 2.1 AA.
* **Security:** Local-first processing for data privacy.

### 6. Out of Scope (Phase 1)

* Mobile versions or multi-user real-time collaboration.
* Custom field builder UI for end-users or advanced analytics.
* Final Jump Menu polish (icon, exact ordering) – to be handled in Phase 2.

---

## Part 2: User Stories & Acceptance Criteria

**1. Electron App Integration**

* **As a user,** I want to access the dashboard natively within the existing desktop app so my workflow remains uninterrupted.
* **Acceptance:** Accessible via Jump Menu; renders entirely within main window; inherits dark/light mode; supports local drag-and-drop.

**2. Document Queue (Left Pane)**

* **As a knowledge worker,** I want a prioritized list of queued documents to easily navigate my backlog.
* **Acceptance:** 25% width; displays required row data; clicking populates center/right panes; handles 1,000+ items without lag.

**3. Instant Preview (Center Pane)**

* **As a knowledge worker,** I want an immediate visual preview to verify context before approving metadata.
* **Acceptance:** 45% width; loads in <1.5s; renders PDFs/Word/Images/Emails; highlights extracted data points on the document.

**4. AI Labeling (Top Bar)**

* **As a knowledge worker,** I want AI-proposed labels with confidence scores for single-click processing.
* **Acceptance:** Sits above preview; displays 4-6 chips with Accept/Reject; "Accept All" works globally; actions trigger feedback payload.

**5. Structured Metadata Editor (Right Pane)**

* **As a knowledge worker,** I want a structured form to adjust metadata so our database remains clean.
* **Acceptance:** 30% width; Date box enforces `yyyy.mm.dd`; Attribution boxes have auto-complete; Summary box strictly capped at 8 words with a live counter.

**6. Power User Workflow**

* **As a power user,** I want keyboard shortcuts and auto-progression to process documents in under 30 seconds.
* **Acceptance:** "Save & Next" advances queue automatically; up/down arrows navigate queue; shortcuts exist for "Accept All" and "Save & Next".

---

## Part 3: Technical Implementation Blueprints

### 1. Main Process (Electron Local File Access)

```javascript
// main.js
const { app, BrowserWindow } = require('electron');
const path = require('path');

function createWindow() {
  const mainWindow = new BrowserWindow({
    width: 1200, height: 800,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true, 
      nodeIntegration: false 
    }
  });
  mainWindow.loadFile('index.html');
}
app.whenReady().then(createWindow);

```

### 2. Router & Jump Menu Hook (React)

```javascript
// App.jsx 
import React from 'react';
import { HashRouter as Router, Routes, Route, Link } from 'react-router-dom';
import AIDashboard from './views/AIDashboard';
import Home from './views/Home';

export default function App() {
  return (
    <Router>
      <div className="app-container" style={{ display: 'flex', height: '100vh' }}>
        <nav className="jump-menu" style={{ width: '60px', borderRight: '1px solid #ccc' }}>
          <ul>
            <li><Link to="/">🏠</Link></li>
            <li><Link to="/ai-dashboard" title="AI Document Queue">🤖</Link></li>
          </ul>
        </nav>
        <main style={{ flex: 1, overflow: 'hidden' }}>
          <Routes>
            <Route path="/" element={<Home />} />
            <Route path="/ai-dashboard" element={<AIDashboard />} />
          </Routes>
        </main>
      </div>
    </Router>
  );
}

```

### 3. Dashboard Component (React)

```javascript
// views/AIDashboard.jsx
import React from 'react';
import './styles.css'; 

export default function AIDashboard() {
  return (
    <div className="dashboard-container">
      <section className="pane-left-queue">
        <h2>Queue</h2>
      </section>
      <section className="pane-center-wrapper">
        <header className="center-top-bar">
          <button className="btn-accept-all">Accept All</button>
        </header>
        <article className="center-preview-area">
          <h2>Preview</h2>
        </article>
      </section>
      <section className="pane-right-metadata">
        <h2>Metadata Editor</h2>
      </section>
    </div>
  );
}

```

### 4. Layout CSS (Grid & Flexbox)

```css
/* styles.css */
.dashboard-container {
  display: grid;
  grid-template-columns: 25% 45% 30%;
  height: 100vh; 
  width: 100%;
  background-color: var(--bg-color, #ffffff);
  color: var(--text-color, #333333);
  overflow: hidden;
}

.pane-left-queue {
  grid-column: 1 / 2;
  border-right: 1px solid var(--border-color, #e0e0e0);
  overflow-y: auto; 
  padding: 1rem;
}

.pane-center-wrapper {
  grid-column: 2 / 3;
  display: flex;
  flex-direction: column; 
  border-right: 1px solid var(--border-color, #e0e0e0);
  overflow: hidden;
}

.center-top-bar {
  flex: 0 0 auto; 
  padding: 0.75rem 1rem;
  border-bottom: 1px solid var(--border-color, #e0e0e0);
  background-color: var(--bg-color-alt, #f9f9f9);
  display: flex; 
  align-items: center;
  gap: 0.5rem;
  overflow-x: auto; 
}

.center-preview-area {
  flex: 1 1 auto; 
  overflow-y: auto; 
  padding: 1rem;
}

.pane-right-metadata {
  grid-column: 3 / 4;
  overflow-y: auto; 
  padding: 1rem;
  background-color: var(--bg-color-alt, #f9f9f9);
}

```

---

## Part 4: Data Contracts (JSON Schemas)

### 1. Ingestion Payload (Backend -> Frontend)

*Triggers when a user clicks a document in the left queue.*

```json
{
  "documentId": "doc-84759-alpha",
  "fileMeta": {
    "filename": "Q2_Architecture_Review_Final.pdf",
    "fileType": "pdf",
    "queueDate": "2026-03-16T09:30:00Z",
    "status": "pending_review"
  },
  "aiExtraction": {
    "topBarLabels": [
      { "id": "lbl-001", "labelName": "Architecture Review", "confidenceScore": 0.98, "state": "pending" },
      { "id": "lbl-002", "labelName": "Project Alpha", "confidenceScore": 0.92, "state": "pending" }
    ],
    "metadataEditorFields": {
      "date": { "value": "2026.03.15", "confidenceScore": 0.99 },
      "attribution": {
        "author": { "value": "Jane Smith", "confidenceScore": 0.95 },
        "onBehalfOf": { "value": "CTO Office", "confidenceScore": 0.87 },
        "documentType": { "value": "Technical Specification", "confidenceScore": 0.91 }
      },
      "summary": { "value": "Q2 architecture review and system scalability proposals.", "wordCount": 7, "confidenceScore": 0.94 }
    }
  }
}

```

### 2. Feedback Payload (Frontend -> Backend)

*Triggers on "Save & Next" to drive the AI self-learning loop.*

```json
{
  "documentId": "doc-84759-alpha",
  "userId": "usr-1029-jd",
  "action": "save_and_next",
  "timestamp": "2026-03-16T14:45:12Z",
  "processingTimeSeconds": 18,
  "labelFeedback": [
    { "id": "lbl-001", "labelName": "Architecture Review", "userAction": "accepted" },
    { "id": "lbl-002", "labelName": "Project Alpha", "userAction": "rejected" }
  ],
  "metadataFeedback": {
    "date": { "aiProposed": "2026.03.15", "finalValue": "2026.03.15", "wasModified": false },
    "attribution": {
      "author": { "aiProposed": "Jane Smith", "finalValue": "Jane Smith", "wasModified": false },
      "onBehalfOf": { "aiProposed": "CTO Office", "finalValue": "CIO Office", "wasModified": true }
    },
    "summary": {
      "aiProposed": "Q2 architecture review and system scalability proposals.",
      "finalValue": "Q2 architecture review and CIO scalability proposals.",
      "wasModified": true
    }
  }
}

```

---

Would you like me to help you outline a sprint plan for this project, or draft the API endpoint documentation for the backend team next?
